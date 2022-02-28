
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | overview/IotStatus| Iot Status 제공    |

### 요청 헤더

```json
Content-Type: application/json
```

### 요청 바디

```json
{
    "IotNum": 1227564000
}
```

### 응답 바디


#### IotNum이 존재하지 않음

```json
{
    "status": 200,
    "success": false,
    "message": "해당하는 IoTNum의 안전 데이터가 존재하지 않습니다."
}
```

#### IotNum이 존재함. IoT Status 제공

```json
{
    "status": 200,
    "success": true,
    "message": "안전 데이터 존재",
    "data": {
        "AlarmVoltage": 0,
        "AlarmElectric": 0,
        "AlarmLeakage": 0,
        "AlarmArc": 0,
        "AlarmTemperature": 0
    }
}
```
