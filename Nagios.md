监控系统运行状态、网络服务和硬件资源的软件

[open source](https://github.com/NagiosEnterprises/nagioscore)
- license: GPL v2

# scripting
当你手写一个脚本交给 Nagios 运行时，Nagios 只看两样东西：
- Exit Code
  - 0: OK
  - 1: WARNING
  - 2: CRITICAL
  - 3: UNKNOWN
- STDOUT：Nagios 会把 STDOUT 的第一行文字显示在监控面板上。
