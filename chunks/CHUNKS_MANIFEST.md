# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，14258 字节，SHA-256 `fbf21b10093c84b087b5513b0c5a72cc1ede2b7f0184f40c22816b46608ab18d`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 19012 个字符的 base64 串；`base64.b64decode(...)` 后应为 14258 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `ccc37b932435a4f2b7f1b29c3b0b6fdad59e610cc1438f38fee23f41b86e43af` | 6000 | `0999ed535137ed3ec5e29d29c98722b8126713c8fe46b73e807eb39648d8be59` |
| `part02.txt` | 8000 | `4fed9ab5edbe08875d290d96caa43b630fcf03070229c878d61f2381b06df008` | 6000 | `b31845df4013a6752d4f8813ad1b6be9fba4073fe5d12a812ff08161a192104a` |
| `part03.txt` | 3012 | `a67143397b36a74583934a81700545240e62a5bf33d0c9afb3a0cb7d30fda533` | 2258 | `956f2c04f7f67f6f4df23d37096dba0245d751506fb70cc63bbc7dd0e71053d5` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "ccc37b932435a4f2b7f1b29c3b0b6fdad59e610cc1438f38fee23f41b86e43af", "decoded_bytes": 6000, "decoded_sha256": "0999ed535137ed3ec5e29d29c98722b8126713c8fe46b73e807eb39648d8be59"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "4fed9ab5edbe08875d290d96caa43b630fcf03070229c878d61f2381b06df008", "decoded_bytes": 6000, "decoded_sha256": "b31845df4013a6752d4f8813ad1b6be9fba4073fe5d12a812ff08161a192104a"}, {"part": "part03.txt", "chars": 3012, "text_sha256": "a67143397b36a74583934a81700545240e62a5bf33d0c9afb3a0cb7d30fda533", "decoded_bytes": 2258, "decoded_sha256": "956f2c04f7f67f6f4df23d37096dba0245d751506fb70cc63bbc7dd0e71053d5"}]
```

