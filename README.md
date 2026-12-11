# MLEK model assets

Model resources for the MLEK use cases, organized under `models/<usecase>/`.

| Directory | Contents |
| --- | --- |
| `models/qrcode/quantized/` | 256x256 INT8 PT2 and TFLite inputs for model compilation |
| `models/qrcode/default/` | Default Ethos-U85-1024 Dedicated SRAM 384 KiB PTE, labels and export report |

Run `python mlek.py setup qrcode` from the MLEK source checkout. The source repository pins a commit and verifies the SHA-256 of each required file.

[MLEK source and setup instructions](https://github.com/Yoru3103/ml-embedded-evaluation-kit/tree/refactor/unified-cli)
