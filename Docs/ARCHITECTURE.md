# OpenLink - 开源工业协议连接服务

## 📋 项目概述

OpenLink 是一个基于 **C# .NET 10.0** 的开源工业协议连接服务框架，旨在为工业物联网 (IIoT) 场景提供统一的协议适配层，支持多种工业协议的接入、数据采集和设备管理。

### 核心目标

- **统一抽象**：为不同工业协议提供统一的访问接口
- **高性能**：支持大规模设备并发连接
- **可扩展**：模块化设计，易于添加新协议支持
- **云原生**：支持容器化部署，可集成到 Kubernetes 环境
- **开源开放**：MIT 许可证，社区驱动

---

## 🏗️ 系统架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           OpenLink Gateway                              │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐│
│  │  HTTP REST   │  │  WebSocket   │  │   MQTT       │  │   gRPC       ││
│  │   API        │  │  (实时推送)   │  │  (消息总线)   │  │  (高性能)    ││
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘│
│         │                 │                 │                 │         │
│  ┌──────┴─────────────────┴─────────────────┴─────────────────┴───────┐│
│  │                      Core Service Layer                            ││
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐││
│  │  │ Connection  │  │    Data     │  │   Device    │  │   Alarm   │││
│  │  │  Manager    │  │  Processor  │  │  Registry   │  │  Service  │││
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘││
│  │  ┌─────────────┐  ┌─────────────┐                                ││
│  │  │  NCalc      │  │   Data      │                                ││
│  │  │  Engine     │  │  Mapping    │                                ││
│  │  └─────────────┘  └─────────────┘                                ││
│  └───────────────────────────────────────────────────────────────────┘│
│                                                                       │
│  ┌───────────────────────────────────────────────────────────────────┐│
│  │                    Protocol Adapter Layer (自研)                   ││
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              ││
│  │  │   Modbus    │  │   Modbus    │  │   Modbus    │              ││
│  │  │   TCP       │  │   RTU       │  │   ASCII     │              ││
│  │  └─────────────┘  └─────────────┘  └─────────────┘              ││
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              ││
│  │  │   OPC UA    │  │  Siemens    │  │ Mitsubishi  │              ││
│  │  │  (规划)     │  │  S7 (规划)  │  │  MC (规划)  │              ││
│  │  └─────────────┘  └─────────────┘  └─────────────┘              ││
│  └───────────────────────────────────────────────────────────────────┘│
│                                                                       │
│  ┌───────────────────────────────────────────────────────────────────┐│
│  │                    Infrastructure Layer                           ││
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              ││
│  │  │ PostgreSQL  │  │    Redis    │  │   SQLite    │              ││
│  │  │ (主数据库)   │  │  (缓存)     │  │  (本地存储)  │              ││
│  │  └─────────────┘  └─────────────┘  └─────────────┘              ││
│  └───────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────┘
```

### 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│   HTTP REST API / WebSocket / MQTT / gRPC / Dashboard UI    │
├─────────────────────────────────────────────────────────────┤
│                    Service Layer                             │
│   ConnectionManager / DataProcessor / DeviceRegistry        │
│   AlarmService / HistorianService / AuthService             │
│   NCalcEngine / DataMappingService                          │
├─────────────────────────────────────────────────────────────┤
│                    Protocol Layer (自研)                      │
│   IProtocolAdapter (抽象接口)                                │
│   ├── ModbusTcpAdapter (Modbus TCP - 自研实现)               │
│   ├── ModbusRtuAdapter (Modbus RTU - 自研实现)               │
│   ├── ModbusAsciiAdapter (Modbus ASCII - 自研实现)           │
│   ├── OpcUaAdapter (OPC UA - 规划)                          │
│   ├── SiemensS7Adapter (Siemens S7 - 规划)                  │
│   └── MitsubishiAdapter (MC Protocol - 规划)                │
├─────────────────────────────────────────────────────────────┤
│                    ORM Layer (SqlSugar)                       │
│   DbContext / Entity Mapping / Migration                    │
├─────────────────────────────────────────────────────────────┤
│                    Core Layer                                │
│   Models / Interfaces / Extensions / Utilities              │
├─────────────────────────────────────────────────────────────┤
│                    Infrastructure Layer                      │
│   PostgreSQL / Redis / SQLite                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ 技术栈

### 核心框架

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| **运行时** | .NET | 10.0 | 主框架 |
| **Web 框架** | ASP.NET Core | 10.0 | HTTP REST API 和 WebSocket |
| **gRPC** | Grpc.AspNetCore | 2.65+ | 高性能 RPC 通信 |
| **ORM** | SqlSugar | 5.1.4+ | 数据库访问 |
| **表达式引擎** | NCalc | 3.8+ | 数据公式计算 |

### 协议实现 (自研)

| 协议 | 实现方式 | 说明 |
|------|----------|------|
| **Modbus TCP** | 自研 | 完整的 Modbus TCP 主站实现 |
| **Modbus RTU** | 自研 | 完整的 Modbus RTU 主站实现 |
| **Modbus ASCII** | 自研 | 完整的 Modbus ASCII 主站实现 |
| **OPC UA** | 规划中 | 后续版本实现 |
| **Siemens S7** | 规划中 | 后续版本实现 |
| **Mitsubishi MC** | 规划中 | 后续版本实现 |

### 通信协议支持

| 协议 | 库 | 用途 |
|------|-----|------|
| **HTTP/REST** | ASP.NET Core | RESTful API 接口 |
| **WebSocket** | ASP.NET Core | 实时数据推送 |
| **MQTT** | MQTTnet 4.3+ | 消息订阅/发布 |
| **gRPC** | Grpc.AspNetCore | 高性能 RPC |

### 数据存储

| 存储 | 技术 | 用途 |
|------|------|------|
| **主数据库** | PostgreSQL 16 | 设备配置、用户数据、历史记录 |
| **缓存** | Redis 7.x | 连接状态、热数据缓存 |
| **本地存储** | SQLite | 配置备份、离线数据 |

### 监控与运维

| 工具 | 用途 |
|------|------|
| **Prometheus** | 指标收集 |
| **Grafana** | 监控面板 |
| **Seq / Serilog** | 结构化日志 |
| **OpenTelemetry** | 分布式追踪 |

---

## 📦 项目结构

```
OpenLink/
├── src/
│   ├── OpenLink.Core/                        # 核心库
│   │   ├── Abstractions/                     # 抽象接口
│   │   │   ├── IProtocolAdapter.cs           # 协议适配器接口
│   │   │   ├── IConnectionManager.cs         # 连接管理接口
│   │   │   ├── IDataProcessor.cs             # 数据处理接口
│   │   │   └── IDeviceRegistry.cs            # 设备注册接口
│   │   ├── Models/                           # 数据模型
│   │   │   ├── Device.cs                     # 设备模型
│   │   │   ├── DataPoint.cs                  # 数据点模型
│   │   │   ├── ConnectionConfig.cs           # 连接配置
│   │   │   └── ProtocolType.cs               # 协议类型枚举
│   │   ├── Services/                         # 核心服务
│   │   │   ├── ConnectionManager.cs          # 连接管理器
│   │   │   ├── DataProcessor.cs              # 数据处理器
│   │   │   ├── DeviceRegistry.cs             # 设备注册表
│   │   │   └── NCalcEngine.cs                # NCalc 表达式引擎
│   │   ├── Events/                           # 事件定义
│   │   │   ├── DataReceivedEventArgs.cs
│   │   │   ├── ConnectionStateChangedEventArgs.cs
│   │   │   └── AlarmEventArgs.cs
│   │   └── Extensions/                       # 扩展方法
│   │
│   ├── OpenLink.Modbus/                      # Modbus 协议实现 (自研)
│   │   ├── ModbusTcpAdapter.cs               # TCP 适配器
│   │   ├── ModbusRtuAdapter.cs               # RTU 适配器
│   │   ├── ModbusAsciiAdapter.cs             # ASCII 适配器
│   │   ├── Protocol/                         # 协议核心
│   │   │   ├── ModbusFrame.cs                # 帧结构
│   │   │   ├── ModbusFunction.cs             # 功能码定义
│   │   │   ├── ModbusException.cs            # 异常码
│   │   │   └── CrcCalculator.cs              # CRC 计算
│   │   ├── Transport/                        # 传输层
│   │   │   ├── TcpTransport.cs               # TCP 传输
│   │   │   ├── RtuTransport.cs               # RTU 传输
│   │   │   └── AsciiTransport.cs             # ASCII 传输
│   │   └── Mapping/                          # 数据映射
│   │       ├── ModbusDataMapper.cs           # 数据映射器
│   │       └── ModbusRegisterMap.cs          # 寄存器映射
│   │
│   ├── OpenLink.Data/                        # 数据访问层
│   │   ├── DbContext.cs                      # SqlSugar DbContext
│   │   ├── Entities/                         # 数据库实体
│   │   │   ├── DeviceEntity.cs
│   │   │   ├── DataPointEntity.cs
│   │   │   ├── ConnectionEntity.cs
│   │   │   └── AlarmRecordEntity.cs
│   │   ├── Repositories/                     # 仓储层
│   │   │   ├── DeviceRepository.cs
│   │   │   └── DataPointRepository.cs
│   │   └── Migrations/                       # 数据库迁移
│   │
│   ├── OpenLink.Mqtt/                        # MQTT 服务
│   │   ├── MqttServer.cs                     # MQTT 服务端
│   │   ├── MqttClient.cs                     # MQTT 客户端
│   │   └── MqttTopicMapper.cs                # 主题映射
│   │
│   └── OpenLink.Api/                         # Web API 服务
│       ├── Program.cs                        # 入口点
│       ├── Controllers/
│       │   ├── DevicesController.cs          # 设备管理 API
│       │   ├── DataController.cs             # 数据查询 API
│       │   ├── ConnectionsController.cs      # 连接管理 API
│       │   └── AlarmController.cs            # 告警管理 API
│       ├── Hubs/
│       │   └── DataHub.cs                    # WebSocket Hub
│       ├── Middleware/
│       │   ├── ExceptionMiddleware.cs
│       │   └── LoggingMiddleware.cs
│       └── appsettings.json
│
├── examples/
│   ├── OpenLink.Examples/                    # 示例项目
│   │   ├── ModbusTcpExample.cs               # Modbus TCP 示例
│   │   ├── MqttExample.cs                    # MQTT 示例
│   │   ├── NCalcExample.cs                   # NCalc 表达式示例
│   │   └── Program.cs
│   └── docker-compose.yml                    # Docker 部署示例
│
├── tests/
│   ├── OpenLink.Core.Tests/
│   ├── OpenLink.Modbus.Tests/
│   └── OpenLink.Data.Tests/
│
├── docs/
│   ├── ARCHITECTURE.md                       # 本文档
│   ├── API.md                                # API 文档
│   ├── PROTOCOLS.md                          # 协议支持说明
│   └── NCALC.md                              # NCalc 表达式指南
│
├── .github/
│   └── workflows/                            # CI/CD 配置
│
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 🔌 核心接口设计

