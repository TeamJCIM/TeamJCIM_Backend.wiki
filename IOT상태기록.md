
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | scheduler/IotDangerStatus/:IotNum| Iot Status 제공    |

### 요청 헤더

```json
Content-Type: application/json
```

### 특이사항

Date 값이 7시간 뺀 값으로 나옵니다. +7시간해서 처리부탁합니다.

### 응답 바디


#### 안전일 때

```json
{
    "status": 200,
    "success": true,
    "message": "해당하는 IoTNum의 Status는 안전합니다."
}
```

#### 주의일 때

```json
{
    "status": 200,
    "success": true,
    "message": "해당하는 IoTNum의 Status는 주의입니다.",
    "data": [
        {
            "DataId": 131,
            "IotNum": 17171717,
            "Date": "2021-09-04T15:00:00.000Z",
            "AlarmVoltage": 1,
            "AlarmElectric": 0,
            "AlarmLeakage": 0,
            "AlarmArc": 0,
            "AlarmTemperature": 0
        }
    ]
}
```
### 위험일 때
```json
{
    "status": 200,
    "success": true,
    "message": "해당하는 IoTNum의 Status는 위험입니다.",
    "data": [
        {
            "DataId": 52,
            "IotNum": 12345678,
            "Date": "2021-09-04T15:15:00.000Z",
            "AlarmVoltage": 1,
            "AlarmElectric": 0,
            "AlarmLeakage": 0,
            "AlarmArc": 0,
            "AlarmTemperature": 0
        },
    ]
}
```