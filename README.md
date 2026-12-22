# MLEK model assets

Quantized source models and default deployment binaries for the MLEK use cases.
The MLEK source repository pins the model commit and the SHA-256 of each file.

Run `python mlek.py setup <usecase>` and then `python mlek.py build <usecase>`
in the source checkout to use a packaged default.

Each use case uses `models/<usecase>/quantized/` for compilation inputs
and `models/<usecase>/default/` for the precompiled firmware assets and reports.
KWS+ASR references the same keyword and ASR binaries used by the standalone presets.

| Use case | Model resources |
| --- | --- |
| `ad` | [models/ad](models/ad/) |
| `asr` | [models/asr](models/asr/) |
| `coco_detection` | [models/coco_detection](models/coco_detection/) |
| `gesture_detection` | [models/gesture_detection](models/gesture_detection/) |
| `img_class` | [models/img_class](models/img_class/) |
| `inference_runner` | [models/inference_runner](models/inference_runner/) |
| `kws` | [models/kws](models/kws/) |
| `kws_asr` | [models/kws_asr](models/kws_asr/) |
| `minimind2_small` | [MiniMind2-Small ctx128 models and tokenizer](models/minimind2_small/) |
| `noise_reduction` | [models/noise_reduction](models/noise_reduction/) |
| `object_detection` | [models/object_detection](models/object_detection/) |
| `pico_face` | [models/pico_face](models/pico_face/) |
| `qrcode` | [models/qrcode](models/qrcode/) |
| `vww` | [models/vww](models/vww/) |

## Upstream sources

The default Arm ML-zoo and Emza resources come from the source URLs recorded
in their compilation reports. The reports identify the quantized input and
record the Vela deployment configuration and output checksum.

- [Arm ML-zoo license](licenses/arm-ml-zoo.txt)
- [Emza ModelZoo v1.0 license](licenses/emza-modelzoo-v1.0.txt)
- [Pico Faces license](models/pico_face/default/LICENSE-pico-faces)

[MLEK source and setup instructions](https://github.com/Yoru3103/ml-embedded-evaluation-kit/tree/refactor/unified-cli)