### 1. 协议适配器接口 (IProtocolAdapter)

```csharp
namespace OpenLink.Core.Abstractions;

/// <summary>
/// 协议适配器抽象接口
/// 所有工业协议实现必须实现此接口
/// </summary>
public interface IProtocolAdapter : IAsyncDisposable
{
    /// <summary>
    /// 协议类型标识
    /// </summary>
    ProtocolType ProtocolType { get; }

    /// <summary>
    /// 连接状态
    /// </summary>
    ConnectionState State { get; }

    /// <summary>
    /// 建立连接
    /// </summary>
    Task ConnectAsync(ConnectionConfig config, CancellationToken ct = default);

    /// <summary>
    /// 断开连接
    /// </summary>
    Task DisconnectAsync(CancellationToken ct = default);

    /// <summary>
    /// 读取数据
    /// </summary>
    Task<DataReadResult> ReadAsync(DataReadRequest request, CancellationToken ct = default);

    /// <summary>
    /// 写入数据
    /// </summary>
    Task<DataWriteResult> WriteAsync(DataWriteRequest request, CancellationToken ct = default);

    /// <summary>
    /// 批量读取
    /// </summary>
    Task<IEnumerable<DataReadResult>> BatchReadAsync(
        IEnumerable<DataReadRequest> requests, 
        CancellationToken ct = default);

    /// <summary>
    /// 连接状态变化事件
    /// </summary>
    event EventHandler<ConnectionStateChangedEventArgs> ConnectionStateChanged;

    /// <summary>
    /// 数据接收事件（订阅模式）
    /// </summary>
    event EventHandler<DataReceivedEventArgs> DataReceived;
}
```

