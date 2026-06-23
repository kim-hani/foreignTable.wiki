# 💾 커밋 컨벤션 (Commit Convention)

Git 커밋 메시지의 일관성을 위해 아래 규칙을 **반드시 준수**합니다.

---

## 1. 커밋 메시지 형식

```
{branch-name}: {Summary in English}

- {Detail 1}
- {Detail 2}
- {Detail 3}
```

---

## 2. 규칙 상세

### 2.1 첫 줄 (제목)

* 형식: `브랜치명: 영어 요약`
* **50자 이내**로 작성합니다.
* 브랜치명은 슬래시 포함 **전체 이름**을 사용합니다.
  * ✅ `feat/OAuth`, `fix/waiting-lock`
* 요약은 **동사 원형으로 시작**합니다. (Add, Fix, Implement, Remove, Update 등)
* 첫 글자는 **대문자**로 시작합니다.
* 마침표(`.`)는 붙이지 않습니다.

### 2.2 상세 항목 (본문)

* 제목 다음 **빈 줄 하나**를 두고 작성합니다.
* 변경 이유와 내용을 bullet(`-`)로 나열합니다.
* 각 항목은 **동사 원형**으로 시작합니다.
* **무엇을 했는지**보다 **왜 했는지**를 위주로 작성합니다.

---

## 3. 작성 예시

```
feat/OAuth: Add Kakao and Naver OAuth2 social login support

- Add kakao/naver registration and provider config in application.yml
- Implement provider-based branching in CustomOAuth2UserService
- Normalize attributes map so OAuth2SuccessHandler requires no changes
- Store provider field (kakao/naver) on Member entity creation
```

```
fix/waiting-lock: Fix race condition in concurrent waiting registration

- Apply Redisson distributed lock via WaitingLockFacade
- Set tryLock timeout to 10s, lock hold time to 5s
- Remove direct WaitingService call from controller
```

```
feat/waitingStatus: Add real-time waiting status polling endpoint

- Add WaitingStatusResponse DTO with status, currentRank, teamsAhead, expectedWaitMin
- Implement getWaitingStatus() in WaitingService with ownership validation
- Add GET /api/v1/waitings/{waitingId}/status endpoint to WaitingController
- Add 7 unit tests covering all status branches and error cases
```

---

## 4. 커밋 단위 원칙

* **하나의 커밋 = 하나의 논리적 변경**
* 기능 구현, 테스트 추가, 문서 수정은 **별도 커밋**으로 나눕니다.
* 컴파일 오류나 테스트 실패 상태로 커밋하지 않습니다.
