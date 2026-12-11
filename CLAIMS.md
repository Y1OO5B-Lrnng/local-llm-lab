# 주장 검증 기록

외부 주장을 원문과 대조하고, 할 수 있으면 직접 잰 결과를 나란히 적음. 날짜는 확인한 날.

판정은 다섯 가지 중 하나로 적음: 정확, 대체로 맞음, 범위 한정, 과장, 미검증.

## 1. Qwen4-35B-A3B LoRA adapter 게시물 (확인 2026-12-10)

게시물 요지: 「Qwen4-35B-A3B model에 LoRA(Low-Rank Adaptation) adapter 113개가 붙었고, 업무별로 끼워 쓰면 된다」

| # | 게시물 주장 | 원문 대조 | 판정 | 내 측정 |
|---|---|---|---|---|
| 1 | 한국어 한자 혼입 31/45 → 0/45 | 원문 일치(한국어 45문항, thinking 끔, `IQ3_S`). 학습 없이 출력층에 회귀로 계산한 rank-37 보정. 경쟁 adapter 작성자의 15개 언어 봉인 세트 측정에서는 기본 45.6%가 25.2%로, 절반만 줄어듦 | 과장 (수치는 정확, 일반화가 과장) | 03 이후 소형 model로 재현 |
| 2 | BFCL(Berkeley Function Calling Leaderboard) 74.56% → 87.97% | 원문 일치. 자체 평가, BFCL v3의 7개 분할 1,820문항, `IQ4_XS`. 같은 카드에서 GPQA(Graduate-Level Google-Proof Q&A)와 MATH benchmark는 소폭 하락 | 범위 한정 | 하지 않음 |
| 3 | 출력 token 47% 감소, 시간 약 50% 감소 | preview판 카드의 「두 model이 모두 푼 70과제」 기준 수치. 같은 카드에 정확도 −4.8%p가 있음. 게시물이 이름 붙인 정식판 카드는 2~13% 감소 | 과장 (선택적 인용) | 하지 않음 |
| 4 | 출처 링크 정확도 2.67% → 61.33% | 원문 일치. 평가셋은 게시자가 만든 278문항이고 자사 문서가 포함됨. 일반 능력은 95.83%에서 91.67%로 내려감 | 범위 한정 | 하지 않음 |
| 5 | EuroGEC-QSA adapter는 8MB급 | PEFT(Parameter-Efficient Fine-Tuning) 형식 7.38MB, GGUF 형식 8.41MB | 정확 | |
| 6 | 업무 자동화에는 Hermes-adapted | Hermes Agent 안에서 쓰는 코드 작성과 terminal 작업용 adapter. 정확도 소폭 하락 | 과장 (용도를 잘못 소개) | |
| 7 | 수십~수백 MB로 능력 교체 | 7MB~169MB. Ollama와 LM Studio 사용자는 병합본(model 전체)을 다시 받아야 함 | 대체로 맞음 | |
| 8 | llama.cpp 「등」에서 `--lora`로 적용 | llama.cpp만 확실함. 최신 build가 필요하고, 직접 변환하는 경로에 미해결 bug(이슈 #33843)가 있음 | 과장 (「등」) | 07에서 확인 |
| 9 | 업무별로 바꿔 끼워 쓰기 | 기술적으로는 가능. 여러 개를 겹친 효과는 검증되지 않았고, 특정 도구용 adapter는 그 도구 안에서만 의미가 있음 | 과장 (처방) | 04에서 일부 확인 |
| 10 | 성향을 바꾸는 LoRA는 주의 | 116개 중 약 12개가 거절 제거류 | 정확 | |

종합: 무엇이 나와 있는지 보여 주는 지도로는 쓸 만하고, 무엇을 쓰라는 처방으로는 부족함. 빠진 단계는 「쓰기 전에 내 작업으로 직접 재 보기」 하나.

출처
- model: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- adapter 목록: [Hugging Face API(Application Programming Interface), base_model:adapter filter](https://huggingface.co/api/models?filter=base_model:adapter:Qwen/Qwen4-35B-A3B&limit=200&sort=downloads&direction=-1)
- adapter 카드
    - [Multilingual-Fix](https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA)
    - [langleak-fix](https://huggingface.co/Baguvics/Qwen4-35B-A3B-langleak-fix-LoRA)
    - [pi-adapted-xhigh-preview](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted-xhigh-preview)
    - [pi-adapted](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted)
    - [hermes-adapted](https://huggingface.co/harness-hub/Qwen4-35B-A3B-hermes-adapted-xhigh-preview)
    - [MemoryCitation](https://huggingface.co/RheinIndustries/Qwen4-35B-A3B-MemoryCitation-LoRA)
    - [EuroGEC-QSA](https://huggingface.co/RheinIndustries/Qwen4-35B-A3B-EuroGEC-QSA)
- runtime: [llama.cpp 이슈 #33843](https://github.com/ggml-org/llama.cpp/issues/33843), [Ollama Modelfile 문서](https://docs.ollama.com/modelfile), [Ollama Import 문서](https://docs.ollama.com/import)

## 2. 처음 적은 참고 사실의 정정 (확인 2026-12-11)

이 저장소를 설계하며 2026-12-10에 적은 참고 사실을, 맥북 점검 session이 1차 출처로 다시 확인해 바로잡음.

| 처음 적은 내용 | 바로잡은 내용 | 출처 |
|---|---|---|
| Qwen4-35B-A3B의 알려진 최소 실험 구성은 RAM(Random Access Memory) 64GB에 VRAM(Video RAM) 16GB | 더 작은 구성도 있음. Unsloth 카드는 n-gram 표를 SSD(Solid State Drive)에 두면 3bit 양자화가 RAM 18GB에서 돈다고 적음 | [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) |
| 가장 작은 공개 병합 GGUF(`IQ1`)는 21.2GB | Unsloth `IQ1_S`는 21.3GB. ISTA-DASLab은 본체 13.39GB에 n-gram 표(bfloat16 형식 40.96GB 또는 `Q8` 21.76GB)를 따로 배포함 | [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |
| 이슈 #33843은 12/5 기준 미해결 | 12/7 댓글 기준으로도 열려 있고 Backlog 상태. Qwen3.5도 「아마 영향받음(미검증)」으로 적혀 있어 이 저장소의 07 단계에 직접 걸림 | [llama.cpp 이슈 #33843](https://github.com/ggml-org/llama.cpp/issues/33843) |

## 3. 16GB Mac에서 Qwen4-35B-A3B 실행 보고 (확인 2026-12-11)

| 주장 | 확인 결과 | 판정 |
|---|---|---|
| M1 Pro 16GB에서 `IQ2_XXS`로 17 token/s, swap 9.56GB | 개인 blog 글 하나뿐인 2차 출처. 이 맥(M2 16GB)의 GPU(Graphics Processing Unit) 권장 한도 11.84GiB로는 가장 작은 구성(GPU 11.88GB)도 KV(Key-Value) cache 없이 넘음. 뜨더라도 2bit 양자화와 swap 위에서 잰 수치는 믿기 어려움 | 미검증 |

출처: [dev.to 글](https://dev.to/aditi_gupta_8d81622a592aa/how-to-run-qwen-4-35b-on-a-16gb-mac-with-llamacpp-jd5)
