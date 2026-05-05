# Tags
- monitoring
- observability
- service management


## Q：SolarWinds 是否能做 Raw Alert Pass-through？
可以，但通常是通过“陷阱转发（Trap Forwarding）”实现的。
- SolarWinds 内置了 SNMP Trap Viewer（在较新版本中整合进 Log Analyzer）。它具备一种“原封不动”转发的能力：
  - 当 SolarWinds 接收到来自网络设备的 SNMP Trap 后，它可以触发一个 Forward Trap 的动作。
  - 它会将原始的 Trap 包重新封装，转发给下游


## Q: SolarWinds 自己可以作为 SNMP 的源（Source）吗？
可以。它不仅能转发，还能“自发”。
- SolarWinds 可以在其 Alert Manager 中定义 Send SNMP Trap 动作。
- 即使源头不是 SNMP，SolarWinds 也可以把这个状态转换成一个全新的 SNMP Trap 发送出去。
- 你可以自定义 Trap 的 OID 和 Varbinds（变量绑定）。这时候 SolarWinds 扮演的是一个 SNMP Agent 的角色。

## Q: 作为下游，BMC Remedy 能接 SolarWinds 的 SNMP 吗？
完全可以，这是经典的 ITSM 集成方式。

BMC Remedy 本身不直接“听”网络端口，它通常通过以下组件来接收 SolarWinds 的 SNMP 信号：
- （传统方式）： 通过 BMC Helix Operations Management (BHOM) 或 Event Manager (BEM)。这些组件充当 SNMP Receiver，接收到 SolarWinds 发来的 Trap 后，解析其内容并调用 Remedy API 创建工单。
- （现代方式）： 使用 BMC Helix Intelligent Integrations (BHII)。这是一个专门的集成层，可以直接监听 UDP 162 端口（SNMP的端口），并将接收到的数据通过 JSLT 映射转换成 Remedy 的 Incident。



# 数据平面建议：
在 SolarWinds 的 Trigger Action 配置中，不要使用简单的 Forward Trap，而要使用 Send SNMP Trap。

注入语义：
在发给 BMC 的 Trap 变量（Varbinds）中，硬编码一个优先级字段。

例如： 在 Varbind 1.3.6.1.4.1.11307... 中放入 ${N=Alerting;M=Severity}。

结果：
当 BMC 收到这个 Trap 时，它不需要再去查表猜这个告警严重不严重，直接读这个字段就能触发 Remedy 的 Auto-Assignment 和 SLA 计时器。

总结：
SolarWinds 有能力“不带脑子”转发（Pass-through），也有能力“带上脑子”生成（Source）。为了解决你之前提到的优先级和自动路由问题，你必须让它扮演“带脑子”的角色。