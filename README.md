# DMIT 性能测试深度实测：LAX / HKG / TYO 三大机房跑分、延迟与线路全对比，哪个套餐最值得买？（附全套餐价格表与优惠码）

晚高峰 22 点，你盯着屏幕，看着进度条在那儿一格一格往前爬——这种感受，用过普通 VPS 的人都熟悉。

后来我换了 DMIT，同样是晚高峰，同样的时间点，电信跑了 487Mbps，移动跑了 460Mbps，联通也过了 350Mbps。那一刻我就明白了：VPS 行业里，网络线路这件事，真的分档次。

这篇文章把 DMIT 的性能测试数据摊开来讲清楚——硬件跑分、磁盘 I/O、延迟表现、三网路由，逐项拆解，顺带把全套餐价格表整理好，省得你买之前还要到处找。

---

## DMIT 是什么？先搞清楚它的产品逻辑

DMIT 是一家成立于 2018 年的美国 VPS 服务商，主营香港、洛杉矶、日本东京三个机房，以自持 CN2 GIA / CMIN2 / AS9929 等精品线路著称，不超售，不靠转售上游资源赚差价。

它的产品线分三层：

**Premium（Pro 系列）**：三网 CN2 GIA 回程，电信、联通、移动都走顶级线路，延迟最低，价格最高。

**Eyeball（EB 系列）**：电信联通走 AS9929/CN2 优化，移动走 CMIN2，性价比居中，晚高峰偶有波动但整体可用。

**Tier 1（T1 系列）**：走国际标准线路，没有专项大陆优化，适合面向全球或国际业务用途，价格最低。

硬件方面全系标配 AMD EPYC 处理器（部分洛杉矶机型已升级至 EPYC 9005 系列），搭配 NVMe SSD，算力大约是老款 Intel Xeon E5 的 4-6 倍。这不是商家自吹，是有 YABS 跑分数据支撑的。

---

## DMIT 性能测试：硬件跑分数据

这是 DMIT 各机房实测的基础硬件数据，以下数据来自 nodeseek 社区用户实测（2025 年 12 月）：

**洛杉矶 LAX（AN5 平台，EPYC 9654）**


处理器：AMD EPYC 9654 96-Core Processor
磁盘 I/O（4k 混合读写）：读 62.52 MB/s，写 62.62 MB/s
磁盘 I/O（64k 混合读写）：读/写各 1.07 GB/s


**香港 HKG（EPYC 7C13）**


处理器：AMD EPYC 7C13 64-Core Processor
磁盘 I/O（64k 混合读写）：读/写各约 520 MB/s


**日本东京 TYO（EPYC 7443P）**


处理器：AMD EPYC 7443P 24-Core Processor
磁盘 I/O（64k 混合读写）：读/写各 1.07 GB/s


洛杉矶的 AN5 平台搭配最新 EPYC 9005 系列，Geekbench 6 单核跑分约 2770，多核约 11829。这个成绩在同价位 VPS 里属于第一梯队，磁盘随机读写也完全满足常规 Web、数据库等工作负载。

---

## 三大机房延迟与三网路由实测

这才是大家最关心的部分。

DMIT 性能测试的核心其实不在 CPU 跑分——在延迟和路由稳定性。普通机器装个 EPYC 谁都能做，但晚高峰三网都不抖，这个很难复制。

### 洛杉矶 LAX.Pro（Premium / CN2 GIA）

根据 VPSDeck 在 2026 年 2 月 4 日晚 21-23 点的实测（正处于晚高峰）：

- 安徽电信 500Mbps 宽带下，单线程接近跑满
- 上海联通 300Mbps，多次测试基本稳定
- 安徽移动 500Mbps 企业带宽，受 QoS 限制略有压缩

延迟方面，洛杉矶到国内三网平均约 150-180ms，在同等距离的美西节点里属于最低档次延迟。晚高峰延迟图基本是平的。

