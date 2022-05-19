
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
            },
            {
                "PredictData": 19.227
            },
            {
                "PredictData": 12.859
            },
            {
                "PredictData": 25.636
            },
            {
                "PredictData": 20.393
            },
            {
                "PredictData": 19.691
            },
            {
                "PredictData": 12.534
            },
            {
                "PredictData": 15.251
            },
            {
                "PredictData": 22.457
            },
            {
                "PredictData": 16.469
            },
            {
                "PredictData": 18.009
            },
            {
                "PredictData": 24.101
            },
            {
                "PredictData": 20.744
            },
            {
                "PredictData": 16.24
            },
            {
                "PredictData": 15.587
            },
            {
                "PredictData": 22.569
            },
            {
                "PredictData": 21.233
            },
            {
                "PredictData": 22.602
            },
            {
                "PredictData": 20.881
            },
            {
                "PredictData": 19.33
            },
            {
                "PredictData": 12.066
            },
            {
                "PredictData": 17.689
            },
            {
                "PredictData": 22.887
            },
            {
                "PredictData": 18.187
            },
            {
                "PredictData": 20.934
            },
            {
                "PredictData": 21.308
            },
            {
                "PredictData": 21.95
            },
            {
                "PredictData": 15.304
            },
            {
                "PredictData": 19.005
            },
            {
                "PredictData": 22.979
            },
            {
                "PredictData": 19.581
            },
            {
                "PredictData": 21.844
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
