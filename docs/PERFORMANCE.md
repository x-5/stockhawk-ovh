# 轮询与下单速度分析

## 1. 库存扫描链路

```
任务订阅 (endpoint, planCode)
        │
        ▼
共享 Feed：GET /dedicated/server/datacenter/availabilities?planCode=…
        │  一个型号的所有机房在同一次响应里
        ▼
live_stock() → pick_stock()（型号优先级、机房优先级、配置匹配）
        │
        ▼
慢路径：建购物车 → 配配置/配件 → 预览 → checkout
快路径：直接 checkout 已预建并校验的购物车
```

- 同一 `(endpoint, planCode)` 的所有任务和「实时库存」页面共用一个 Feed，机房数量不增加请求数（`app/poller.py`）。
- 轮询下限由 `MIN_POLL_INTERVAL` 控制，服务端在 `config.py`、`main.py`、`poller.py`、`worker.py` 四处强制。
- 每轮实际等待 = 基础间隔 + `random.uniform(0, POLL_JITTER)`；抖动是叠加值，因此基础间隔始终是硬下限。

## 2. 下单链路的网络往返

慢路径（有价格上限，或未启用快速通道）从「看到库存」到「订单提交」至少有 6 个串行阶段：

1. `POST /order/cart` 建车
2. `POST /order/cart/{id}/assign`
3. `POST /order/cart/{id}/{catalogType}` 加商品
4. 机房 / OS / region 配置 + 内存/硬盘/带宽配件（并行，算 1 个 RTT）
5. `GET /order/cart/{id}/checkout` 预览首期（有价格上限时必需）
6. `POST /order/cart/{id}/checkout` 结账

快速通道把 1–5 全部放到后台预建，命中库存时只剩第 6 步。预建购物车不会锁定库存，结账时 OVH 仍会做最终库存校验；被拒绝后继续下一轮。

## 3. 本次改动后的速度预算

| 场景 | 旧实现 | 新实现 |
|---|---|---|
| 扫描间隔 | 固定下限 5 s，无抖动 | 下限 1 s，每轮额外 0–2 s 抖动 |
| 收到库存响应 | 任务级节流最多再丢 0.5–5 s | 立即处理每一份新响应 |
| 任务启动 | 先鉴权/清理旧车，再开始轮询 | 先订阅公共库存，再做鉴权/预建 |
| 慢路径（无上限） | 6 个 RTT（含预览） | 5 个 RTT（快速通道任务跳过预览） |
| 快速通道 | 需手动勾选 | 新任务默认勾选；命中时 1 个 RTT |

按「检测到库存后」计算：

- 慢路径：`6 × RTT + 处理时间`
- 快速通道：`1 × RTT + OVH 处理时间`
- 端到端还要加上轮询相位：新实现最多约 3 s（1 s 基础 + 2 s 抖动）加一次行情响应。

## 4. 实测网络延迟（2026-11-27，本机）

对 `eu.api.ovh.com` 的库存接口连续请求 3 次：

```
200 1430 ms
200 1431 ms
200 1412 ms
median 1430 ms（经本机 SOCKS5 代理）
```

直连同接口一次：`200 1166 ms`。这是当前网络位置到 OVH 欧洲 API 的延迟，不是代码开销。若面板部署在欧洲 OVH 机房附近，RTT 通常可以低一个数量级；如果部署在亚洲，1 秒级轮询也无法弥补每次 API 往返 1 秒以上的差距。

## 5. 为什么仍然可能抢不过其他工具

1. **地理位置**：对手在 EU 机房，结账 RTT 可能 20–50 ms；亚洲到 OVH 是 1 s 级。快速通道能做的只是把 6 个 RTT 压到 1 个，不能消除最后 1 个 RTT。
2. **库存窗口**：热门型号常在 1 秒内售罄。1 s 轮询 + 1 s RTT 的最小检测延迟已经接近窗口上限。
3. **库存不预留**：预建购物车只预先配置，不占库存；结账失败仍会输给更快的请求。
4. **多工具竞争**：其他工具可能使用多个账号、并发请求或更靠近 OVH 的网络；本项目保持单实例、单账号和价格上限保护，不会为了速度绕过这些约束。

## 6. 部署时注意

已有安装的 `.env` 不会被代码默认值直接改写，但新版 `install.sh` / `update.sh` 会做一次受控迁移：仅当 `.env` 里是旧的 `MIN_POLL_INTERVAL=5` 且没有 `POLL_JITTER` 时，改为 `1` 并补上 `POLL_JITTER=2`，同时保留 `.env.before-2.2` 备份。手动部署或不想让脚本改配置时，也可以直接执行：

```bash
# 默认安装目录 /opt/ovh-sniper
sed -i 's/^MIN_POLL_INTERVAL=.*/MIN_POLL_INTERVAL=1/' /opt/ovh-sniper/.env
grep -q '^POLL_JITTER=' /opt/ovh-sniper/.env || echo 'POLL_JITTER=2' >> /opt/ovh-sniper/.env
/opt/ovh-sniper/manage.sh restart
```

重启后，运行中的任务会恢复，但数据库里已保存的 `poll_interval` 不会被改写。需要先停止任务，编辑为 1 秒后再启动。新建任务默认就是 1 秒。

要发挥快速通道，任务必须同时指定内存和硬盘（从实时库存的具体配置行选择，而不是「任意配置」），并保持「快速通道」勾选。