### 2. 连接管理器接口 (IConnectionManager)

```csharp
namespace OpenLink.Core.Abstractions;

/// <summary>
/// 连接管理器 - 管理所有协议连接的生命周期
/// </summary>
public interface IConnectionManager
{
    /// <summary>
    /// 创建连接
    /// </summary>
    Task<ConnectionHandle> CreateConnectionAsync(
        ConnectionConfig config, 
        CancellationToken ct = default);

    /// <summary>
    /// 获取连接
    /// </summary>
    Task<IProtocolAdapter?> GetConnectionAsync(
        string connectionId, 
        CancellationToken ct = default);

    /// <summary>
    /// 关闭连接
    /// </summary>
    Task CloseConnectionAsync(
        string connectionId, 
        CancellationToken ct = default);

    /// <summary>
    /// 获取所有活跃连接
    /// </summary>
    IEnumerable<ConnectionInfo> GetActiveConnections();

    /// <summary>
    /// 连接健康检查
    /// </summary>
    Task<HealthCheckResult> CheckHealthAsync(CancellationToken ct = default);
}
```

### 3. 数据模型

```csharp
namespace OpenLink.Core.Models;

/// <summary>
/// 协议类型枚举
/// </summary>
public enum ProtocolType
{
    ModbusTcp = 1,
    ModbusRtu = 2,
    ModbusAscii = 3,
    OpcUa = 10,
    SiemensS7 = 20,
    MitsubishiMc = 30,
    Mqtt = 40,
    EtherNetIp = 50
}

/// <summary>
/// 连接配置
/// </summary>
public record ConnectionConfig
{
    public required string ConnectionId { get; init; }
    public required ProtocolType Protocol { get; init; }
    public required string Host { get; init; }
    public int Port { get; init; }
    public TimeSpan Timeout { get; init; } = TimeSpan.FromSeconds(30);
    public int RetryCount { get; init; } = 3;
    public TimeSpan RetryInterval { get; init; } = TimeSpan.FromSeconds(5);
    public Dictionary<string, string> Properties { get; init; } = [];
}

/// <summary>
/// 数据读取请求
/// </summary>
public record DataReadRequest
{
    public required string DeviceId { get; init; }
    public required string Address { get; init; }
    public required DataType DataType { get; init; }
    public int Length { get; init; } = 1;
    public int SlaveId { get; init; } = 1;
}

/// <summary>
/// 数据读取结果
/// </summary>
public record DataReadResult
{
    public required string DeviceId { get; init; }
    public required string Address { get; init; }
    public object? Value { get; init; }
    public QualityCode Quality { get; init; }
    public DateTime Timestamp { get; init; } = DateTime.UtcNow;
}

/// <summary>
/// 数据类型
/// </summary>
public enum DataType
{
    Bool,
    Int16,
    UInt16,
    Int32,
    UInt32,
    Float32,
    Float64,
    String
}

/// <summary>
/// 质量码
/// </summary>
public enum QualityCode
{
    Good = 0,
    Uncertain = 64,
    Bad = 192
}
```

