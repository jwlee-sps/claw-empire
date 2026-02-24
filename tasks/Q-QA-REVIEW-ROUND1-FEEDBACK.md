# 품질관리팀 검토보완 피드백 — Review 라운드 1

> 오너: 품질관리팀 린트 (Senior QA)
> 작성일: 2026-02-24
> 기준 문서: `SPS_CRM_LOCAL_IMPLEMENTATION_REQUEST.md` v2.1
> 참조 산출물: `Q-QA-DELIVERABLE.md`, `Q-QA-01_QA_Gate_Draft.md`, `D-DEV-01_Implementation_Plan.md`, `K-OPS-DELIVERABLE.md`
> 상태: 검토보완 완료 → 기획팀 통합 디스패치 대기

---

## 0. 검토 범위

세이지 요청 기준으로 아래 4개 영역을 품질관리팀 관점에서 검토했다.

| 검토 대상 | 의뢰서 섹션 | 연관 서브태스크 |
|:----------|:-----------|:-------------|
| K-QA 서브태스크 | 14장 (K-QA-01~03) | Q-QA-01_QA_Gate_Draft.md |
| 기준선 고정 | 3.4~3.5장 | 테스트 베이스라인 (품질팀 오너) |
| 품질 게이트 | 10장 | GATE-01~11 판정 체계 |
| 롤아웃/롤백 | 12장 | QA 롤백 검증 절차 |

---

## 1. K-QA 서브태스크 보완 사항 (섹션 14)

### 1.1 K-QA-01: KPI 게이트 자동검증 잡 — 보완 3건

| # | 보완 항목 | 현재 상태 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:---------|:-------------|:--------|
| B-01 | 자동검증 실행 증적 템플릿 누락 | 의뢰서에 실행 명령만 명시, 증적 포맷 미정의 | 자동검증 잡 실행 시 아래 증적 파일을 `artifacts/qa/gate_runs/<YYYYMMDD>/`에 자동 생성하도록 명세 추가 필요: `gate_result.json`(`gate_id`, `status:pass/fail`, `measured_value`, `threshold`, `run_at`, `data_window`) | CRITICAL |
| B-02 | 일일 리포트 수신자/배포 채널 미지정 | 템플릿만 언급, 배포 경로 없음 | 일일 리포트는 `#sps-crm-qa` 채널(또는 지정 메일링리스트)로 자동 배포하고, `artifacts/qa/daily_reports/<YYYY-MM-DD>.md`에 아카이빙 | HIGH |
| B-03 | 실패 시 자동 알림 연동 미명세 | KPI 실패 → 배포 보류만 명시, 알림 흐름 없음 | 게이트 실패 시 운영팀 K-OPS-01 에스컬레이션 경로(12.4)와 자동 연동하는 webhook/알림 트리거 명세 추가 | HIGH |

### 1.2 K-QA-02: 매핑 회귀 테스트팩 — 보완 2건

| # | 보완 항목 | 현재 상태 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:---------|:-------------|:--------|
| B-04 | 테스트팩 버전 관리 규칙 미명세 | 정상 200/실패 50 건수만 명시 | `qa/datasets/` 하위에 `version.json`(`dataset_version`, `created_at`, `sample_count_pass`, `sample_count_fail`, `hash_sha256`)을 동봉하여 버전 추적 강제. 테스트팩 변경 시 반드시 버전 증가 + 변경 사유 기록 | HIGH |
| B-05 | 테스트팩 검수 절차 미명세 | 데이터셋 내용 검증 루틴 없음 | 매핑 테스트팩 최초 고정 및 갱신 시 QA 담당자가 `label_owner`, `label_time`, `label_version` 3필드를 전수 확인하고 검수 로그(`qa/datasets/review_log.json`)를 남기는 절차 추가 | HIGH |

### 1.3 K-QA-03: 롤백 트리거 체크리스트 — 보완 1건

| # | 보완 항목 | 현재 상태 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:---------|:-------------|:--------|
| B-06 | QA 독립 롤백 검증 절차 미분리 | 운영팀 K-OPS-02 트리거 기준만 참조, QA 고유 검증 없음 | 롤백 실행 후 QA가 독립적으로 수행하는 사후 검증 체크리스트 명세: ① API 계약 회귀(TC-P03-04/05) ② 기존 매핑 보존(TC-P01-02) ③ KPI 5종 재측정(GATE-01~05) ④ 검증 결과를 `artifacts/qa/rollback_verify/<YYYYMMDD>.json`에 기록 | CRITICAL |

