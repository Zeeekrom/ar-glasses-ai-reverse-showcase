# T1.3 · AR 眼镜 AI 逆向

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**折腾自己日常佩戴的 AR 眼镜：摸清蓝牙通信协议，自己 DIY 加新功能**

> [!IMPORTANT]
> **受邀资料室：这个项目的完整介绍。** 有本页没放的设计说明、结构图、数据和关键代码。第一次来请先申请，获批的邮箱才收得到登录验证码。
>
> [![申请查看](https://img.shields.io/badge/%E7%94%B3%E8%AF%B7%E6%9F%A5%E7%9C%8B-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已获批准？登录 →](https://img.shields.io/badge/%E5%B7%B2%E8%8E%B7%E6%89%B9%E5%87%86%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/t1-3/)

## 想法

消费级 AR 眼镜通常只能用官方配套 App，想加点自己真正需要的功能很受限制。这个项目拿自己日常戴的个人 AR 眼镜直接动手 **DIY**：在不刷固件、不拆机的前提下摸清蓝牙控制协议，自己写一套轻量客户端往眼镜里加新功能。

## 护机操作底线

- **保住眼镜不变砖**：只在蓝牙协议层操作，不刷固件、不发 OTA 或恢复出厂命令、不做物理拆解。
- **先看再写**：只发看明白了、可恢复的指令。
- **不分发专有材料**：不公开官方 App、固件包、原始抓包日志与个人设备标识。

## 进展

- **2026 年 11 月 14 日**：完成本地 BLE 广播扫描与只读 GATT 枚举。
- **下一步**：自定义文本显示。

## 状态

早期硬件协议验证中（BLE 层已核验，文本显示待实测）。这里不公开原始抓包与专有二进制。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是做过可穿戴设备只读协议研究，欢迎交流：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 13 日。这是个人的独立研究，和设备厂商没有关系，也没有得到其认可。

© 2026 AR Glasses AI Reverse，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
