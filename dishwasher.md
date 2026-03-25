# 洗碗机 (Dishwasher) 物模型参考

## 主要物模型字段

| 标识符 | 物模型字段 | 定义 | 读写权限 |
|--------|-----------|------|---------|
| `PowerSwitch` | 开关机 | 0/1 | RW |
| `WorkState` | 工作状态 | 0-关机, 1-待机, 2-清洗中, 3-暂停中, 4-烘干中, 5-存储中, 6-预约中, 7-程序结束 | R |
| `OperateWork` | 程序控制 | 1-取消, 2-继续/立刻开始, 3-暂停 | W |
| `WorkMode` | 清洗模式 | 0-无, 1-日常洗, 2-速净洗, 3-超净洗, 4-晶亮洗, 5-自清洁, 6-节能洗, 7-智能洗, 8-母婴洗, 9-静音洗, 10-煲仔锅, 11-蒸汽消杀, 12-洗烘存, 13-暖碟 | RW |
| `LowerQuickWash` | 下层速洗 | 0/1（关闭/开启） | RW |
| `SteamSterilization` | 蒸汽除菌 | 0/1（关闭/开启） | RW |
| `StrengthenDrying` | 加强烘干 | 0/1（关闭/开启） | RW |
| `StrengthenRinsing` | 加强漂洗 | 0/1（关闭/开启） | RW |
| `CleaningStorage` | 保洁存储 | 0/1（关闭/开启） | RW |
| `StoreTotalTime` | 保洁存储时长 | 0-99天 | RW |
| `AppointmentHour` | 预约小时 | 0-47小时 | RW |
| `AppointmentMinute` | 预约分钟 | 0-59分钟 | RW |
| `CleanRemainTime` | 清洗剩余时间 | 0-600分钟 | R |
| `StoreRemainTime` | 保洁存储剩余时间 | 0-240小时 | R |
| `DetergentLevel` | 漂洗剂挡位 | 0-6，int，步长为1 | RW |
| `SoftensaltLevel` | 软化盐挡位 | 0-7，int，步长为1 | RW |
| `DoorLock` | 门锁状态 | 0/1（关闭/开启） | R |
| `Reminder` | 系统提示 | 0-无, 1-缺盐, 2-缺漂洗剂, 3-缺盐_缺漂洗剂, 4-缺洗碗液, 5-缺盐_缺洗碗液, 6-缺漂洗剂_缺洗碗液, 7-缺盐_缺漂洗剂_缺洗碗液 | R |
| `ErrorNum` | 故障代码 | 0-无故障, 224-电机通讯故障, 225-门锁故障, 226-水流量小, 227-排水不畅, 228-加热盘不工作, 229-温度传感器短路或开路, 230-门锁电机故障, 231-隔板电机故障, 232-干烧保护, 236-通信异常, 241-漏水报警, 243-溢水报警, 244-高温报警, 245-电机过压欠压, 246-电机缺相, 247-电机过流_电机堵转, 248-分水阀故障 | R |
| `PowKeyMode` | 电源键开机设置 | 0-长按开关机, 1-短按开关机 | - |

## 控制示例

### 开启日常洗（含下层速洗）
```json
{"sid":"StartWorkMode","data":{"WorkMode":1,"LowerQuickWash":1,"SteamSterilization":0,"StrengthenDrying":0,"StrengthenRinsing":0,"CleaningStorage":0,"StoreTotalTime":0}}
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

### 预约清洗模式
```json
{"sid":"AppointmentWorkMode","data":{"WorkMode":1,"LowerQuickWash":1,"AppointmentHour":20,"AppointmentMinute":30,"StrengthenDrying":0,"CleaningStorage":0,"StrengthenRinsing":0,"SteamSterilization":0,"StoreTotalTime":0}}
```

### 设置漂洗剂挡位
```json
{"sid":"SetDetergentLevel","data":{"DetergentLevel":3}}
```

### 设置软化盐挡位
```json
{"sid":"SetSoftensaltLevel","data":{"SoftensaltLevel":4}}
```
