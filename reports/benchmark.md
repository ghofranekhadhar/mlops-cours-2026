# Benchmark de latence — german-credit, modèle v12

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.16

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 4.945 | 7.004 | 8.932 |
| onnx_python | 0.105 | 0.132 | 0.166 |
| onnx_batch_100 | 0.433 | 0.531 | 0.749 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x47.0
