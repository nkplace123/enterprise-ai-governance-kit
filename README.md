# enterprise-ai-governance-kit

기업 환경에서 생성형 AI 및 코드 보조 도구를 도입·운영할 때 필요한 **PoC 평가 기준, 자료 입력 보안 등급, 배포·회수 승인 절차, 부서별 비용 정산 양식**을 정리한 실무 문서 키트입니다.

## 왜 이 기준이 필요한가

부서별로 법인카드를 사용해 생성형 AI를 개별 구독하기 시작하면 운영상 두 가지 문제가 바로 드러납니다.

1. **보안 통제 공백**: 개인 계정(Free/Plus 등)에 사내 문서, 계약 조건, 개인정보가 입력돼도 모델 학습 제외 여부나 로그를 회사 차원에서 확인·통제할 수 없습니다.
2. **중복 지출과 방치된 좌석**: 같은 도구를 여러 부서가 따로 결제하거나, 퇴직·부서 이동 후에도 결제가 유지되는 좌석이 쌓입니다.

반대로 사내에서 생성형 AI를 일괄 차단하면 개인 휴대폰이나 외부 네트워크를 쓰는 Shadow AI로 우회하는 경우가 많습니다. 이 키트는 전면 차단 대신 **승인된 기업용 도구 제공 + 입력 자료 등급 기준 + ITSM 기반 배포·회수 + 월간 비용 정산**의 4단계로 통제 가능한 운영 체계를 잡는 데 초점을 맞췄습니다.

## 전체 운영 흐름

```text
[1단계: PoC·도구 선정]  →  [2단계: 보안·입력 기준 수립]  →  [3단계: ITSM 승인·배포·회수]  →  [4단계: 월간 사용량·비용 정산]
   기능·보안·요금 비교        자료 4등급 입력 기준 확정        부서 수요·보안 승인·ITGC 연계      개별 결제 통합·부서별 배분
```

## 문서 구성

### 가이드 문서 (`docs/`)

| 문서 | 다루는 내용 |
| :--- | :--- |
| [01-poc-evaluation-framework.md](docs/01-poc-evaluation-framework.md) | 생성형 AI·코드 보조 도구 후보군 비교 기준, 필수 보안 요건(학습 제외·관리자 콘솔), PoC 운영 방식 |
| [02-data-classification-policy.md](docs/02-data-classification-policy.md) | 사내 자료 4등급 분류(공개·사내 일반·대외비·개인정보/규제)별 허용/금지 기준과 현장 판단 예시 |
| [03-approval-and-lifecycle.md](docs/03-approval-and-lifecycle.md) | 부서 수요 기반 단계적 배포, ITSM 신청·승인 흐름도, 장기 미사용 및 퇴직·이동 시 계정 회수(ITGC 연계) |
| [04-cost-allocation-guide.md](docs/04-cost-allocation-guide.md) | 부서별 개별 결제 정리 절차, 월간 사용량 집계, 코스트센터(Cost Center) 기준 비용 배분(Chargeback) 규칙 |

### 실무 템플릿 (`templates/`)

| 파일 | 용도 |
| :--- | :--- |
| [ai-tool-poc-matrix.csv](templates/ai-tool-poc-matrix.csv) | 후보 도구별 보안·관리·요금 비교 평가표 (공개 시장 제품 기준 작성 예시 포함) |
| [pre-deployment-checklist.csv](templates/pre-deployment-checklist.csv) | 전사 배포 전 정보보호·법무/계약·계정관리 사전 점검 체크리스트 |
| [monthly-cost-chargeback.csv](templates/monthly-cost-chargeback.csv) | 월간 부서별 좌석 수, 활성 사용자 비율, 비용 배분 정산표 (더미 데이터) |

## 사용 시 참고

- 모든 문서와 CSV 예시는 특정 기업·협력사·실제 계약 정보를 제외하고 범용 기준으로 작성했습니다.
- 각 도구의 세부 요금과 Enterprise 플랜 정책은 벤더 정책 변경에 따라 달라질 수 있으므로, 실제 계약 전 공식 약관(DPA·Zero Data Retention 조항 포함)을 반드시 확인해야 합니다.
- 월간 비용 배분 및 미사용 좌석 자동 집계용 경량 스크립트는 별도 저장소(`it-ops-automation-tools`, 순차 공개 예정)로 분리해 관리합니다.
