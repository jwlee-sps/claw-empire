# D-DEV-01: 개발팀 구현 착수표 (P0 요구사항 매핑 및 진단 계획)

## 1. 요구사항-코드 경로 매핑표

| 요구사항 ID | 요구사항 명 | 대상 모듈/엔드포인트 | 관련 파일 경로 (절대경로) |
| :--- | :--- | :--- | :--- |
| **P0-1** | contacts↔ERP 매핑 개선 | - `GET /api/v1/inquiries/company-contacts`<br>- 매핑 로직 및 스키마 | - `/Users/jwlee/Documents/CRM/apps/api/app/api/routes/inquiries.py`<br>- `/Users/jwlee/Documents/CRM/apps/api/app/schemas/inquiry.py` |
| **P0-2** | ERP 실시간 검증 게이트 | - `GET /api/v1/inquiries/suggestions`<br>- ERP 연동 및 폴백 로직 | - `/Users/jwlee/Documents/CRM/apps/api/app/api/routes/inquiries.py` |
| **P0-3** | 출처/신뢰도 라벨 강제 | - 응답 스키마 (`source`, `confidence` 등)<br>- UI 컴포넌트 렌더링 | - `/Users/jwlee/Documents/CRM/apps/api/app/schemas/inquiry.py`<br>- `/Users/jwlee/Documents/CRM/apps/web/components/inquiries-client.tsx` |
| **P0-4** | 운영 KPI 대시보드 | - KPI 데이터 집계 API<br>- 대시보드 UI 컴포넌트 | - `/Users/jwlee/Documents/CRM/apps/api/app/api/routes/inquiries.py`<br>- `/Users/jwlee/Documents/CRM/apps/web/components/inquiries-client.tsx` |

---

## 2. 기준선 커밋 해시 및 영향 파일 목록

- **기준선 커밋 해시 (Workspace):** `79d97eab982e4b5d83c81684224ce4348d4d1b83`
- **영향 파일 목록 (CRM Baseline):**
  1. `/Users/jwlee/Documents/CRM/apps/web/components/inquiries-client.tsx`
  2. `/Users/jwlee/Documents/CRM/apps/api/app/api/routes/inquiries.py`
  3. `/Users/jwlee/Documents/CRM/apps/api/app/schemas/inquiry.py`
  4. `/Users/jwlee/Documents/CRM/apps/api/tests/test_inquiries_api.py`

---

## 3. 48시간 진단 체크리스트 초안

- [ ] **P0-1 진단:** 기존 contacts↔ERP 매핑 로직(v1) 분석 및 실패 케이스(회사명 불일치 등) 샘플링 수집
- [ ] **P0-2 진단:** ERP API 연동 구간의 응답 지연(Latency) 및 타임아웃 발생 빈도 측정 (로그 기반)
- [ ] **P0-3 진단:** 현재 API 응답 데이터 내 출처(source) 및 신뢰도(confidence) 라벨 누락 현황 파악
- [ ] **P0-4 진단:** KPI(정확도, P95 지연, 매핑 커버리지, 오류율, 라벨 부착률) 측정을 위한 기존 로그 데이터 가용성 및 적합성 확인

---

## 4. [협업] 운영팀(K-OPS-01A) 공유 사항: 로그 스키마 공통 키 정의

운영팀 아틀라스님, 로그 베이스라인 채집 시 아래 **공통 키 5종**이 `router.jsonl`, `conversations.jsonl`, `feedback.jsonl`에 존재하는지 검증 부탁드립니다.

**[로그 스키마 공통 키]**
1. `request_id`
2. `timestamp`
3. `latency_ms`
4. `status`
5. `source_type`

---
*오너: 개발팀 아리아 (취합·승인)*
