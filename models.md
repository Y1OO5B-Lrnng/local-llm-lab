# model, adapter, runtime 고정표

결과를 다시 낼 수 있도록, 받은 파일과 쓴 도구마다 한 줄씩 적음.

- revision: Hugging Face 저장소의 commit hash
- 파일 hash: `shasum -a 256 파일`의 결과
- 빈칸은 받을 때 채움. 크기는 model card에 적힌 값

## model

| 이름 | 역할 | repo ID(identifier) | revision | 파일 | 양자화 | 파일 hash | 크기 | 받은 날 |
|---|---|---|---|---|---|---|---|---|
| Qwen3.5-2B | 주 실험 대상 | `unsloth/Qwen3.5-2B-GGUF` | | | `Q4_K_M` | | 1.28GB | |
| Qwen3.5-2B | 주 실험 대상 | `unsloth/Qwen3.5-2B-GGUF` | | | `Q8_0` | | 2.01GB | |
| Qwen3.5-4B | 크기 비교 | `unsloth/Qwen3.5-4B-GGUF` | | | `Q4_K_M` | | 2.74GB | |
| Qwen3.5-4B | 크기 비교 | `unsloth/Qwen3.5-4B-GGUF` | | | `Q8_0` | | 4.48GB | |
| Qwen3.5-2B | 05 학습용 원본 | `Qwen/Qwen3.5-2B` | | | 원래 정밀도 | | | |

## adapter

| 이름 | base model | repo ID | revision | 형식 | 크기 | 받은 날 |
|---|---|---|---|---|---|---|
| | | | | | | |

## runtime

| 이름 | version 또는 build 번호 | 설치 방법 | 확인한 날 |
|---|---|---|---|
| llama.cpp | `llama-server --version`으로 확인 | Homebrew | |
| mlx-lm | | uv | |

## 생성 기본값

seed 0, 1, 2 / thinking 끔 / temperature 0.7 / top_p 0.8 / top_k 20
