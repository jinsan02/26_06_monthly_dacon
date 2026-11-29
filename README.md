# 성균관대학교 멀티모달 AI 챌린지

이미지·문맥·질문을 보고 근거가 부족한 경우까지 포함해 세 답 중 하나를 고릅니다.

## 1. 팀 소개

DACON 6월 대회

| [노진산](https://github.com/jinsan02) |
|---|
| 프롬프트 비교와 응답 검증 |

## 2. 프로젝트 개요

사회적 편향을 묻는 질문에서 답을 추측하는 것도, 늘 모른다고 하는 것도 오류입니다.  
같은 모델에서 근거를 읽는 순서를 바꿨습니다.  
어떤 프롬프트가 모른다는 답을 과하게 선택하는지 비교했습니다.

**목표** 시각·텍스트 근거를 조합한 답과 최종 제출 형식을 검사합니다.

## 3. 기술 스택

<img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Python-Dark.svg" height="28" alt=""> **Python** <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/PyTorch-Dark.svg" height="28" alt=""> **PyTorch** <img src="https://cdn.simpleicons.org/qwen" height="28" alt=""> **Qwen2.5-VL**

## 4. WBS

| 작업 | 산출물 |
|---|---|
| 프롬프트 | [src/prompt.py](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/src/prompt.py) |
| 모델 추론 | [src/infer_qwen.py](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/src/infer_qwen.py) |
| 제출 형식 검사 | [scripts/check_submission.py](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/scripts/check_submission.py) |

## 5. 요구사항 명세

샘플마다 허용된 세 레이블 중 하나를 제출하고 프롬프트별 결과를 대조합니다.

[저장소 이슈 목록](https://github.com/jinsan02/26_06_monthly_dacon/issues) · [구현 근거](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/scripts/check_submission.py)

## 6. 데이터 구조

```mermaid
flowchart LR
    N0["샘플 ID와 입력"] --> N1["모델 원문"] --> N2["상세 CSV와 제출 CSV"]
```

[Wiki · 데이터 구조](https://github.com/jinsan02/26_06_monthly_dacon/wiki/Portfolio-Guide#데이터-구조)

## 7. 주요 프로시저

```mermaid
flowchart LR
    N0["이미지와 문맥"] --> N1["프롬프트"] --> N2["모델 응답"] --> N3["레이블 CSV"]
```

[Wiki · 기능 하나의 데이터 흐름](https://github.com/jinsan02/26_06_monthly_dacon/wiki/Portfolio-Guide#데이터-흐름)

## 8. 수행 결과

시각·문맥 근거를 먼저 읽는 v2는 0.8063, Unknown 우선 v3는 0.7750이었습니다. 최종 59위/263팀입니다.

[기존 상세 문서](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/README.md)

## 9. 회고

편향된 추측을 줄이려고 ‘알 수 없음’을 먼저 고려하게 했더니 점수가 0.8063에서 0.7750으로 낮아졌습니다.  
같은 모델에서도 불확실성을 지나치게 강조하면 근거가 있는 질문까지 놓칠 수 있었습니다.  
최종 제출에는 이미지와 문맥의 근거부터 살피는 프롬프트를 선택했습니다.