**路由**：三网回程全程 CN2 GIA，没有绕路，没有 4837 这类经济线路参与。

### 洛杉矶 LAX.EB（Eyeball / CMIN2）

电信、联通回程走 AS9929 精品线路，移动走 CMIN2。延迟略高于 Pro 系列约 10ms，但价格差了不少。

适合移动用户优先、或者预算有限但还想要比普通机器好的情况。

### 香港 HKG.Pro（Premium / CN2 GIA）

香港到大陆的物理距离没得说——延迟通常 20-50ms，比洛杉矶快了差不多三倍。

用过香港 Pro 系列的用户，访问大陆网站时 ping 值基本控制在 30ms 以内，早高峰晚高峰差异很小。这就是物理距离的优势，跟线路优化关系没有洛杉矶那么大。

### 日本东京 TYO.Pro（Premium / CN2 GIA）

东京 Pro 的延迟介于香港和洛杉矶之间，测试数据显示：

- 上海电信 85-150ms（走 NTT 骨干直连）
- 深圳联通绕路稍多但 V6 直连情况好很多
- 移动表现最稳定，双程 CMI 优质线路

特别适合亚太区用户，游戏服务器首选，延迟表现对亚洲玩家友好。

---

## 所有套餐价格一览表

👉 [对比所有套餐，选最适合你的方案](https://www.dmit.io/aff.php?aff=18446)

### 洛杉矶 LAX — Premium 系列（AN4 平台，CN2 GIA）

| 套餐 | CPU/内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|---------|------|------|------|------|------|
| TINY | 1核/2GB | 20GB SSD | 1000GB | 1Gbps | $88.88/年 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=237) |
| Pocket | 2核/2GB | 40GB SSD | 1500GB | 4Gbps | $159.98/年 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=238) |
| STARTER | 2核/2GB | 80GB SSD | 3000GB | 10Gbps | $29.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=239) |
| MINI | 4核/4GB | 80GB SSD | 5000GB | 10Gbps | $58.88/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=240) |
| MICRO | 4核/4GB | 160GB SSD | 7000GB | 10Gbps | $74.99/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=241) |
| MEDIUM | 6核/8GB | 160GB SSD | 15000GB | 10Gbps | $168.88/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=242) |
| LARGE | 8核/16GB | 320GB SSD | 25000GB | 10Gbps | $338.88/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=243) |
| GIANT | 12核/24GB | 640GB SSD | 50000GB | 10Gbps | $619.99/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=244) |

### 洛杉矶 LAX — Premium 系列（AN5 平台，EPYC 9005，CN2 GIA）

| 套餐 | CPU/内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|---------|------|------|------|------|------|
| TINY | 1核/2GB | 20GB SSD | 1000GB | 1Gbps | $119.99/年 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=100) |
| Pocket | 2核/2GB | 40GB SSD | 1500GB | 4Gbps | $203.90/年 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=137) |
| STARTER | 2核/2GB | 80GB SSD | 3000GB | 10Gbps | $38.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=56) |
| MINI | 4核/4GB | 80GB SSD | 5000GB | 10Gbps | $76.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=58) |
| MICRO | 4核/4GB | 160GB SSD | 7000GB | 10Gbps | $99.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=81) |
| MEDIUM | 6核/8GB | 160GB SSD | 15000GB | 10Gbps | $219.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=82) |

### 洛杉矶 LAX — Eyeball 系列（AN4 平台，AS9929/CMIN2）

| 套餐 | CPU/内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|---------|------|------|------|------|------|
| TINY | 1核/2GB | 20GB SSD | 1500GB | 2Gbps | $88.88/年 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=245) |
| Pocket | 2核/2GB | 40GB SSD | 3000GB | 4Gbps | $159.98/年 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=246) |
| STARTER | 2核/2GB | 80GB SSD | 5000GB | 10Gbps | $29.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=247) |
| MINI | 4核/4GB | 80GB SSD | 10000GB | 10Gbps | $58.88/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=248) |
| MICRO | 4核/4GB | 160GB SSD | 14000GB | 10Gbps | $74.99/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=249) |
| MEDIUM | 6核/8GB | 160GB SSD | 30000GB | 10Gbps | $168.88/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=250) |

