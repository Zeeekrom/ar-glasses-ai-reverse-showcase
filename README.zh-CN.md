# T1.3 · AR 眼镜 AI 逆向

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**面向个人 AR 眼镜的只读蓝牙协议研究与安全最小客户端探索**

## 想法

消费级 AR 眼镜通常绑定官方 App，扩展空间有限。这项研究以自己日常佩戴的个人设备为对象，探索在不刷固件、不拆机的前提下，通过只读协议观测能否做出一个最小化文本推送客户端（用于智能体完成提醒、课堂字幕辅助或公交到站提示）。

## 安全与合规边界

- **只做蓝牙层，不变砖不拆机**：不刷固件、不发 OTA 或恢复出厂命令、不做物理拆解。
- **先只读后写入**：先完成广播与只读 GATT 枚举，有明确证据后才发可恢复的纯文本显示指令。
- **不分发专有材料**：不公开官方 App、固件包、原始抓包日志与个人设备标识。

## 进展

- **2026 年 11 月 14 日**：完成本地 BLE 广播扫描与只读 GATT 枚举，核对并确认 BLE 协议层与前代公开资料的延续性。
- **下一步**：验证最小可恢复提词器文本显示帧，再构建轻量通知客户端。

## 状态

早期硬件协议验证中（BLE 层已核验，文本显示待实测）。这里不公开原始抓包与专有二进制。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是做过可穿戴设备只读协议研究，欢迎交流：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 6 日。这是个人的独立研究，和设备厂商没有关系，也没有得到其认可。

© 2026 AR Glasses AI Reverse，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
