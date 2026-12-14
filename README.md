# TakeLost.money · 钱包自救手册

作者 / Author：He Fangsheng (贺方升 / 贺去病; also known as Dosen) · [hequbing.com](https://www.hequbing.com)

本项目的官网卡片：[TakeLost.money · 钱包自救手册](https://www.hequbing.com/#p-takelost-money)

Non-custodial, owner-led wallet safety and protocol sunset research.

## 给谁用

在旧链、旧应用里还有资产没领、没对过账的人。

## 解决什么

有些链和应用正在关停或迁移，窗口一过就很难再核对。本仓把七个案例（Abstract、Galxe、Silicon、Fluence、Balancer、zkSync Lite、Polygon zkEVM）的官方公告时间与影响整理成一张期限表，并给出**完全在本人设备上完成**的对账方法：按资产逐行核对历史数量与最新状态；接口失败、证据缺失或公告冲突时保留空值，不把空白写成余额为零。

完整手册在 [`PROTOCOLS.md`](PROTOCOLS.md)（资料核对日期 2026-12-12）。仓内的 `index.html` 是同主题的本地自查页，域名尚未正式上线。

## 边界

- 不索取私钥、助记词或完整账单；不联系第三方代领。
- 本手册只整理公告与对账方法，未核验任何个人持仓或领取资格。
- 日期只有年月日的沿用公告原文，不自行补精确时刻。

<!-- xlink:related -->

## 相关项目

- [BTC 量子雷达](https://github.com/dongsheng123132/btc-quantum-radar): 零私钥、纯前端只读的比特币公钥量子暴露体检。
- [Reclaim 钱包自救](https://github.com/dongsheng123132/reclaim-wallet-rescue): 全本地的助记词碎片扫描、乱序恢复与多链盘点。
- [chain-audit-cli](https://github.com/dongsheng123132/chain-audit-cli): 零签名只读多链对账 CLI，报告带原始响应哈希。

全部项目见[官网项目索引](https://www.hequbing.com/#p-takelost-money)。
