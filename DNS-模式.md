# DNS 模式

## 原始

经典 sing-box DNS 处理流程。

## 精准查询 （DNS 泄漏）

遇到未知域名时，使用本地 DNS 进行解析。

## 精准查询（高查询耗时）

遇到未知域名时，使用 启用 DNS client subnet 的远程 DNS 进行解析。

## FakeDNS

对于 Tun 入站 DNS 下发假 IP。