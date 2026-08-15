

# 机械师F117B-Hackintosh

## 参考资料

[机械革命EFI配置](https://github.com/cmbs2019/Mechrevo-hackintosh)

[黑果小兵的部落阁](https://blog.daliansky.net/)

## 配置与驱动情况

- 型号：机械师 F117B1
- 处理器：Intel(R) Core(TM) i7-8750H CPU @ 2.20GHz（完美驱动，变频正常）
- 集成显卡：Intel UHD Graphics 630（完美驱动，4G 显存）
- 独立显卡：GTX 1050Ti（自10.13.6起N卡无法驱动，HDMI、DP 依赖独显，亦未驱动）
- 无线网卡：Dell DW1820A（Wi-Fi、蓝牙均完美驱动，支持 AirDrop，随航未测试）
- 运行内存：32.00 GB（完美驱动）
- 固态硬盘：海康威视 C2000 512G（完美驱动）
- 内建屏幕：4K 分辨率（完美驱动）
- 内建声卡：Realtek ALC269（完美驱动）

## 其他驱动情况

- 支持安卓 USB 网络共享
- 睡眠唤醒完全正常
- 电源管理完美驱动
- USB总线3.1、2.0完美驱动，包括后置 TypeC
- 触控板完美驱动，支持所有手势

## 偶遇问题处理

- 偶遇声卡失效时，关机再开机即可（可能经常遇到，概率15%）
- 偶遇蓝牙无法连接设备 / 连接后立即断开，拔电源后关机，按住电源键不松10秒左右，然后静置 5 分钟，再次开机即可（几乎遇不到，概率1%）

- 部署说明：请将本仓库提供的 EFI 文件夹完整替换至启动盘，并在 BIOS 中关闭 Secure Boot 与 Fast Boot。

## 联系我

yongshuai98@qq.com