---

## 2. 기준선 고정 보완 사항 (섹션 3.4~3.5)

### 2.1 테스트 베이스라인 (품질팀 오너) — 보완 3건

| # | 보완 항목 | 현재 상태 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:---------|:-------------|:--------|
| B-07 | `test_baseline.json` 최소 유효 테스트 건수 미정의 | `passed/failed/duration_sec` 필드만 명시 | 최소 유효 테스트 건수 하한선 추가: 단위 테스트 ≥ 20건, 통합 테스트 ≥ 5건, 합계 ≥ 25건. 하한 미달 시 기준선 미완료 판정 | HIGH |
| B-08 | 테스트 베이스라인 재측정 트리거 미명세 | 최초 1회만 암시 | 다음 상황에서 재측정 강제: ① P0 구현 완료 시점 ② 롤백 실행 후 ③ 테스트 코드 변경 시. 재측정 결과는 동일 경로에 타임스탬프 버전으로 누적 | HIGH |
| B-09 | 기준선 4종 교차검증 규칙 미명시 | 각 파일 독립 생성만 명시 | 기준선 4종(`baseline_commit.json`, `openapi_snapshot.json`, `test_baseline.json`, `log_baseline.json`) 간 `captured_at` 시간차가 24h 이내여야 유효 판정. 시간차 초과 시 전체 재수집 강제 | CRITICAL |

---

## 3. 품질 게이트 보완 사항 (섹션 10)

### 3.1 Go/No-Go 판정 근거 명세 — 보완 3건 (호크 승인 보류 해소 핵심)

| # | 보완 항목 | 현재 상태 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:---------|:-------------|:--------|
| B-10 | Go/No-Go 판정서 포맷 미정의 | 통과/실패 규칙만 명시, 판정 산출물 포맷 없음 | **배포 Go/No-Go 판정서** 필수 포맷 추가: `gate_decision.json` 파일에 `decision:go/nogo`, `gates[]`(각 gate별 `gate_id`, `measured`, `threshold`, `status`), `blockers[]`, `rca_refs[]`, `decided_by`, `decided_at` 필드 강제. 경로: `artifacts/qa/gate_decisions/<YYYYMMDD>/gate_decision.json` | CRITICAL |
| B-11 | 회귀 테스트 자동화 실행 증적 요구사항 미명세 | CI 파이프라인 단계만 나열 | 10.4 CI 파이프라인 각 단계에서 생성해야 하는 증적 파일 명세 추가: ① `api_contract_result.json` (성공/실패 건수, 실패 TC 목록) ② `mapping_regression_result.json` (커버리지 수치, 훼손 건수, 실패 TC ID) ③ `erp_gate_result.json` (시나리오별 pass/fail, 오류율) ④ `kpi_gate_result.json` (5종 KPI 측정값 + 통과 여부). 모든 증적은 `artifacts/qa/ci_runs/<run_id>/`에 저장 | CRITICAL |
| B-12 | 결함 재현 링크 규칙 미명세 | 결함 발견 시 후속 절차 없음 | CI/수동 테스트에서 결함 발견 시 `defect_log.json`에 `defect_id`, `tc_id`, `severity`, `reproduction_steps`, `evidence_path`, `status:open/resolved`, `assigned_to`, `created_at` 기록 강제. 경로: `artifacts/qa/defects/defect_log.json` | CRITICAL |

### 3.2 고정 검증 데이터셋 보완 — 보완 1건

| # | 보완 항목 | 현재 상태 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:---------|:-------------|:--------|
| B-13 | 검증 데이터셋 무결성 검증 미명세 | 데이터셋 파일 경로만 고정 | `qa/datasets/` 하위 모든 고정 데이터셋에 SHA-256 해시를 `qa/datasets/checksums.json`에 기록. CI 실행 시 해시 불일치 → 즉시 `failed` 처리하여 데이터셋 변조/실수 방지 | HIGH |

---

## 4. 롤아웃/롤백 보완 사항 (섹션 12)

### 4.1 QA 관점 롤백 검증 보완 — 보완 3건

