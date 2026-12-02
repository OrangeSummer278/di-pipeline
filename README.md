# Claude Skills (모두마켓 데이터 분석)

모두마켓 주문·회원 데이터를 분석할 때 쓰는 Claude Code 스킬 모음입니다.

| 스킬 | 하는 일 | 입력 |
|---|---|---|
| `eda-data-structure` | CSV 한 파일의 구조(.info), 숫자형 IQR 이상치 표시와 요약, 날짜형 기간과 월별 건수, 범주형 값별 비율 | CSV 경로 하나 |
| `channel-summary` | 가입 채널별 회원 수와 평균 구매(가입자당·구매자당) | 데이터 폴더, 선택으로 월(YYYY-MM) |
| `cohort-repurchase` | 첫 구매 월 코호트별 30일 재구매율, 첫 주문 쿠폰(`campaign_code`) 여부별 비교 | 데이터 폴더 |

## 설치

스킬 폴더를 프로젝트의 `.claude/skills/` 아래에 두면 됩니다.

```bash
git clone https://github.com/<계정>/skills.git
cp -R skills/skills/eda-data-structure .claude/skills/
```

또는 zip으로 받은 뒤 `스킬명/` 폴더 전체를 `.claude/skills/` 아래에 풀면 됩니다. 모든 프로젝트에서 쓰려면 `~/.claude/skills/`에 둡니다.

## 실행

- 명령은 **데이터가 있는 프로젝트 루트**에서 실행합니다. 스크립트 기본 경로(`input/data`, `outputs/eda`)가 상대경로이기 때문입니다.
- 필요한 패키지: `pandas`, `matplotlib` (`pip install pandas matplotlib`)

```bash
python .claude/skills/eda-data-structure/eda_data_structure.py input/data/orders.csv
python .claude/skills/channel-summary/channel_summary.py input/data 2026-09
python .claude/skills/cohort-repurchase/cohort_repurchase.py input/data
```

## 기준

- 고객은 `member_id` 기준입니다. `customer_id`는 주문 시점의 번호라 한 회원이 여러 개 가질 수 있습니다.
- 유효 주문은 ① `status`가 canceled ② 주문번호가 `C`로 시작하는 취소 전표 ③ 취소 전표가 `ref_order_id`로 상쇄한 원 주문을 뺀 주문입니다.
- 원본 CSV는 읽기만 합니다. 결과는 `outputs/` 아래에 저장하고, 이상치는 행을 지우지 않고 표시만 합니다.
