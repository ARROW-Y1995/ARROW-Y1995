# 灶蒸烤箱 (Stove Steamer Oven) 物模型参考

## 主要物模型字段

| 标识符 | 物模型字段 | 定义 | 读写权限 |
|--------|-----------|------|---------|
| `PowerSwitch` | 开关机 | 1/0 | RW |
| `WorkMode` | 工作模式 | 1000-4000 | RW |
| `Light` | 灯 | 1/0 | RW |
| `SetWorkTime` | 目标工作时间 | 1~599分钟 | RW |
| `RemainingTime` | 时间剩余 | 1~599分钟 | R |
| `SetWorkTemperature` | 目标温度 | 1~240℃ | RW |
| `CurrentTemperature` | 当前温度 | 1~240℃ | R |
| `SetWorkTemperature` | 上层温度 | 1~240℃ | RW |
| `SetDownTemperature` | 下层温度 | 1~240℃ | RW |
| `SetAppointmentTime` | 预约开始时间 | 30~3161148分钟 | RW |
| `Humidity` | 湿度 | 1~3档 | RW |
| `WorkState` | 工作状态 | 0-无, 1-暂停中, 2-预热中, 3-烹饪中, 4-烘烤中, 5-烹饪完成, 6-预约中, 7-保温中, 8-除垢中, 9-发酵中, 10-解冻中, 11-烘干中, 12-除味中, 13-清洁中, 14-排气中 | R |
| `QuickHeat` | 快速预热 | 1/0 | RW |
| `KitchenVentSteaming` | 增压排气 | 1/0 | RW |
| `FreshExhaust` | 清新换气 | 1/0 | RW |
| `LeftStoveState` | 左灶状态 | 1/0 | R |
| `RightStoveState` | 右灶状态 | 1/0 | R |
| `WaterShortage` | 缺水提示 | 0-不缺水, 1-缺水 | R |
| `DoorSwitch` | 门控状态 | 0-门关, 1-门开 | R |
| `TankPlace` | 水箱位置 | 0-水箱已推到位, 1-水箱未推到位 | R |
| `OperateWork` | 程序控制 | 1-取消工作, 2-继续/立刻开始, 3-暂停, 4-取消预约 | W |
| `ErrorNum` | 故障码 | 0-无异常, 1-蒸汽发器NTC短路_断路, 2-控制板与显示板通讯异常, 3-水泵短路_断路, 4-辅助蒸汽发生器NTC短路_断路, 5-腔体探头PT1000或NTC断路, 6-腔体探头PT1000或NTC短路 | R |

## 控制示例

### 开启烹饪模式
```json
{"sid":"StartWorkMode","data":{"WorkMode":1,"SetWorkTime":30,"SetWorkTemperature":150}}
```

### 暂停
```json
{"sid":"OperateWork","data":{"OperateWork":3}}
```

### 继续工作
```json
{"sid":"OperateWork","data":{"OperateWork":2}}
```

### 取消工作
```json
{"sid":"OperateWork","data":{"OperateWork":1}}
```

### 开关灯
```json
{"sid":"Light","data":{"Light":1}}
```

### 快速预热
```json
{"sid":"QuickHeat","data":{"QuickHeat":1}}
```
