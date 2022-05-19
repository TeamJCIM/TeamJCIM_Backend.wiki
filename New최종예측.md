
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | predict/predictNextMonth_tmp/:IotNum| 30일치와 총합 예측값 출력   |

### 요청 헤더

```json
Content-Type: application/json
```

### 응답 바디


```json
{
    "status": 200,
    "success": true,
    "message": [
        "30일 예측 데이터, 달의 합 예측 데이터",
        [
            {
                "PredictData": 21.535
            },
            {
                "PredictData": 22.555
            },
            {
                "PredictData": 23.273
            },
            {
                "PredictData": 24.24
            },
            {
                "PredictData": 26.165
            },
            {
                "PredictData": 21.52
            },
            {
                "PredictData": 17.139
            },
            {
                "PredictData": 18.075
            },
            {
                "PredictData": 22.703
            },
            {
                "PredictData": 20.665
            },
            {
                "PredictData": 23.227
            },
            {
                "PredictData": 22.593
            },
            {
                "PredictData": 20.604
            },
            {
                "PredictData": 17.093
            },
            {
                "PredictData": 19.518
            },
            {
                "PredictData": 20.793
            },
            {
                "PredictData": 21.187
            },
            {
                "PredictData": 20.199
            },
            {
                "PredictData": 19.24
            },
            {
                "PredictData": 17.021
            },
            {
                "PredictData": 14.264
            },
            {
                "PredictData": 22.718
            },
            {
                "PredictData": 23.708
            },
            {
                "PredictData": 22.204
            },
            {
                "PredictData": 22.622
            },
            {
                "PredictData": 21.863
            },
            {
                "PredictData": 19.492
            },
            {
                "PredictData": 17.782
            },
            {
                "PredictData": 18.552
            },
            {
                "PredictData": 19.318
            },
            {
                "PredictData": 18.941
            }
        ],
        [
            {
                "PredictData": 640.809
            }
        ]
    ]
}
```