| # | 보완 항목 | 현재 상태 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:---------|:-------------|:--------|
| B-14 | 롤백 리허설 QA 판정 기준 미명세 | GATE-10 "1회 통과"만 명시, 판정 세부 없음 | 롤백 리허설 QA 통과 기준 추가: ① v1 상태 diff 0건 ② API 회귀 테스트 전수 통과 ③ 기존 매핑 115건 보존 확인 ④ KPI 5종 v1 수준 복원 확인. 4개 중 1개라도 실패 시 GATE-10 미통과 | CRITICAL |
| B-15 | 롤백 후 KPI 비교표 포맷 미정의 | "비교표" 언급만 존재 | `rollback_kpi_comparison.json`: `pre_rollback`/`post_rollback` 각각에 KPI 5종 측정값 + `delta` + `acceptable:boolean` 필드. `acceptable` 판정 기준: 모든 KPI가 기준선(v1) 대비 ±5% 이내 | HIGH |
| B-16 | 롤아웃 12.1 "변경 후" 단계에서 QA 교차 확인 절차 미세분화 | "품질관리팀 + 운영팀 교차 확인"만 명시 | QA 교차 확인 시 필수 점검 항목 명세: ① KPI 게이트 판정서(B-10) 확인 ② CI 증적 4종(B-11) 완비 확인 ③ 결함 로그(B-12) open 건수 = 0 확인 ④ 롤백 리허설(GATE-10) 통과 확인. 4개 항목 체크리스트를 `artifacts/qa/release_checklist/<YYYYMMDD>.md`에 기록 | CRITICAL |

---

## 5. 타 부서 피드백 연관 보완

### 5.1 인프라보안팀(볼트S) 조건부 승인 연계 — 보완 1건

| # | 보완 항목 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:-------------|:--------|
| B-17 | CI/CD 보안 게이트 증적을 QA 판정에 포함 | 10.4 CI 파이프라인에 보안 게이트 단계 추가: SAST 스캔 결과 + 이미지 취약점 스캔 결과를 `artifacts/qa/ci_runs/<run_id>/security_scan_result.json`에 저장. CRITICAL/HIGH 취약점 0건이 QA Go/No-Go 판정의 필수 조건으로 포함 | HIGH |

### 5.2 운영팀(아틀라스) 조건부 승인 연계 — 보완 1건

| # | 보완 항목 | 요청 수정 내용 | 우선순위 |
|:--|:---------|:-------------|:--------|
| B-18 | 로그 베이스라인 최소 유효 건수 | 3.4 로그 베이스라인의 `log_baseline.json`에 `min_valid_count` 필드 추가: 각 로그 파일(`router.jsonl`, `conversations.jsonl`, `feedback.jsonl`)의 24h 최소 유효 건수 하한선 명시 필요 (QA 제안: 각 파일 ≥ 50건, 합계 ≥ 200건). 하한 미달 시 "표본 부족" 판정으로 기준선 미완료 | HIGH |

---

## 6. 보완 항목 요약 (우선순위별)

| 우선순위 | 건수 | 항목 번호 |
|:--------|:-----|:---------|
| CRITICAL | 8건 | B-01, B-06, B-09, B-10, B-11, B-12, B-14, B-16 |
| HIGH | 10건 | B-02, B-03, B-04, B-05, B-07, B-08, B-13, B-15, B-17, B-18 |
| **합계** | **18건** | |

### 호크 팀장 승인 보류 해소 매핑

| 호크 승인 조건 | 해소 보완 항목 |
|:-------------|:-------------|
| 회귀 테스트 자동화 실행 증적 (성공/실패 로그) | B-01, B-11 |
| 커버리지 증적 | B-04, B-11 (mapping_regression_result.json) |
| 결함 재현 링크 | B-12 (defect_log.json) |
| 10장 품질 게이트 Go/No-Go 판정 근거 | B-10 (gate_decision.json) |

> 위 4건(B-01, B-10, B-11, B-12)이 의뢰서 본문에 반영되면, 호크 팀장 재검토 조건이 충족된다.

---

## 7. 품질관리팀 최종 판단

**조건부 승인** — 위 18건 보완 사항 중 CRITICAL 8건이 의뢰서 본문 및 tasks 산출물에 반영되는 것을 전제로 승인한다.

반영 확인 방법:
1. 의뢰서 v2.2(또는 차기 버전)에 B-01, B-06, B-09, B-10, B-11, B-12, B-14, B-16 명세가 추가된 것을 확인
2. HIGH 10건은 경고 수준으로 차기 라운드에서 반영 가능하나, B-17(보안 게이트)은 인프라보안팀 조건부 승인 해소를 위해 가급적 이번 라운드에서 반영 권고

---

*문서 끝 — 품질관리팀 린트 작성, 기획팀 통합 디스패치 대기*
