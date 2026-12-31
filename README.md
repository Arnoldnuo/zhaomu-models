# 朝暮 DawnDusk 离线模型镜像（Qwen3-ASR）

朝暮 DawnDusk 的端侧语音识别模型镜像，作为 HuggingFace / hf-mirror / CNB Release 之外的 GitHub Releases 下载源。

- 模型：`sherpa-onnx-qwen3-asr-0.6B-int8-2026-03-25`
- 上游：<https://huggingface.co/csukuangfj2/sherpa-onnx-qwen3-asr-0.6B-int8-2026-03-25>
- 许可证：模型来源 Qwen3-ASR，Apache-2.0（<https://github.com/QwenLM/Qwen3-ASR>）
- Release：`models-v1`
- 下载地址模板：`https://github.com/Arnoldnuo/zhaomu-models/releases/download/models-v1/<文件名>`

只包含识别必需的 6 个文件（约 941 MB）；tokenizer 文件在 Release 中按扁平文件名存放（`tokenizer_config.json` / `vocab.json` / `merges.txt`），App 下载后会放回 `tokenizer/` 子目录。

| 文件 | 字节数 | SHA256 |
| --- | ---: | --- |
| conv_frontend.onnx | 44,148,281 | `d22dc4423e0940e49884e903d2ea2f7e5567c14fc1aed97e4e26d6b8f208ef9e` |
| encoder.int8.onnx | 182,491,662 | `60748d3e6744a57c9c91e1b17424a6c2990567e8adceb0783940c03ed98fa9d9` |
| decoder.int8.onnx | 755,914,231 | `4f6885be5959ae26af3089d38ee7972c5fafbeeb1cf8d5e76eab6d8b61ca5771` |
| tokenizer_config.json | 12,487 | `4942d005604266809309cabc9f4e9cb89ce855d59b14681fdc0e1cc62ea26c4c` |
| vocab.json | 2,776,833 | `ca10d7e9fb3ed18575dd1e277a2579c16d108e32f27439684afa0e10b1440910` |
| merges.txt | 1,671,853 | `8831e4f1a044471340f7c0a83d7bd71306a5b867e95fd870f74d0c5308a904d5` |

## 重新发布 / 更新镜像

在 Actions 页面手动运行 `mirror-model.yml` `workflow_dispatch`：runner 依次从 HuggingFace、hf-mirror、CNB Release 拉取 6 个文件，校验 SHA256 后上传到 Release `models-v1`。本机不直接上传权重（上传带宽太慢）。

```bash
gh workflow run mirror-model.yml -R Arnoldnuo/zhaomu-models
gh run list -R Arnoldnuo/zhaomu-models --limit 3
```

模型清单唯一事实来源是 App 仓库 `apps/zhaomu/codes/zhaomu/src/services/ondevice-model.ts` 的 `MODEL_FILES`。
