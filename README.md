# OpenLink

<div align="center">

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-10.0-purple.svg)](https://dotnet.microsoft.com/)
[![SqlSugar](https://img.shields.io/badge/SqlSugar-5.1.4+-orange.svg)](https://www.donet5.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue.svg)](https://www.postgresql.org/)

**开源工业协议连接服务**

基于 .NET 10.0 的高性能工业物联网 (IIoT) 协议连接框架

</div>

---

## ✨ 特性

- 🔌 **多协议支持** - Modbus TCP/RTU/ASCII（自研实现）
- 🚀 **高性能** - 异步 I/O，支持大规模设备并发连接
- 🔧 **可扩展** - 模块化设计，易于添加新协议
- 📡 **多种通信方式** - HTTP REST API / WebSocket / MQTT / gRPC
- 🧮 **NCalc 表达式引擎** - 灵活的数据转换和计算
- 🗄️ **SqlSugar ORM** - 高效的数据库访问
- ☁️ **云原生** - 支持 Docker / Kubernetes 部署

## 🏗️ 技术栈

| 类别 | 技术 | 版本 |
|------|------|------|
| **运行时** | .NET | 10.0 |
| **ORM** | SqlSugar | 5.1.4+ |
| **数据库** | PostgreSQL | 16 |
| **缓存** | Redis | 7.x |
| **表达式引擎** | NCalc | 3.8+ |
| **MQTT** | MQTTnet | 4.3+ |

## 📦 项目结构

```
OpenLink/
├── src/
│   ├── OpenLink.Core/        # 核心库
│   ├── OpenLink.Modbus/      # Modbus 自研实现
│   ├── OpenLink.Data/        # SqlSugar 数据访问层
│   ├── OpenLink.Mqtt/        # MQTT 服务
│   └── OpenLink.Api/         # Web API 服务
├── examples/                 # 示例项目
├── tests/                    # 单元测试
└── docs/                     # 文档
```

## 🚀 快速开始

### 环境要求

- .NET 10.0 SDK
- PostgreSQL 16+
- Redis 7.x

### 安装

```bash
git clone https://github.com/YooungShang/OpenLink.git
cd OpenLink
dotnet restore
```

### 运行

```bash
cd src/OpenLink.Api
dotnet run
```

## 📖 文档

- [架构设计](Docs/ARCHITECTURE.md)
- API 文档（开发中）
- 协议说明（开发中）

## 🤝 贡献

欢迎贡献！请阅读 [贡献指南](CONTRIBUTING.md) 了解详情。

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

## 📄 许可证

本项目采用 [Apache License 2.0](LICENSE) 开源许可证。

```
Copyright 2026 YooungShang

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

## 🙏 致谢

- [SqlSugar](https://www.donet5.com/) - 优秀的 .NET ORM 框架
- [NCalc](https://github.com/ncalc/ncalc) - 表达式计算引擎
- [MQTTnet](https://github.com/dotnet/MQTTnet) - MQTT 通信库

---

<div align="center">
Made with ❤️ by <a href="https://github.com/YooungShang">YooungShang</a>
</div>