### 洛杉矶 LAX — Eyeball 系列（AN5 平台，EPYC 9005，CMIN2）

| 套餐 | CPU/内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|---------|------|------|------|------|------|
| TINY | 1核/2GB | 20GB SSD | 1500GB | 2Gbps | $119.99/年 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=189) |
| Pocket | 2核/2GB | 40GB SSD | 3000GB | 4Gbps | $203.90/年 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=190) |
| STARTER | 2核/2GB | 80GB SSD | 5000GB | 10Gbps | $38.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=191) |
| MINI | 4核/4GB | 80GB SSD | 10000GB | 10Gbps | $76.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=192) |
| MICRO | 4核/4GB | 160GB SSD | 14000GB | 10Gbps | $99.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=193) |
| MEDIUM | 6核/8GB | 160GB SSD | 30000GB | 10Gbps | $219.90/月 | [ 立即选购](https://www.dmit.io/aff.php?aff=18446&pid=194) |

> 各机房 Tier 1 / 香港 / 东京全系套餐及最新库存，请前往官网查看完整列表：
> 
> 👉 [查看 DMIT 官网所有套餐与实时库存](https://www.dmit.io/aff.php?aff=18446)

---

## 哪个机房、哪条线路适合你？

选 DMIT 最容易踩的坑，就是看价格选套餐，没想清楚自己的使用场景。

**电信用户、业务面向国内**：洛杉矶 LAX.Pro 或香港 HKG.Pro，三网回程 CN2 GIA，延迟和稳定性都是顶配。HKG.Pro 延迟更低，LAX.Pro 价格更亲切。

**联通 / 移动用户、预算有限**：洛杉矶 LAX.EB 系列，走 AS9929/CMIN2 优化，AN4 平台年付 $88.88 起，性价比在同档位里很突出。

**面向亚太或全球部署、不需要大陆优化**：东京或香港 T1 系列，年付 $36.9 起，不限流量超量后限速而非断线。

**需要 DDoS 高防的建站**：圣何塞 SJC.T1 系列，自带 20Gbps DDoS 防护，价格包含在内而非额外收费。

---

## 实际用户反馈

这件事说真的，DMIT 的口碑在 VPS 社区里属于比较稳定的那类。

根据 NodeSeek、Hostloc 等社区的长期用户反映，CN2 GIA 线路在晚高峰（北京时间 20-23 点）依然保持稳定，这是他们最常被引用的优势。一位在 Lily's Life Lessons 上分享三年使用经历的站长表示，即使在晚高峰访问他托管在 DMIT 上的网站，国内的 ping 值通常仍维持在 150ms 以下。

DMIT 在 2025 年下半年经历了一次对香港和东京机房的持续 DDoS 攻击。事后他们的处理方式是：主动为受影响客户补偿服务器资源，同时升级网络防御基础设施。这个处理方式在社区里获得的评价，比那次攻击本身造成的负面印象要正面得多。

退款政策方面：购买 3 天内、流量用量不超过 30GB，可申请全额退款（扣除支付网关手续费）；30 天内按剩余服务价值比例退。

👉 [以 $88.88/年 开始体验 DMIT LAX CN2 GIA 线路](https://www.dmit.io/aff.php?aff=18446&pid=237)

---

## 如何做 DMIT 性能测试：自己跑一遍

如果你想在购买前自己测试一下 DMIT 各机房的延迟和路由，DMIT 提供了官方 Looking Glass 工具。

1. 打开 `https://lg.dmit.sh/`
2. 在顶部选择机房节点（LAX Pro / LAX EB / HKG Pro / TYO Pro 等）
3. 输入你的 IP 地址，执行 ping 测试和 traceroute
4. 重点观察回程路由跳数和延迟表现，晚高峰时段测试更有参考价值

几个官方测试 IP，可以直接 ping 来判断延迟：

- 洛杉矶 Pro 系列测试 IP：`154.17.12.22`
- 香港 Pro 系列测试 IP：`103.117.100.16`
- 日本 Pro 系列测试 IP：`154.12.190.32`

---

## 优惠码汇总（使用前请自行验证有效性）

DMIT 的优惠码通常有时效性，以下是目前多方来源有记录的优惠码，建议在结算页面 "Apply Promo Code" 栏输入并点击 "Validate Code" 验证后使用：

- `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF`：洛杉矶 EB 方案，季付及以上享 20% 循环折扣
- `HKG-T1-ANNUALLY-45OFF-RECUR`：香港 T1 年付套餐，45% 循环折扣 + 升级配置（更多 vCPU、双倍磁盘、更高内存）
- `202510_HKG_TYO_PRO_20OFF_RECURRING`：香港及东京 Pro 套餐，季付及以上享 8 折循环优惠

注意：月付订单通常不适用大部分优惠码，需季付或年付才能激活折扣。

---

## 常见问题 FAQ

**Q：DMIT 的 DMIT 性能测试数据在哪里看？**

A：DMIT 官方提供 Looking Glass 工具（`https://lg.dmit.sh/`），可以测试各机房的延迟和路由。社区用户实测跑分数据可以在 NodeSeek、Hostloc、VPSDeck 等平台搜索。YABS 脚本跑分是目前最常见的测试方式，包含 CPU 性能、磁盘 I/O、网络速率三项。

**Q：流量用完了会断线吗？**

A：不会。DMIT 的策略是流量超额后限速，不中断服务。T1 系列超量后自动降速到 50-100Mbps；Premium 部分套餐超量后也有类似的不断网限速机制，月初流量重置后自动恢复正常速率。

**Q：IP 被墙怎么办？**

A：Premium 和 Eyeball 系列支持每 15 天免费申请一次换 IP（前提是 IP 确实被 GFW 封锁）。超出免费次数后，更换一次收费 $5。T1 系列的 IP 可用性不做保证，如需保障可在购买时勾选 IP Guarantee+ 服务。

**Q：DMIT 支持哪些付款方式？**

A：支持信用卡（Visa、MasterCard）、PayPal、支付宝、微信支付及比特币等加密货币，对国内用户来说支付很方便。

**Q：AN4 和 AN5 平台有什么区别，该选哪个？**

A：AN5 平台采用更新的 AMD EPYC 9005 系列处理器（与 AN4 的 7002/7003 系列相比，单核性能更强，Geekbench 6 单核约 2770 对比 AN4 的约 1344）。价格上 AN5 略高。如果 CPU 密集型工作负载较多，选 AN5；如果主要是网络转发、建站等轻量任务，AN4 性价比更高。

**Q：能不能先买一个月试试？**

A：可以，DMIT 支持月付，可以先小额测试线路和稳定性，满意后再考虑年付节省成本。购买后 3 天内、流量不超过 30GB，可申请全额退款。

---

## 一句话结论

DMIT 的定位很清楚：你花更多的钱，换来的是晚高峰不抖的线路、不超售的服务器资源，以及 30 分钟内响应的工单支持。

如果你的业务有大陆用户，或者你已经被那种"白天快晚上慢"的 VPS 折腾够了，DMIT 是值得认真考虑的选项。如果你只是测试项目或者跑低流量个人博客，那贵一倍的价格可能没有必要。

判断标准就这一条：你的网络性能会不会直接影响业务收入？会影响的，DMIT 值这个价。

👉 [前往 DMIT 查看全部套餐与当前库存](https://www.dmit.io/aff.php?aff=18446)
