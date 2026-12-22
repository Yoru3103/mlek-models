# MiniMind2-Small for Ethos-U85

These ExecuTorch models target Ethos-U85 Z1024 with 512 KiB dedicated SRAM,
128 tokens and INT16 persistent KV caches. They are derived from
[jingyaogong/MiniMind2-Small](https://huggingface.co/jingyaogong/MiniMind2-Small/tree/8c0c0de640cd532fee03d329b95a58c56591b5bc)
by quantizing the weights and activations and compiling for Ethos-U85.
See the [Apache 2.0 license](LICENSE).

| MLEK option | PTE directory | Model |
| --- | --- | --- |
| `--model per-node` (default) | [default](default/) | Per-node rsqrt scaling |
| `--model prequant` | [prequant](prequant/) | Prequantized constants |
| `--model p1` | [p1](p1/) | SQ05 and GPTQ v2 candidate |

All three use the host tokenizer and chat template in `default/hf_tokenizer/`
and the firmware byte table in `default/tokenizer_bytes.bin`. Run
`python mlek.py all minimind2_small --run` in the MLEK checkout.
