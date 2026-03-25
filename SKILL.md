---
name: "fotile-kitchendev-operate-skill"
description: "管理方太厨电设备的操作，包括设备列表查询、设备状态查询和设备控制。支持油烟机、灶蒸烤箱、洗碗机、冰箱、灶具、净热一体机、消毒柜、热水器、净食机等品类。"
---

# 方太厨电设备操作 SKILL

## 概述

本SKILL用于对用户的方太厨电设备进行操作管理，包括设备列表查询、设备状态查询和设备控制。

## 支持的设备品类

方太厨电设备支持按设备品类加载对应的品类物模型，用于设备状态查询后设备状态解析和控制发送前的指令组合：

1. **[油烟机](references/range-hood.md)** [(Range Hood)](references/range-hood.md)
2. **[灶蒸烤箱](references/stove-steamer-oven.md)** [(Stove Steamer Oven)](references/stove-steamer-oven.md)
3. **[洗碗机](references/dishwasher.md)** [(Dishwasher)](references/dishwasher.md)
4. **[冰箱](references/refrigerator.md)** [(Refrigerator)](references/refrigerator.md)
5. **[灶具](references/stove.md)** [(Stove)](references/stove.md)
6. **[净热一体机](references/water-purifier-heater.md)** [(Water Purifier & Heater)](references/water-purifier-heater.md)
7. **[消毒柜](references/sterilizer.md)** [(Sterilizer)](references/sterilizer.md)
8. **[热水器](references/water-heater.md)** [(Water Heater)](references/water-heater.md)
9. **[净食机](references/food-purifier.md)** [(Food Purifier)](references/food-purifier.md)

## 可用工具

### 1. 获取方太用户绑定的厨电设备列表

获取当前用户绑定的所有方太厨电设备列表。

**使用场景：**

- 当用户想查看自己绑定了哪些方太设备时
- 需要先获取设备ID（deviceId）和产品ID（prodId）才能进行后续操作时

**调用方式：** 使用MCP工具 `get_device_list`

**示例调用：**

```
请帮我获取我绑定的方太厨电设备列表
```

***

### 2. 查询指定设备的运行状态

查询指定设备的当前运行状态。

**调用方式：** 使用MCP工具 `get_device_status`

**参数：**

- `device_id_list`: 设备ID的集合，支持单个或多个设备ID

**使用场景：**

- 查看设备当前工作模式
- 检查设备温度、档位等状态信息
- 确认设备是否在线

**示例调用：**

```
请帮我查询设备ID为1145153645的状态
```

***

### 3. 控制方太厨电设备（开关、档位调节）

向指定设备发送控制指令。

**调用方式：** 使用MCP工具 `control_device`

**参数：**

- `prodId`: 产品ID
- `device_id`: 设备ID
- `sid`: 控制指令ID（可控制功能标识符）
- `command`: 控制指令（JSON格式对象，不是json字符串）

**使用场景：**

- 开启/关闭设备
- 调节设备档位、温度等
- 切换设备工作模式

***

## 通用控制说明

### 控制指令格式

所有控制指令采用统一的JSON格式：

```json
{"sid":"<可控制功能标识符>","command":{"<param1>":<value1>,"<param2>":<value2>},"device_id":"<设备ID>","sid":"<>"}
```

\*\* 示例：\*\*

```json
{
  "command": {"FanLevel": 3}",
  "device_id": "1156622673",
  "prodId": "9d956a565f4727625e2f43ab6e0814b7",
  "sid": "FanLevel"
}
```

### 读写权限说明

- **R**: 只读，只能通过状态查询获取
- **W**: 只写，只能用于控制
- **RW**: 读写，既能查询也能控制

## 使用流程建议

1. **获取设备列表** - 首先获取用户绑定的所有设备
2. **查看设备信息** - 根据设备列表确定设备ID和产品ID
3. **查询设备状态** - 获取设备当前状态
4. **执行设备控制** - 根据需要发送控制指令

