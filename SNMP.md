# SNMP（Simple Network Management Protocol）
> 一种非常老但是极其通用的网络/系统管理协议
- 用于交换机、路由器、防火墙，服务器、存储

SNMP 有两种“玩法”

方式 | 简单理解
-- | --
Polling（轮询） | 监控系统定时去“问”设备：你还好吗？
Trap（告警） | 设备一出事，自己“喊”给监控系统


# Trap
protocol/port: UDP/162

Limit
- UDP，有丢包可能


