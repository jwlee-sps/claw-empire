# K-OPS 보완계획 반영서 (Round 2 Closure)

> 오너: 운영팀 아틀라스  
> 작성 시각: 2026-02-24 21:03 KST  
> 기준 브랜치/커밋: `climpire/fe96e92f` / `79d97eab982e4b5d83c81684224ce4348d4d1b83`  
> 기준 문서: `SPS_CRM_LOCAL_IMPLEMENTATION_REQUEST.md` (3.4, 10.1, 12.3, 12.4, 13.1, 14장)

## 1) 목적

- Planned Kickoff 라운드1 미해결 운영 보완 3건을 실행계획으로 확정한다.
- 운영팀 서브태스크 `K-OPS-01~03`를 즉시 수행 가능한 단위로 분해한다.
- 누락된 선행조건(로그 원본/런북 파일)과 후속 액션을 분리해 일정 지연을 통제한다.

## 2) 보완 서브태스크 3건 실행계획

| 보완 ID | 항목 | 실행 내용 | 완료 기준 | 오너 | 목표 시각 (KST) |
|---|---|---|---|---|---|
| OPS-ADD-01 | 24h 로그 베이스라인 착수시점/대상 명시 | 착수시각 고정: `2026-02-24 21:30`. 수집 구간: `2026-02-24 22:00 ~ 2026-02-25 21:59`. 대상 로그: `router.jsonl`, `conversations.jsonl`, `feedback.jsonl`. | `log_baseline.json` 1건 + 로그 샘플 3종 경로 확정 | 운영팀 | 2026-02-24 22:00 |
| OPS-ADD-02 | KPI 모니터링 룰 구체화 | KPI 5개(정확도/P95/오류율/라벨/매핑) 임계값, 측정 주기(일/주), 경보 레벨, 에스컬레이션/SLA 고정 | 모니터링 룰 표 + 알림 규칙서 확정 | 운영팀 | 2026-02-24 22:30 |
| OPS-ADD-03 | 운영 Sign-off/SOP 고정 | 90일/6개월 게이트에 sign-off 필수화(`승인자/승인시각/승인근거`) + 미승인 자동 실패 규칙 적용 | sign-off 템플릿 + 주간/월간 승인 루틴 확정 | 운영팀 | 2026-02-24 23:00 |

## 3) K-OPS-01~03 재기준선 일정 (지연 복구)

`SPS_CRM_LOCAL_IMPLEMENTATION_REQUEST.md`의 D+0 마감(2026-02-24 18:00/20:00)은 현재 시각(2026-02-24 21:03 KST) 기준 경과 상태이므로 아래와 같이 동일일 재기준선으로 복구한다.

| ID | 산출물 | 기존 마감 | 재기준선 마감 | 상태 |
|---|---|---|---|---|
| K-OPS-01 | KPI 모니터링 룰 + 알림 규칙서 | 2026-02-24 18:00 | 2026-02-24 22:30 | 진행중 |
| K-OPS-02 | 롤백 트리거 기준서 | 2026-02-24 20:00 | 2026-02-24 23:00 | 진행중 |
| K-OPS-03 | v2->v1 전환 런북 + 리허설 로그 | 2026-02-25 18:00 | 2026-02-25 18:00 (유지) | 진행중 |

## 4) 선행조건 점검 결과 (2026-02-24 21:03 KST 실측)

| 점검 항목 | 결과 | 영향 | 조치 |
|---|---|---|---|
| `router.jsonl`/`conversations.jsonl`/`feedback.jsonl` 파일 | 워크트리에 없음 | 24h 베이스라인 즉시 채집 불가 | 로그 생성 루트 경로 운영환경 기준으로 확정 요청 (개발/인프라) |
| `artifacts/` 디렉터리 | 없음 | 기준선 산출물 저장 경로 미준비 | `tasks/evidence/ops_baseline_20260224/` 임시 증빙 경로 사용 |
| `docs/runbooks/sps_crm_rollback.md` | 없음 | K-OPS-03 참조 런북 부재 | 본 라운드에서 `tasks/K-OPS-DELIVERABLE.md`에 운영 런북 초안 포함 |

## 5) 즉시 실행 명령 템플릿 (운영 자동화)

```bash
# 1) 증빙 경로 준비
mkdir -p "tasks/evidence/ops_baseline_20260224/raw"

# 2) 운영 로그 루트 확정 후 샘플 복사 (예시: $LOG_ROOT)
cp "$LOG_ROOT/router.jsonl" "tasks/evidence/ops_baseline_20260224/raw/router.jsonl"
cp "$LOG_ROOT/conversations.jsonl" "tasks/evidence/ops_baseline_20260224/raw/conversations.jsonl"
cp "$LOG_ROOT/feedback.jsonl" "tasks/evidence/ops_baseline_20260224/raw/feedback.jsonl"

# 3) 라인수 검증
wc -l "tasks/evidence/ops_baseline_20260224/raw/"*.jsonl
```

## 6) 완료 판정

- [x] 라운드1 운영 보완 3건을 실행계획으로 확정
- [x] K-OPS-01~03 재기준선 마감 시각 확정
- [x] 선행조건 누락 항목과 조치 분리
- [ ] 로그 원본 24h 샘플 실제 채집 (운영환경 경로 확정 후 실행)

