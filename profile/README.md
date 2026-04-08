
搜"sharktech 100TB"的人，通常不是随便看看的。

要么是在跑高带宽业务——CDN分发、视频流、游戏服务器，或者某些每天数据吞吐量大得吓人的应用；要么就是被别家服务商的超额账单烧怕了，想找个带宽包含量大、价格稳定、不会突然给你来个"带宽超限"通知的供应商。

Sharktech正好是为这种需求而生的。

成立于2003年，美国拉斯维加斯起家，现在在洛杉矶、拉斯维加斯、丹佛、芝加哥、阿姆斯特丹五个地点运营数据中心。超过20年，没换品牌，没被收购，就一直在做服务器这件事。每台服务器标配10Gbps端口、300TB月流量、DDoS防护——没有隐性费用，没有"流量公平使用政策"那种耍花招。

所以，Sharktech的100TB到底是怎么一回事？值不值得选？怎么选才能省钱？这篇来捋清楚。

---

## 先说说：带宽费用的常见坑

很多服务商的套餐页面写着"大流量"，点进去看配置，发现：

- 基础套餐只包含1TB或5TB，剩下的按量计费
- "不限流量"实际上是限速，超过某个阈值就降到1Mbps
- 10Gbps端口要额外付费，不是标配
- DDoS防护是附加服务，每个IP额外收费

Sharktech走的路完全不同。他们的定价逻辑是：你付一个月租金，就知道这个月花多少。服务器标配10Gbps端口、300TB月流量、DDoS防护全包进去，不搞附加收费游戏。

那"100TB"是什么意思？是指100TB月流量的带宽配置选项——Sharktech的服务器在下单时可以根据需求在带宽量上做定制，但目前官网列出的标准套餐默认提供300TB/月，对于大多数高带宽需求来说，这个量已经相当充裕。需要精确匹配100TB量级带宽的用户，可以联系Sharktech销售团队定制，他们支持定制配置。