### 4. SqlSugar DbContext 配置

```csharp
using SqlSugar;

namespace OpenLink.Data;

/// <summary>
/// SqlSugar 数据库上下文
/// </summary>
public class OpenLinkDbContext
{
    private readonly ISqlSugarClient _db;

    public OpenLinkDbContext(ISqlSugarClient db)
    {
        _db = db;
    }

    /// <summary>
    /// 初始化数据库
    /// </summary>
    public async Task InitializeAsync()
    {
        // 自动创建表
        _db.CodeFirst.InitTables(
            typeof(DeviceEntity),
            typeof(DataPointEntity),
            typeof(ConnectionEntity),
            typeof(AlarmRecordEntity)
        );
    }

    /// <summary>
    /// 设备表
    /// </summary>
    public ISugarQueryable<DeviceEntity> Devices => _db.Queryable<DeviceEntity>();

    /// <summary>
    /// 数据点表
    /// </summary>
    public ISugarQueryable<DataPointEntity> DataPoints => _db.Queryable<DataPointEntity>();

    /// <summary>
    /// 连接配置表
    /// </summary>
    public ISugarQueryable<ConnectionEntity> Connections => _db.Queryable<ConnectionEntity>();

    /// <summary>
    /// 告警记录表
    /// </summary>
    public ISugarQueryable<AlarmRecordEntity> Alarms => _db.Queryable<AlarmRecordEntity>();
}

/// <summary>
/// 设备实体
/// </summary>
[SugarTable("devices")]
public class DeviceEntity
{
    [SugarColumn(IsPrimaryKey = true, IsIdentity = true)]
    public long Id { get; set; }

    [SugarColumn(Length = 50)]
    public required string DeviceCode { get; set; }

    [SugarColumn(Length = 100)]
    public required string DeviceName { get; set; }

    [SugarColumn(Length = 50)]
    public required string ProtocolType { get; set; }

    [SugarColumn(Length = 200)]
    public string? Description { get; set; }

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
}

/// <summary>
/// 数据点实体
/// </summary>
[SugarTable("data_points")]
public class DataPointEntity
{
    [SugarColumn(IsPrimaryKey = true, IsIdentity = true)]
    public long Id { get; set; }

    public long DeviceId { get; set; }

    [SugarColumn(Length = 50)]
    public required string Address { get; set; }

    [SugarColumn(Length = 50)]
    public required string DataType { get; set; }

    [SugarColumn(Length = 100)]
    public string? Name { get; set; }

    [SugarColumn(Length = 500)]
    public string? Expression { get; set; }  // NCalc 表达式

    [SugarColumn(Length = 50)]
    public string? Unit { get; set; }

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
```

