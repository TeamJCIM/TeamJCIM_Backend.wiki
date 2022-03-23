
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET    | /overview/:IotNum/:Date | 전력조회, 전력예측, 안전지수, 하루 사용량    |

#### 임시경로 /overview/1227564000/2021-03-09

### 요청 헤더

```json
Content-Type: application/json
```

### 응답 바디


#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "overview 데이터 조회 성공",
    "data": [
        [
            {
                "IotData": 4000
            }
        ],
        [
            {
                "Date": "2022-03-01T15:00:00.000Z",
                "IoTData": 1500
            },
            {
                "Date": "2022-03-08T15:00:00.000Z",
                "IoTData": 4000
            },
            {
                "Date": "2022-02-28T15:00:00.000Z",
                "IoTData": 2000
            },
            {
                "Date": "2022-03-03T15:00:00.000Z",
                "IoTData": 3000
            },
            {
                "Date": "2022-03-04T15:00:00.000Z",
                "IoTData": 50
            },
            {
                "Date": "2022-03-05T15:00:00.000Z",
                "IoTData": 6000
            },
            {
                "Date": "2022-03-06T15:00:00.000Z",
                "IoTData": 2000
            },
            {
                "Date": "2022-03-07T15:00:00.000Z",
                "IoTData": 3000
            },
            {
                "Date": "2022-03-02T15:00:00.000Z",
                "IoTData": 6000
            }
        ],
        {
            "AlarmVoltage": 0,
            "AlarmElectric": 0,
            "AlarmLeakage": 0,
            "AlarmArc": 0,
            "AlarmTemperature": 0
        },
        []
    ]
}
```
