
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | scheduler/IotDangerStatus/:IotNum| Iot Status 제공    |

### 요청 헤더

```json
Content-Type: application/json
```

### 특이사항

Date 값이 7시간 뺀 값으로 나옵니다. +7시간해서 처리부탁합니다. ^*^

### 응답 바디


#### 오늘날짜의 주의와 위험데이터를 보여줍니다 (예시는 위험데이터 없음)

```json
{
    "status": 200,
    "success": true,
    "message": "오늘 들어온 주의,위험데이터",
    "data": [
        [
            {
                "DataId": 1,
                "IotNum": 1232713263,
                "Date": "2022-05-19T17:27:01.000Z",
                "AlarmVoltage": 0,
                "AlarmElectric": 0,
                "AlarmLeakage": 1,
                "AlarmArc": 0,
                "AlarmTemperature": 0
            },
            {
                "DataId": 2,
                "IotNum": 1232713263,
                "Date": "2022-05-19T17:27:02.000Z",
                "AlarmVoltage": 0,
                "AlarmElectric": 0,
                "AlarmLeakage": 1,
                "AlarmArc": 0,
                "AlarmTemperature": 0
            },
            {
                "DataId": 3,
                "IotNum": 1232713263,
                "Date": "2022-05-19T17:27:03.000Z",
                "AlarmVoltage": 0,
                "AlarmElectric": 0,
                "AlarmLeakage": 1,
                "AlarmArc": 0,
                "AlarmTemperature": 0
            }
        ],
        []
    ]
}
```