### 5. NCalc 表达式引擎

```csharp
using NCalc;

namespace OpenLink.Core.Services;

/// <summary>
/// NCalc 表达式引擎 - 用于数据转换和计算
/// </summary>
public class NCalcEngine
{
    /// <summary>
    /// 计算表达式
    /// </summary>
    /// <param name="expression">表达式字符串</param>
    /// <param name="parameters">参数字典</param>
    /// <returns>计算结果</returns>
    public object? Evaluate(string expression, Dictionary<string, object?> parameters)
    {
        var expr = new Expression(expression);

        // 注册参数
        foreach (var param in parameters)
        {
            expr.Parameters[param.Key] = param.Value;
        }

        // 注册自定义函数
        expr.EvaluateFunction += EvaluateFunction;

        return expr.Evaluate();
    }

    /// <summary>
    /// 计算表达式并转换为指定类型
    /// </summary>
    public T? Evaluate<T>(string expression, Dictionary<string, object?> parameters)
    {
        var result = Evaluate(expression, parameters);
        if (result is T typedResult)
            return typedResult;
        return default;
    }

    /// <summary>
    /// 验证表达式语法
    /// </summary>
    public bool Validate(string expression, out string? error)
    {
        try
        {
            var expr = new Expression(expression);
            expr.Validate();
            error = null;
            return true;
        }
        catch (Exception ex)
        {
            error = ex.Message;
            return false;
        }
    }

    private void EvaluateFunction(string name, FunctionArgs args)
    {
        switch (name.ToLower())
        {
            case "scale":
                // 缩放函数: Scale(value, min, max, newMin, newMax)
                if (args.Parameters.Length == 5)
                {
                    var value = Convert.ToDouble(args.Parameters[0].Evaluate());
                    var min = Convert.ToDouble(args.Parameters[1].Evaluate());
                    var max = Convert.ToDouble(args.Parameters[2].Evaluate());
                    var newMin = Convert.ToDouble(args.Parameters[3].Evaluate());
                    var newMax = Convert.ToDouble(args.Parameters[4].Evaluate());
                    args.Result = newMin + (value - min) * (newMax - newMin) / (max - min);
                }
                break;

            case "clamp":
                // 限幅函数: Clamp(value, min, max)
                if (args.Parameters.Length == 3)
                {
                    var value = Convert.ToDouble(args.Parameters[0].Evaluate());
                    var min = Convert.ToDouble(args.Parameters[1].Evaluate());
                    var max = Convert.ToDouble(args.Parameters[2].Evaluate());
                    args.Result = Math.Clamp(value, min, max);
                }
                break;

            case "abs":
                // 绝对值函数
                if (args.Parameters.Length == 1)
                {
                    var value = Convert.ToDouble(args.Parameters[0].Evaluate());
                    args.Result = Math.Abs(value);
                }
                break;

            case "round":
                // 四舍五入函数
                if (args.Parameters.Length >= 1)
                {
                    var value = Convert.ToDouble(args.Parameters[0].Evaluate());
                    var decimals = args.Parameters.Length > 1 
                        ? Convert.ToInt32(args.Parameters[1].Evaluate()) 
                        : 0;
                    args.Result = Math.Round(value, decimals);
                }
                break;
        }
    }
}
```

