
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET    | /overview/:IotNum/:Date | 전력조회, 전력예측, 안전지수, 하루 사용량    |

#### 임시경로 /overview/1227564000/2021-09-06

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
                "IotData": 1800
            }
        ],
        2000,
        {
            "AlarmVoltage": 0,
            "AlarmElectric": 0,
            "AlarmLeakage": 0,
            "AlarmArc": 0,
            "AlarmTemperature": 0
        },
        [
            {
                "Date": "2021-09-06T00:05:00.000Z",
                "VoltageAvg": 224.3
            },
            {
                "Date": "2021-09-06T00:20:00.000Z",
                "VoltageAvg": 223.9
            },
            {
                "Date": "2021-09-06T00:35:00.000Z",
                "VoltageAvg": 222.8
            },
            {
                "Date": "2021-09-06T00:50:00.000Z",
                "VoltageAvg": 221.9
            },
            {
                "Date": "2021-09-06T01:05:00.000Z",
                "VoltageAvg": 223.8
            },
            {
                "Date": "2021-09-06T01:20:00.000Z",
                "VoltageAvg": 224.4
            },
            {
                "Date": "2021-09-06T07:36:00.000Z",
                "VoltageAvg": 220.8
            },
            {
                "Date": "2021-09-06T07:52:00.000Z",
                "VoltageAvg": 224
            },
            {
                "Date": "2021-09-06T08:07:00.000Z",
                "VoltageAvg": 222.2
            },
            {
                "Date": "2021-09-06T08:22:00.000Z",
                "VoltageAvg": 223.7
            },
            {
                "Date": "2021-09-06T08:37:00.000Z",
                "VoltageAvg": 222.1
            },
            {
                "Date": "2021-09-06T08:52:00.000Z",
                "VoltageAvg": 219.9
            },
            {
                "Date": "2021-09-06T09:07:00.000Z",
                "VoltageAvg": 224.2
            },
            {
                "Date": "2021-09-06T09:22:00.000Z",
                "VoltageAvg": 221.7
            },
            {
                "Date": "2021-09-06T09:37:00.000Z",
                "VoltageAvg": 223.8
            },
            {
                "Date": "2021-09-06T09:52:00.000Z",
                "VoltageAvg": 223.1
            },
            {
                "Date": "2021-09-06T10:07:00.000Z",
                "VoltageAvg": 220
            },
            {
                "Date": "2021-09-06T10:22:00.000Z",
                "VoltageAvg": 218.7
            },
            {
                "Date": "2021-09-06T10:37:00.000Z",
                "VoltageAvg": 221
            },
            {
                "Date": "2021-09-06T10:52:00.000Z",
                "VoltageAvg": 221.5
            },
            {
                "Date": "2021-09-06T11:07:00.000Z",
                "VoltageAvg": 220.6
            },
            {
                "Date": "2021-09-06T11:22:00.000Z",
                "VoltageAvg": 220.7
            },
            {
                "Date": "2021-09-06T11:37:00.000Z",
                "VoltageAvg": 224
            },
            {
                "Date": "2021-09-06T11:52:00.000Z",
                "VoltageAvg": 219.4
            },
            {
                "Date": "2021-09-06T12:07:00.000Z",
                "VoltageAvg": 225.2
            },
            {
                "Date": "2021-09-06T12:22:00.000Z",
                "VoltageAvg": 224.4
            },
            {
                "Date": "2021-09-06T12:37:00.000Z",
                "VoltageAvg": 221.9
            },
            {
                "Date": "2021-09-06T12:52:00.000Z",
                "VoltageAvg": 222.4
            },
            {
                "Date": "2021-09-06T13:08:00.000Z",
                "VoltageAvg": 224.7
            },
            {
                "Date": "2021-09-06T13:23:00.000Z",
                "VoltageAvg": 221.8
            },
            {
                "Date": "2021-09-06T13:38:00.000Z",
                "VoltageAvg": 215.4
            },
            {
                "Date": "2021-09-06T13:53:00.000Z",
                "VoltageAvg": 216.5
            },
            {
                "Date": "2021-09-06T14:08:00.000Z",
                "VoltageAvg": 219
            },
            {
                "Date": "2021-09-06T14:23:00.000Z",
                "VoltageAvg": 219.6
            },
            {
                "Date": "2021-09-06T14:38:00.000Z",
                "VoltageAvg": 219.9
            },
            {
                "Date": "2021-09-06T14:53:00.000Z",
                "VoltageAvg": 222.4
            },
            {
                "Date": "2021-09-06T15:08:00.000Z",
                "VoltageAvg": 221.8
            },
            {
                "Date": "2021-09-06T15:23:00.000Z",
                "VoltageAvg": 223
            },
            {
                "Date": "2021-09-06T15:38:00.000Z",
                "VoltageAvg": 222.9
            },
            {
                "Date": "2021-09-06T15:53:00.000Z",
                "VoltageAvg": 220.9
            },
            {
                "Date": "2021-09-06T16:08:00.000Z",
                "VoltageAvg": 218
            },
            {
                "Date": "2021-09-06T16:23:00.000Z",
                "VoltageAvg": 219.4
            },
            {
                "Date": "2021-09-06T16:38:00.000Z",
                "VoltageAvg": 223.9
            },
            {
                "Date": "2021-09-06T16:53:00.000Z",
                "VoltageAvg": 221.4
            },
            {
                "Date": "2021-09-06T17:08:00.000Z",
                "VoltageAvg": 221.1
            },
            {
                "Date": "2021-09-06T17:23:00.000Z",
                "VoltageAvg": 223.5
            },
            {
                "Date": "2021-09-06T17:38:00.000Z",
                "VoltageAvg": 226.2
            },
            {
                "Date": "2021-09-06T17:53:00.000Z",
                "VoltageAvg": 223.9
            },
            {
                "Date": "2021-09-06T18:08:00.000Z",
                "VoltageAvg": 225.6
            },
            {
                "Date": "2021-09-06T18:23:00.000Z",
                "VoltageAvg": 223.8
            },
            {
                "Date": "2021-09-06T18:39:00.000Z",
                "VoltageAvg": 223.4
            },
            {
                "Date": "2021-09-06T18:54:00.000Z",
                "VoltageAvg": 223.4
            },
            {
                "Date": "2021-09-06T19:09:00.000Z",
                "VoltageAvg": 226
            },
            {
                "Date": "2021-09-06T19:24:00.000Z",
                "VoltageAvg": 224
            },
            {
                "Date": "2021-09-06T19:39:00.000Z",
                "VoltageAvg": 223.7
            },
            {
                "Date": "2021-09-06T19:54:00.000Z",
                "VoltageAvg": 225.5
            },
            {
                "Date": "2021-09-06T20:09:00.000Z",
                "VoltageAvg": 223.9
            },
            {
                "Date": "2021-09-06T20:24:00.000Z",
                "VoltageAvg": 224.7
            },
            {
                "Date": "2021-09-06T20:39:00.000Z",
                "VoltageAvg": 226.2
            },
            {
                "Date": "2021-09-06T20:54:00.000Z",
                "VoltageAvg": 225.4
            },
            {
                "Date": "2021-09-06T21:09:00.000Z",
                "VoltageAvg": 225.9
            },
            {
                "Date": "2021-09-06T21:24:00.000Z",
                "VoltageAvg": 226.9
            },
            {
                "Date": "2021-09-06T21:39:00.000Z",
                "VoltageAvg": 225
            },
            {
                "Date": "2021-09-06T21:54:00.000Z",
                "VoltageAvg": 226.6
            },
            {
                "Date": "2021-09-06T22:09:00.000Z",
                "VoltageAvg": 227.3
            },
            {
                "Date": "2021-09-06T22:24:00.000Z",
                "VoltageAvg": 222.7
            },
            {
                "Date": "2021-09-06T22:39:00.000Z",
                "VoltageAvg": 225.7
            },
            {
                "Date": "2021-09-06T22:54:00.000Z",
                "VoltageAvg": 224.4
            },
            {
                "Date": "2021-09-06T23:10:00.000Z",
                "VoltageAvg": 223.2
            },
            {
                "Date": "2021-09-06T23:25:00.000Z",
                "VoltageAvg": 223.7
            },
            {
                "Date": "2021-09-06T23:40:00.000Z",
                "VoltageAvg": 223.5
            },
            {
                "Date": "2021-09-06T23:55:00.000Z",
                "VoltageAvg": 224
            }
        ]
    ]
}
```
