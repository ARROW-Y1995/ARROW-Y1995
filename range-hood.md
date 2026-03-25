# 油烟机 (Range Hood) 物模型参考

## 主要物模型字段

| 标识符 | 物模型字段 | 定义 | 读写权限 |
|--------|-----------|------|---------|
| `PowerSwitch` | 开关机/总电源 | 1/0 | RW |
| `RangeHoodPower` | 烟机分电源 | 1/0 | RW |
| `FanLevel` | 烟机档位 | 0-停止, 1-弱, 2-自动, 3-强档, 4-智感净味 | RW |
| `StrongModeStatus` | 强吸模式 | 0-未启用, 1-左强吸, 2-右强吸 | RW |
| `Light` | 灯 | 1/0 | RW |
| `CoolingPower` | 制冷分电源 | 1/0 | RW |
| `CoolingMode` | 制冷模式 | 1-送风, 2-制冷, 3-除湿 | RW |
| `CoolingAirflow` | 制冷风速 | 1-低, 2-中, 3-高 | RW |
| `CoolingSwing` | 启用摆风 | 1/0 | RW |
| `CoolingTemperature` | 制冷温度 | 16-32 | RW |
| `LinkedCookingEnable` | 烹饪联动功能状态 | -1-未配置, 1-已启用, 0-已禁用 | RW |
| `LinkedCookingLightOn` | 烹饪联动-烟机灯 | 1/0 | RW |
| `LinkedCookingFanLevel` | 烹饪联动-烟机挡位 | 1-弱, 2-自动, 3-强档 | RW |
| `LinkedCoolingEnable` | 制冷联动功能状态 | -1-未配置, 1-已启用, 0-已禁用 | RW |
| `LinkedCoolingDelayMinutes` | 制冷联动-延迟关闭时间 | 分钟 | RW |
| `EnableClockDisplayDuringPowerOff` | 关机后显示时间 | - | RW |
| `TotalRunningTime` | 烟机运行总时长 | - | R |
| `IntelligentCruiseSwitch` | 智能巡航 | 1/0 | RW |
| `VentilationSwitch` | 每日换气 | 1/0 | RW |
| `AirQuality` | 空气质量 | 0-优秀, 1-良好, 2-较差, 3-很差, 99-检测中 | R |
| `EnableDelayPowerOff` | 是否启用延时关机 | 1/0 | RW |
| `Delay` | 延时关机(手动触发) | 0/1 | RW |
| `DelayTime` | 延时关机时间 | 0~99分钟 | RW |
| `DelayCountDown` | 延时关机倒计时 | 0~99分钟 | R |
| `GestureSwitch` | 手势感应 | 1/0 | RW |
| `LockScreen` | 锁屏 | 1/0 | RW |
| `WorkState` | 工作状态 | 0-无, 1-弱档, 2-自动档, 3-强档, 4-换气中, 5-延迟关机中 | R |
| `CtlUpDown` | 升降控制 | 1-上升, 2-下降, 3-暂停 | RW |
| `UpDownLock` | 升降锁定 | 1/0 | RW |
| `ErrorNum` | 故障码 | 0-无异常 | R |
| `UpDownPosition` | 升降位置 | 0~100 | R |

## 控制示例

### 开灯
```json
{"sid":"Light","data":{"Light":1}}
```

### 关灯
```json
{"sid":"Light","data":{"Light":0}}
```

### 调节档位
```json
{"sid":"FanLevel","data":{"FanLevel":2}}
```

### 开关机
```json
{"sid":"PowerSwitch","data":{"PowerSwitch":1}}
```

### 开启智能巡航
```json
{"sid":"IntelligentCruiseSwitch","data":{"IntelligentCruiseSwitch":1}}
```