---

## 🔄 数据流设计

### 实时数据采集流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   PLC/DCS   │────▶│   Modbus    │────▶│    Data     │────▶│   NCalc     │
│   Device    │     │   Adapter   │     │  Processor  │     │   Engine    │
└─────────────┘     └─────────────┘     └─────────────┘     └──────┬──────┘
                                                                   │
                    ┌──────────────────────────────────────────────┤
                    │                                              │
                    ▼                                              ▼
             ┌─────────────┐                              ┌─────────────┐
             │ PostgreSQL  │                              │  WebSocket  │
             │  (存储)      │                              │  / MQTT     │
             └─────────────┘                              └─────────────┘
```

### 命令下发流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    User     │────▶│  HTTP API   │────▶│  Command    │────▶│   Modbus    │
│   Request   │     │   Server    │     │  Validator  │     │   Adapter   │
└─────────────┘     └─────────────┘     └─────────────┘     └──────┬──────┘
                                                                   │
                                                                   ▼
                                                            ┌─────────────┐
                                                            │   PLC/DCS   │
                                                            │   Device    │
                                                            └─────────────┘
```

### NCalc 数据处理流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Raw Data  │────▶│   NCalc     │────▶│   Result    │────▶│   Store /   │
│   (Modbus)  │     │  Expression │     │   Value     │     │   Publish   │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘

