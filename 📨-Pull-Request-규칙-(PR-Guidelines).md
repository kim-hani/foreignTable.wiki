# 📨 Pull Request 규칙 (PR Guidelines)

모든 변경 사항은 Pull Request를 통해 `main` 브랜치에 병합합니다.

---

## 1. PR 생성 전 체크리스트

* [ ] 연관 GitHub Issue가 생성되어 있는가?
* [ ] 브랜치명이 [[🌿 브랜치 전략 (Branch Strategy)]] 규칙을 따르는가?
* [ ] 로컬에서 `./gradlew test`를 실행하여 전체 테스트가 통과하는가?
* [ ] 새로운 기능에 대한 단위 테스트가 작성되었는가?
* [ ] 변경된 API가 있다면 Swagger(`/swagger-ui.html`)에서 정상 동작을 확인하였는가?

---

## 2. PR 본문 형식

```
{영어 제목 — 한 줄 요약}
{PR 목적과 영향을 설명하는 한 문단 (영어)}

### Changes
- {Change 1}
- {Change 2}
- {Change 3}

### Notes
- {Note 1}
- {Note 2}

---

{한국어 제목 — 한 줄 요약}
{PR 목적과 영향을 설명하는 한 문단 (한국어)}

### 주요 변경 사항
- {변경 사항 1}
- {변경 사항 2}
- {변경 사항 3}

### 비고
- {비고 1}
- {비고 2}
```

---

## 3. PR 제목 규칙

* 50~70자 이내
* 영어 동사 원형으로 시작 (Add, Fix, Implement, Remove, Update 등)
* 구현 내용이 명확하게 드러나도록 작성
* ✅ `Add real-time waiting status polling endpoint`
* ❌ `Update code`, `Fix bug`

---

## 4. 작성 예시

```
Add real-time waiting status polling endpoint
This PR introduces a lightweight GET endpoint that returns the current
waiting status, queue rank, teams ahead, and estimated wait time for
a specific waiting entry. Designed for 30-second client polling.

### Changes
- Add WaitingStatusResponse DTO (status, currentRank, teamsAhead, expectedWaitMin)
- Implement WaitingService.getWaitingStatus() with ownership validation
- Add GET /api/v1/waitings/{waitingId}/status to WaitingController
- Add 7 unit tests covering WAITING, CALL, SEATED, CANCEL, NOSHOW and error cases

### Notes
- Reuses existing countByStoreIdAndStatusInAndTicketTimeLessThan query
- No SecurityConfig changes needed; covered by anyRequest().authenticated()
- Returns rank=0 for terminal statuses (SEATED, CANCEL, NOSHOW)

---

웨이팅 현황 실시간 단건 조회 엔드포인트 추가
클라이언트가 30초 주기로 폴링하여 현재 웨이팅 순번, 앞팀 수,
예상 대기시간을 실시간으로 확인할 수 있는 단건 조회 엔드포인트를 추가합니다.

### 주요 변경 사항
- WaitingStatusResponse DTO 신규 생성 (status, currentRank, teamsAhead, expectedWaitMin)
- WaitingService.getWaitingStatus() 구현 (본인 확인 포함)
- WaitingController에 GET /api/v1/waitings/{waitingId}/status 엔드포인트 추가
- 7개 단위 테스트 추가 (WAITING/CALL/SEATED/CANCEL/NOSHOW 성공 + W001/W004 실패)

### 비고
- 기존 countByStoreIdAndStatusInAndTicketTimeLessThan 쿼리 재사용, 추가 쿼리 없음
- 종료 상태(SEATED, CANCEL, NOSHOW)에서는 순번 0 반환
```

---

## 5. Issue 연결

* PR 본문 또는 커밋 메시지에 `Closes #이슈번호` 를 포함하여 머지 시 이슈가 자동으로 닫히도록 합니다.
* 예: `Closes #36`

---

## 6. 머지 규칙

* 작업자 본인이 직접 머지합니다.
* 머지 후 **작업 브랜치는 즉시 삭제**합니다. (로컬 및 원격 모두)
