# 冰箱 (Refrigerator) 物模型参考

## 主要物模型字段

| 标识符 | 物模型字段 | 定义 | 读写权限 |
|--------|-----------|------|---------|
| `RefrigerationTemp` | 设置冷藏室温度 | 2~8摄氏度 | RW |

## 控制示例

### 设置冷藏室温度
```json
{"sid":"RefrigerationTemp","data":{"RefrigerationTemp":5}}
```