👉 [查看Sharktech最新服务器配置和价格](https://portal.sharktech.net/aff.php?aff=1626)

---

## 当前有哪些省钱方式

在正式看套餐表之前，先说优惠——不然下单的时候少省了钱就亏了。

**① 促销码 Y5YET1Z9EK：终身享9折**

这是目前流传最广的一个Sharktech优惠码，适用于裸金属专用服务器和云服务，每月账单都打折，不是只有第一个月有效。注意是"终身循环折扣"——意思是只要续费，每期都便宜10%。

针对阿姆斯特丹节点的用户，同一个码还能享受20%的循环折扣。

**② 促销码 WHTFALL：云虚拟数据中心立减33%**

专门针对Cloud Virtual Data Center（CVDC）服务，折后起步价约$26/月，适合需要OpenStack云基础设施的用户。

**③ Smart VPS长周期自动折扣**

Smart VPS产品线不需要输入任何优惠码，结账时选择账单周期就自动打折：

| 账单周期 | 折扣力度 |
|---------|---------|
| 月付 | 无折扣，标准价 |
| 季付 | 自动75折（省25%） |
| 半年付 | 自动65折（省35%） |
| 年付 | 自动5折（省50%） |

Tiny VPS月付$7.95，年付只需$3.98/月，差了一倍。对于长期跑的项目，这个折扣非常实在。

👉 [立即查看Smart VPS优惠计划](https://portal.sharktech.net/aff.php?aff=1626)

---

## 完整套餐对比表：裸金属专用服务器

Sharktech的裸金属服务器覆盖五个数据中心，每个节点的可用配置略有差异。以下汇总当前官网在售的全部主要配置：

### 🌐 洛杉矶（Los Angeles）

| 处理器 | 内存 | SATA存储 | NVMe存储 | 网络 | 流量 | 月价 | 下单 |
|--------|------|----------|----------|------|------|------|------|
| Dual Xeon E5-2695v4 (72核) | 64GB | 6×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $209/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=742&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon E5-2695v4 (72核) | 64GB | 12×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $249/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=743&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| Dual Xeon E5-2695v4 (72核) | 64GB | 24×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $329/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=747&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 6×2.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $249/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=636&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | — | 2×M.2+6×U.2 / 2TB NVMe | 10Gbps | 300TB | $269/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=766&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 8×3.5" | 4×M.2+4×U.2 / 2TB NVMe | 10Gbps | 300TB | $329/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=664&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| AMD EPYC 7702P (128核) | 128GB | — | 14×U.2 / 2TB NVMe | 10Gbps | 300TB | $399/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=729&language=english&carttpl=dedicated_cart_V2&aff=1626) |

### 🌐 拉斯维加斯（Las Vegas）

| 处理器 | 内存 | SATA存储 | NVMe存储 | 网络 | 流量 | 月价 | 下单 |
|--------|------|----------|----------|------|------|------|------|
| Dual Xeon E5-2695v4 (72核) | 64GB | 6×2.5" | 1×M.2 / 2TB NVMe | 10Gbps | 300TB | $199/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=741&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon E5-2695v4 (72核) | 64GB | 6×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $209/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=742&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 3×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $239/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=660&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 6×2.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $249/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=636&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | — | 2×M.2+6×U.2 / 2TB NVMe | 10Gbps | 300TB | $269/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=766&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| AMD EPYC 7702P (128核) | 128GB | — | 14×U.2 / 2TB NVMe | 10Gbps | 300TB | $399/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=729&language=english&carttpl=dedicated_cart_V2&aff=1626) |

### 🌐 丹佛（Denver）

| 处理器 | 内存 | SATA存储 | NVMe存储 | 网络 | 流量 | 月价 | 下单 |
|--------|------|----------|----------|------|------|------|------|
| Dual Xeon E5-2695v4 (72核) | 64GB | 6×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $209/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=700&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 3×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $239/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=704&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | — | 2×M.2+6×U.2 / 2TB NVMe | 10Gbps | 300TB | $269/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=770&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 8×3.5" | 4×M.2+4×U.2 / 2TB NVMe | 10Gbps | 300TB | $329/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=703&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| AMD EPYC 7702P (128核) | 128GB | — | 14×U.2 / 2TB NVMe | 10Gbps | 300TB | $399/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=730&language=english&carttpl=dedicated_cart_V2&aff=1626) |

### 🌐 芝加哥（Chicago）

| 处理器 | 内存 | SATA存储 | NVMe存储 | 网络 | 流量 | 月价 | 下单 |
|--------|------|----------|----------|------|------|------|------|
| Dual Xeon E5-2695v4 (72核) | 64GB | 12×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $249/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=702&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon E5-2695v4 (72核) | 64GB | 24×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $329/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=701&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | — | 2×M.2+6×U.2 / 2TB NVMe | 10Gbps | 300TB | $269/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=770&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 8×3.5" | 4×M.2+4×U.2 / 2TB NVMe | 10Gbps | 300TB | $329/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=703&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | — | 4×M.2+10×U.2 / 2TB NVMe | 10Gbps | 300TB | $349/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=705&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| AMD EPYC 7702P (128核) | 128GB | — | 14×U.2 / 2TB NVMe | 10Gbps | 300TB | $399/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=730&language=english&carttpl=dedicated_cart_V2&aff=1626) |

### 🌐 阿姆斯特丹（Amsterdam）

| 处理器 | 内存 | SATA存储 | NVMe存储 | 网络 | 流量 | 月价 | 下单 |
|--------|------|----------|----------|------|------|------|------|
| Dual Xeon E5-2695v4 (72核) | 64GB | 6×2.5" | 1×M.2 / 2TB NVMe | 10Gbps | 300TB | $189/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=737&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon E5-2695v4 (72核) | 64GB | 6×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $199/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=738&language=english&carttpl=dedicated_cart_V2&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 3×3.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $229/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=661&carttpl=dedicated_cart_V2&language=english&aff=1626) |
| Dual Xeon Gold 6148 (80核) | 128GB | 6×2.5" | 4×M.2 / 2TB NVMe | 10Gbps | 300TB | $239/月 |  [立即订购](https://portal.sharktech.net/cart.php?a=add&pid=638&carttpl=dedicated_cart_V2&language=english&aff=1626) |

> 💡 阿姆斯特丹节点使用优惠码 **Y5YET1Z9EK** 额外享受20%循环折扣，比其他节点力度更大，服务欧洲用户的团队值得重点关注。

---

## Smart VPS套餐对比表

不想上裸金属服务器？Smart VPS同样跑在Xeon Gold处理器 + 企业级NVMe存储上，入门门槛低很多：

| 套餐名 | vCPU核心 | 内存 | NVMe存储 | 流量 | 端口 | DDoS防护 | 月付价 | 年付价（5折） |
|--------|---------|------|----------|------|------|---------|--------|--------------|
| Tiny | 1 | 1GB | 40GB | 4TB | 10Gbps | 60Gbps | $7.95 | $3.98 |
| Small | 2 | 2GB | 60GB | 8TB | 10Gbps | 60Gbps | 按需 | — |
| Medium | 4 | 4GB | 80GB | 16TB | 10Gbps | 60Gbps | 按需 | — |
| Large | 8 | 8GB | 120GB | 32TB | 10Gbps | 60Gbps | 按需 | — |
| XL | 16 | 16GB | 200GB | 64TB | 10Gbps | 60Gbps | 按需 | — |
| 自定义 | 可定制 | 可定制 | 最高2TB | 最高300TB | 10Gbps | 60Gbps | 联系销售 | — |

所有Smart VPS套餐支持在五个数据中心之间灵活部署，同一账户下可以在洛杉矶开一台、阿姆斯特丹开三台、芝加哥再开两台——统一一个后台管理。

👉 [选择Smart VPS套餐，最低$3.98/月起](https://portal.sharktech.net/aff.php?aff=1626)

---

## 哪种情况下选哪个套餐

来说几个实际场景，对号入座省得纠结。

**场景一：游戏服务器运营商，需要抗DDoS**

这是Sharktech口碑最强的场景。Dingdian Network Co., LTD的评价很直接——游戏服务器经常遭受3Gbps到8Gbps的DDoS攻击，服务器"从不掉线"。裸金属服务器DDoS防护覆盖三到七层，Smart VPS标配60Gbps防护。

推荐选洛杉矶或拉斯维加斯节点，延迟对亚太用户友好；用专用服务器配置时，Dual Xeon Gold 6148 $249/月那档性价比最高。

**场景二：视频/内容分发，流量大但不想被超额计费**

月流量300TB、10Gbps端口，这个组合对内容分发来说很够用。没有"流量公平使用政策"，没有降速，流量用完才收超额费（价格透明可查）。

推荐直接上裸金属，选SATA盘槽位多的型号，存储成本更低。

**场景三：出海业务需要美西节点面向亚太**

洛杉矶和拉斯维加斯节点对中国大陆和东南亚的连通性相对不错，支持Alipay付款，在需要美国基础设施但受众在亚洲的场景中很实用。

**场景四：预算有限，先试水**

Smart VPS Tiny，月付$7.95，年付$3.98/月，把小项目跑起来先。如果业务增长需要更多资源，随时可以通过控制台升级，不需要迁移数据重新部署。

---

## 几个需要提前知道的事

说优点的文章满大街都是，但有几个地方还是提前了解比较好：

**无退款政策。** Sharktech明确声明所有款项不退，包括setup费用和月费。这在裸金属和VPS行业里不罕见，但如果你对服务不确定，建议先从月付Smart VPS开始试，别一上来就预付年费裸金属。

**非托管服务。** 服务器交给你之后，系统配置、软件安装、安全加固都是你的事。Sharktech的24/7技术支持处理硬件和网络层面的问题，不负责帮你配置Nginx或排查代码问题。

**cPanel额外收费。** 如果你需要cPanel/WHM，VPS版$25/月，专用服务器版$39/月，不包含在套餐价格里。

这些不是什么大问题，但知道了就不会下单后出现意外。

---

## 最省钱的下单时机和方法

总结一下最优策略：

- **裸金属专用服务器**：下单时输入 **Y5YET1Z9EK**，每月账单享受10%循环折扣；阿姆斯特丹节点使用同一优惠码享20%
- **Smart VPS**：选年付账单周期，自动打5折，无需输入优惠码
- **云虚拟数据中心（CVDC）**：使用 **WHTFALL**，享33%循环折扣，起步价约$26/月
- **付款方式**：支持信用卡、PayPal、电汇、西联汇款、支付宝（Alipay）、加密货币——选适合自己的即可

如果业务需要稳定的大带宽、内置DDoS防护、不想为超额流量提心吊胆，Sharktech这套组合在这个价位段里很难找到同等竞争力的替代。

👉 [前往Sharktech查看当前可用配置](https://portal.sharktech.net/aff.php?aff=1626)

---

## 小结

Sharktech不是靠营销噱头撑了20年的公司。他们在专用服务器和高带宽基础设施这个赛道里深耕，用透明定价、标配DDoS防护、和真人24/7技术支持建立起口碑。

如果你搜"sharktech 100TB"是因为需要大流量、稳定抗攻击的服务器，答案在这里：五个数据中心、10Gbps端口、300TB月流量、从$189/月起、有折扣码可以进一步降低成本。

配置没有复杂的选项组合，价格没有隐藏费用，下单流程直接清楚。

👉 [点击查看完整配置清单，找到最适合你的那一款](https://portal.sharktech.net/aff.php?aff=1626)
