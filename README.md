# local-llm-lab

작은 LLM(Large Language Model)을 내 컴퓨터에서 돌리고, 재고, 고쳐 보는 자습 저장소. 외부 주장을 원문과 대조하고 직접 재 보는 「주장 → 측정 → 재현」 순서로 진행함.

- 상태: 설계 단계 (2026-12-11). 실습은 아직 시작 전
- 첫 과제: 소형 model의 한국어 답변에 한자가 섞이는 비율을 재고, LoRA(Low-Rank Adaptation)로 줄여 보기
- 관련 저장소
    - [llm-langchain-apps](https://github.com/Y1OO5B-Lrnng/llm-langchain-apps): 이 저장소에서 띄운 model을 `base_url`로 불러 쓰는 쪽
    - [term-hierarchy의 llm-model 초안](https://github.com/Y1OO5B-Lrnng/term-hierarchy/tree/main/llm-model): 실습하면서 용어를 모으는 곳

## 시작한 계기

2026-12-10에 「Qwen4-35B-A3B용 LoRA adapter 113개를 업무별로 끼워 쓰라」는 게시물을 원문과 대조함. 수치는 원문 그대로였지만 전부 작성자 자체 평가였고, 실행 방법은 실제보다 쉽게 그려져 있었음. 게시물에 빠진 단계는 「쓰기 전에 내 작업으로 직접 재 보기」 하나였고, 그 단계를 연습하려고 이 저장소를 만듦. 대조 결과는 [CLAIMS.md](CLAIMS.md)에 있음.

## 환경

| 기기 | 맡는 일 | 근거 |
|---|---|---|
| MacBook Air M2, 통합 memory 16GB | 추론, 평가, serving, 2B~4B model 학습 | 2026-12-11 점검. GPU(Graphics Processing Unit) 권장 한도 11.84GiB. 2B~4B는 추론과 QLoRA(Quantized LoRA) 학습 모두 여유, 9B는 4bit 양자화 추론까지 |
| Windows 노트북. Ryzen AI 5 330, RAM(Random Access Memory) 16GB, 내장 GPU | 문서, 결과 정리, 용어 계층도 | NVIDIA GPU가 없어 로컬 LLM 실습은 하지 않음 |
| 클라우드 notebook (선택) | 9B 이상 학습 | 필요할 때만 씀 |

- Qwen4-35B-A3B model과 그 LoRA adapter는 이 맥에서 돌릴 수 없음. 가장 작은 구성도 GPU에 11.88GB가 필요해 한도를 넘음
- 그래서 Qwen4와 같은 Gated DeltaNet 구조인 Qwen3.5-2B, Qwen3.5-4B model로 원리를 익힘

## 설계 원칙

1. 질문 하나에 폴더 하나. `01_`처럼 번호를 붙이고, 폴더 이름이 질문이 되게 함
2. 측정 먼저. `evals/`를 가장 먼저 만들고, 모든 단계가 같은 도구로 잼
3. 재현 정보 고정. model과 adapter의 repo ID(identifier)와 revision, 양자화 종류, llama.cpp build 번호, seed와 sampling 값을 [models.md](models.md)에 적음. model이 바뀌면 models.md 한 줄만 바뀌게 함
4. 결과 카드. 단계마다 같은 형식으로 `results/`에 씀 (아래 「결과 카드 형식」)
5. model 가중치와 dataset은 올리지 않음. `.gitignore`로 미리 막아 둠

## 폴더 구조 (예정)

```
local-llm-lab/
├── README.md
├── CLAIMS.md                     # 외부 주장 검증표
├── models.md                     # model, adapter, runtime 고정표
├── evals/
│   ├── hanzi_leak/               # 한자 혼입 측정 도구 (01에서 처음 만듦)
│   └── regression/               # 일반 능력 회귀 점검 소표본 (05 부작용 측정용)
├── 01_local_inference/
├── 02_openai_compatible_serving/
├── 03_eval_baseline/
├── 04_apply_lora/
├── 05_train_lora_sft/
├── 06_preference_rl/             # 선택
├── 07_convert_merge_serve/
└── results/                      # 결과 카드(.md)와 작은 원자료(.csv, .jsonl)
```

폴더는 그 단계를 시작할 때 만듦. 지금은 README.md, CLAIMS.md, models.md, `.gitignore`만 있음.

## 단계

| 단계 | 질문 | 도구 | 끝났다고 볼 기준 |
|---|---|---|---|
| 01 로컬 추론 | 양자화 수준에 따라 memory, 속도, 혼입률이 어떻게 달라지나. 혼입이 잴 만큼 있나 | llama.cpp runtime (Metal) | Qwen3.5-2B의 `Q4_K_M`과 `Q8_0`을 memory, token/s, 혼입률로 비교한 표. 개발 세트만 씀 |
| 02 OpenAI 호환 serving | 기존 LangChain 코드를 로컬 model로 돌릴 수 있나 | `llama-server` | llm-langchain-apps의 chain 하나를 `base_url`만 바꿔 돌리고, 동시 요청 1개, 4개, 8개에서 지연을 잼 |
| 03 평가 기준선 | 이후 모든 비교의 기준값은 얼마인가 | `evals/hanzi_leak` | 봉인 세트까지 포함한 base model 수치 (seed 3개, 신뢰구간) |
| 04 공개 adapter 적용 | adapter를 붙이고 세기를 바꾸면 무엇이 바뀌나 | `--lora`, `--lora-scaled` | 기준선 대비 개선, 회귀, 노이즈 판정 |
| 05 LoRA SFT(Supervised Fine-Tuning) | 직접 학습한 LoRA로 혼입이 줄어드나. 어느 층에 붙여야 하나 | mlx-lm library | 같은 데이터로 attention 투영(`q/k/v/o_proj`)만 학습한 LoRA와 MLP(Multi-Layer Perceptron)까지 학습한 LoRA를 비교 |
| 06 선호 학습 (선택) | DPO(Direct Preference Optimization)와 GRPO(Group Relative Policy Optimization)는 SFT와 무엇이 다른가 | 미정 | 맛보기 한 번 |
| 07 변환, 병합, serving | 직접 만든 adapter를 01의 runtime에서 쓸 수 있나 | llama.cpp 변환 script | GGUF 파일로 바꿔 따로 불러온 adapter와 병합본의 속도를 비교하고, 변환 오류를 기록 |

- 01의 혼입률이 1% 미만이면 05로 가지 않음. 혼입을 잘 일으키는 prompt 세트(한자어가 많은 법률이나 의학 주제, 중국어가 섞인 맥락)로 바꾼 뒤 다시 잼
- 01은 개발 세트로 현상이 있는지만 보고, 03에서 봉인 세트를 더해 기준값을 확정함
- 04는 소형 model용 한자 혼입 adapter를 아직 찾지 못함. 찾지 못하면 아무 공개 adapter로 적용 절차를 연습하고, 혼입률이 바뀌는지만 잼
- 05는 Thinking Machines의 LoRA Without Regret 글이 권한 「모든 층, 특히 MLP에 붙이기」를 작게 다시 확인하는 실험이기도 함

## 첫 과제: 한국어 한자 혼입

측정 규칙. 맥북 점검 session의 계획(2026-12-11)에 검토 의견을 더한 것.

- 대상 글자: CJK(Chinese, Japanese, Korean) 통합 한자, 확장 A~I, 호환 한자. 가나는 따로 셈. 중국어 문장부호(「，」, 「。」, 「：」)도 따로 셈
- 지표: 한자가 1자 이상 섞인 답변의 비율(주 지표), 글자 단위 한자 비율(보조 지표)
- `<think>` block은 빼고 셈
- 허용 목록: prompt에 이미 있던 한자, prompt가 병기를 요구한 경우, 미리 정한 목록(사자성어, 법률 용어, 인명)의 `한글(漢字)` 병기. 허용 전과 후 수치를 모두 적음
- prompt 세트: 개발 세트 90개, 봉인 세트 90개. 봉인 세트는 학습 전에 확정하고 파일 hash를 기록함. 학습 데이터와 hyperparameter 선택에는 쓰지 않음
- 생성 설정: seed 0, 1, 2. thinking 끔. temperature 0.7, top_p 0.8, top_k 20 (Qwen model card의 non-thinking 권장값)
- 조건: base `Q4_K_M`, base `Q8_0`, 공개 adapter, 직접 학습한 LoRA
- 통계: 평균과 표준편차, prompt 단위 bootstrap 신뢰구간
- 부작용: 정당한 한자 억제, 고유명사 표기 변화, 다른 언어로 쓴 코드 깨짐, 일반 능력 회귀

model 후보

| model | 역할 |
|---|---|
| Qwen3.5-2B | 주 실험 대상. 추론과 학습 모두 여유 |
| Qwen3.5-4B | 크기에 따른 혼입률 비교 |
| Qwen3-1.7B (선택) | Gated DeltaNet이 없는 대조군. 07 변환이 막힐 때 우회로 |

## 알려진 위험

- mlx-lm의 Qwen3.5 학습 지원은 확인 전임. 05를 시작하기 전에 10 iter 시험부터 함
- llama.cpp 이슈 #33843: Gated DeltaNet 투영(`in_proj_*`)을 학습한 LoRA는 GGUF 변환 뒤 불러오기에 실패함 (2026-12-07 댓글 기준 미해결). 05에서 `in_proj_*`는 학습 대상에서 뺌
- mlx-lm의 GGUF 내보내기는 Mistral, Mixtral, Llama 계열만 지원함. Qwen3.5는 병합한 뒤 llama.cpp 변환 script를 거쳐야 할 것으로 봄 (추정)
- Ollama runtime과 LM Studio app은 LoRA adapter를 따로 불러오지 못하므로 쓰지 않음
- 팬 없는 기종이라 긴 학습에서 발열로 느려질 수 있음. 20~30분 단위로 나누고 checkpoint를 자주 저장함

## 결과 카드 형식

`results/`에 단계마다 하나씩 씀.

- 질문
- 기준선
- 바꾼 것 하나
- 지표, 표본 수, seed
- 결과: 개선, 회귀, 노이즈 중 하나
- 결론
- 한계와 다음 질문

## 올리지 않는 것

- model 가중치(`.gguf`, `.safetensors`), adapter 파일, Hugging Face cache
- 학습 데이터 원본. 개수, 만든 방법, 파일 hash만 적음
- 봉인 세트 원문. 평가가 끝날 때까지 hash만 올리고, 끝나면 원문을 올림