示例表达式:
- 温度: (raw - 1000) / 10.0
- 压力: Scale(raw, 0, 65535, 0, 100)
- 状态: If(value > 100, 'High', 'Normal')
```

---

## 🚀 部署架构

### 单机部署

```
┌─────────────────────────────────────────┐
│              Docker Compose             │
│  ┌─────────┐ ┌─────────────┐ ┌───────┐│
│  │ OpenLink │ │ PostgreSQL  │ │ Redis ││
│  │   API   │ │             │ │       ││
│  └─────────┘ └─────────────┘ └───────┘│
│  ┌─────────┐                           │
│  │ Grafana │                           │
│  │         │                           │
│  └─────────┘                           │
└─────────────────────────────────────────┘
```

### 集群部署 (Kubernetes)

```
┌─────────────────────────────────────────────────────────────────┐
│                        Kubernetes Cluster                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    OpenLink Namespace                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │   │
│  │  │   OpenLink   │  │   OpenLink   │  │   OpenLink   │    │   │
│  │  │   Pod 1     │  │   Pod 2     │  │   Pod 3     │    │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘    │   │
│  │           │               │               │             │   │
│  │           └───────────────┼───────────────┘             │   │
│  │                           ▼                             │   │
│  │                    ┌─────────────┐                      │   │
│  │                    │   Redis     │                      │   │
│  │                    │  Cluster    │                      │   │
│  │                    └─────────────┘                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐│
│  │   PostgreSQL    │  │    Grafana      │  │    Prometheus   ││
│  │   (StatefulSet) │  │                 │  │                 ││
│  └─────────────────┘  └─────────────────┘  └─────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 性能指标

### 目标性能

| 指标 | 目标值 | 说明 |
|------|--------|------|
| **并发连接数** | 10,000+ | 同时管理的设备连接 |
| **数据采集延迟** | < 100ms | 从设备读取到数据可用 |
| **吞吐量** | 100,000 points/s | 每秒处理的数据点数 |
| **API 响应时间** | < 50ms (P95) | HTTP REST API 响应时间 |
| **可用性** | 99.9% | 服务可用性 |

### 优化策略

1. **连接池化**：复用 TCP 连接，减少连接开销
2. **批量操作**：支持批量读写，减少网络往返
3. **异步 I/O**：全异步设计，提高并发能力
4. **内存池**：使用 ArrayPool 减少 GC 压力
5. **零拷贝**：使用 Memory/Span 优化数据处理
6. **SqlSugar 性能**：利用 SqlSugar 的批量操作和缓存机制

---

## 🔒 安全设计

### 认证与授权

- JWT Token 认证
- OAuth 2.0 支持
- API Key 认证
- RBAC 权限控制

### 通信安全

- TLS 1.3 加密传输
- 证书双向认证
- 数据签名验证

### 设备安全

- 设备白名单
- 访问控制列表 (ACL)
- 操作审计日志

---

## 📅 开发路线图

### Phase 1 - 核心框架 (v0.1.0)

- [x] 项目基础结构
- [x] 架构设计文档
- [ ] 核心接口定义
- [ ] SqlSugar 数据访问层
- [ ] Modbus TCP 自研实现
- [ ] HTTP REST API
- [ ] NCalc 表达式引擎
- [ ] 单元测试框架

### Phase 2 - 协议扩展 (v0.2.0)

- [ ] Modbus RTU 自研实现
- [ ] Modbus ASCII 自研实现
- [ ] MQTT 服务集成
- [ ] WebSocket 实时推送
- [ ] 数据持久化优化

### Phase 3 - 高级功能 (v0.3.0)

- [ ] 告警服务
- [ ] 历史数据查询
- [ ] 设备影子
- [ ] 规则引擎
- [ ] Dashboard UI

### Phase 4 - 生产就绪 (v1.0.0)

- [ ] 性能优化
- [ ] 监控集成
- [ ] Docker 部署
- [ ] Kubernetes 支持
- [ ] 完整文档
- [ ] 社区建设

---

## 🤝 贡献指南

欢迎社区贡献！请参阅 [CONTRIBUTING.md](../CONTRIBUTING.md) 了解详情。

### 开发环境

- Visual Studio 2022 / Rider
- .NET 10.0 SDK
- Docker Desktop
- PostgreSQL 16+
- Redis 7.x

### 代码规范

- 遵循 C# 编码规范
- 使用 EditorConfig 统一代码风格
- 所有公共 API 必须有 XML 文档注释
- 单元测试覆盖率 > 80%

---

## 📄 许可证

本项目采用 [MIT 许可证](../LICENSE) 开源。
