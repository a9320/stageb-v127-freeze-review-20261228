# CHUNKS_MANIFEST · givegpt.rar · base64 分块（8 块）

**目标文件**：`givegpt.rar`，47588 字节，SHA-256 `83f6ac06d833a520f562fbc3642a977ec4076b122ff4623b6511b2e6453612ac`。
**拼法**：按 part01 → part08 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 63452 个字符的 base64 串；`base64.b64decode(...)` 后应为 47588 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `8174a1834c67fd7880260d444a67efacf9eb3a4275c397b8a3ec8e5bb4e79eaa` | 6000 | `9249e68763a85d8e0665d24dd33281d138e249e6347b4c025f1f27992d543a13` |
| `part02.txt` | 8000 | `8a4dbc14fbf65e81bc831f46bb7bc44c69c39e8cd4db9208e38c8f0938aa6f7f` | 6000 | `3e50dd4c939f260021ad3e10c750096ea3dd56a7e9128980778e4f5d63e9916f` |
| `part03.txt` | 8000 | `c101726981e8422197cf3d37a43fab12e026b14ae40a2c7503626fd4c22ebdb8` | 6000 | `e30f0d1ed2d07c3a96a4a5bff27447fb5c4d7808c1663814f97733736b7bfa8f` |
| `part04.txt` | 8000 | `da8c0b0a1f922c314fe431228956385e37aa563344cfcf8884e471d8c61a880d` | 6000 | `ce499c529b12cac9d4dfda88c5bb7b0775aa5b5ff75f155e4d18e3c050cc846c` |
| `part05.txt` | 8000 | `0f6906a6f4bca9454bf5fa885bf362450b9808a33795aeb91a3d94fc42fc93fa` | 6000 | `7da62543c626ddd522eecc61baafa0db5803b726b4080a6b9bf472fbf3204c02` |
| `part06.txt` | 8000 | `45280be23641d95ce469c1d2b3eea0817a5a77f755e7c5a8cfb5d74dccb51edc` | 6000 | `c7f3d6124be67ae6a8e4bc13c2b486d847db2523a6ca8d51b92c616d1ecf565f` |
| `part07.txt` | 8000 | `457d5b348e32ea34ae1a39c94749d01556561ee18da25fda882adf4d5ad4511b` | 6000 | `98acec66a520ed54cd7e822bf895f7b79713dde37b2c4a4f6ac6543fa7d492ff` |
| `part08.txt` | 7452 | `4d59cd062dbb45c2b1b06066db8d01d0ab73b8c436278fa5a74e0dcee4f07333` | 5588 | `331c99b2f6fda2d95c65e14b150a772184d174aa4c1f9bd8ce56ba10cb76416b` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "8174a1834c67fd7880260d444a67efacf9eb3a4275c397b8a3ec8e5bb4e79eaa", "decoded_bytes": 6000, "decoded_sha256": "9249e68763a85d8e0665d24dd33281d138e249e6347b4c025f1f27992d543a13"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "8a4dbc14fbf65e81bc831f46bb7bc44c69c39e8cd4db9208e38c8f0938aa6f7f", "decoded_bytes": 6000, "decoded_sha256": "3e50dd4c939f260021ad3e10c750096ea3dd56a7e9128980778e4f5d63e9916f"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "c101726981e8422197cf3d37a43fab12e026b14ae40a2c7503626fd4c22ebdb8", "decoded_bytes": 6000, "decoded_sha256": "e30f0d1ed2d07c3a96a4a5bff27447fb5c4d7808c1663814f97733736b7bfa8f"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "da8c0b0a1f922c314fe431228956385e37aa563344cfcf8884e471d8c61a880d", "decoded_bytes": 6000, "decoded_sha256": "ce499c529b12cac9d4dfda88c5bb7b0775aa5b5ff75f155e4d18e3c050cc846c"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "0f6906a6f4bca9454bf5fa885bf362450b9808a33795aeb91a3d94fc42fc93fa", "decoded_bytes": 6000, "decoded_sha256": "7da62543c626ddd522eecc61baafa0db5803b726b4080a6b9bf472fbf3204c02"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "45280be23641d95ce469c1d2b3eea0817a5a77f755e7c5a8cfb5d74dccb51edc", "decoded_bytes": 6000, "decoded_sha256": "c7f3d6124be67ae6a8e4bc13c2b486d847db2523a6ca8d51b92c616d1ecf565f"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "457d5b348e32ea34ae1a39c94749d01556561ee18da25fda882adf4d5ad4511b", "decoded_bytes": 6000, "decoded_sha256": "98acec66a520ed54cd7e822bf895f7b79713dde37b2c4a4f6ac6543fa7d492ff"}, {"part": "part08.txt", "chars": 7452, "text_sha256": "4d59cd062dbb45c2b1b06066db8d01d0ab73b8c436278fa5a74e0dcee4f07333", "decoded_bytes": 5588, "decoded_sha256": "331c99b2f6fda2d95c65e14b150a772184d174aa4c1f9bd8ce56ba10cb76416b"}]
```

