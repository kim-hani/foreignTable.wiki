# 📝 코드 컨벤션 (Code Convention)

Smart Waiting 프로젝트는 **Java 17** 및 **Spring Boot 4.0.1** 환경에서 개발됩니다.
코드의 일관성과 가독성을 위해 아래 규칙을 **엄격히 준수**합니다.

---

## 1. 작명 규칙 (Naming Convention)

### 1.1 기본 원칙

* **문자셋**: 식별자에는 영문, 숫자, 언더스코어(`_`)만 허용합니다.
* **언어**: 변수명, 클래스명 등 모든 식별자는 **영어**를 사용합니다.
* **길이**: 변수명은 의미를 명확히 파악할 수 있도록 **반드시 2글자 이상**으로 설정합니다. (단순 루프 인덱스 `i` 제외)

### 1.2 케이스(Case) 규칙

| 구분 | 규칙 | 예시 (Good) | 예시 (Bad) |
| :--- | :--- | :--- | :--- |
| **패키지** | 소문자 구성 (구분자 없이 연결) | `OneTwo.SmartWaiting.domain.waiting` | `OneTwo.SmartWaiting.Domain.Waiting` |
| **클래스** | **PascalCase** (명사) | `WaitingService` | `waitingService` |
| **메서드** | **camelCase** (동사/전치사로 시작) | `findWaitingById` | `FindWaiting`, `waiting` |
| **변수** | **camelCase** (2글자 이상) | `teamsAhead` | `ta`, `teams_ahead` |
| **상수** | **UPPER_SNAKE_CASE** | `MAX_WAITING_COUNT` | `MaxWaitingCount` |
| **테스트** | 클래스명 뒤에 `Test` 붙임 | `WaitingServiceTest` | `TestWaitingService` |

### 1.3 연속 대문자 제한 (CamelCase 준수)

카멜케이스의 가독성을 해치지 않기 위해, **대문자 직전에는 반드시 소문자**가 와야 합니다.
약어(Abbreviation)라도 예외는 없습니다.

* ✅ `XmlParser`, `HttpConnection`, `FcmService`
* ❌ `XMLParser`, `HTTPConnection`, `FCMService`

---

## 2. 선언 규칙 (Declaration)

### 2.1 제한자(Modifier) 순서

Java 표준 순서를 따릅니다.
> `public` → `protected` → `private` → `abstract` → `static` → `final` → `transient` → `volatile` → `synchronized` → `native` → `strictfp`

### 2.2 변수 및 자료형

* **1라인 1선언**: 하나의 선언문에는 하나의 변수만 선언합니다.
* **배열(Array)**: 대괄호(`[]`)는 반드시 **타입 뒤**에 선언합니다.
    * `String[] args` (✅) / `String args[]` (❌)
* **Long 리터럴**: 숫자 뒤에 대문자 **`L`**을 붙입니다. (소문자 `l`은 숫자 1과 혼동됨)
    * `long count = 100L;` (✅)

### 2.3 어노테이션(Annotation)

* 어노테이션 선언 후에는 반드시 줄바꿈을 합니다.

---

## 3. 형식 및 들여쓰기 (Formatting)

### 3.1 들여쓰기 (Indentation)

* **Tab 문자**를 사용합니다. (Space 사용 금지)
* **1 Tab = 4 Spaces** 크기로 설정합니다.
* 클래스, 메서드, 제어문 등 블록(`{}`)이 중첩될 때마다 1단계씩 들여씁니다.

### 3.2 중괄호 (Braces) - K&R 스타일

* **시작 중괄호(`{`)**: 선언부나 제어문의 **마지막 줄 끝(같은 줄)**에 작성합니다.
* **종료 중괄호(`}`)**: 블록의 내용이 끝난 다음 줄에 작성합니다.
* **연결 키워드**: `else`, `catch`, `finally`, `while`(do-while)은 닫는 중괄호(`}`)와 **같은 줄**에 작성합니다.
* **조건/반복문**: 실행문이 한 줄이라도 **반드시 중괄호**를 사용합니다.

### 3.3 줄바꿈 (Line Breaking)

* 문장이 끝나는 세미콜론(`;`) 뒤에는 반드시 새 줄을 사용합니다.
* 한 줄에는 하나의 문장만 사용합니다.

---

## 4. 프로젝트 특화 규칙 (Project Specific)

### 4.1 Lombok 사용 가이드

* **금지**: `@Data` (Setter 남용 및 equals/hashCode/toString 부작용 방지)
* **권장**: `@Getter`, `@RequiredArgsConstructor`, `@Builder`
* **Entity**: 기본 생성자는 `AccessLevel.PROTECTED`로 제한합니다.
    * `@NoArgsConstructor(access = AccessLevel.PROTECTED)`

### 4.2 레이어 아키텍처 원칙

* **DTO 사용 필수**: Controller는 절대 Entity를 직접 반환하지 않습니다. (Request/Response DTO 사용)
* **비즈니스 로직 금지**: Controller에는 비즈니스 로직을 작성하지 않습니다. Service 계층을 사용합니다.
* **URL 패턴**: `/api/v1/{domain}s` 형식을 사용합니다.

### 4.3 트랜잭션 규칙

* Service 클래스 레벨에 `@Transactional(readOnly = true)`를 선언합니다.
* 데이터 변경이 발생하는 메서드에만 `@Transactional`을 추가 선언합니다.

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)   // 클래스 레벨
public class WaitingService {

    @Transactional                // 쓰기 메서드에만 추가
    public Long registerWaiting(...) { ... }

    public WaitingStatusResponse getWaitingStatus(...) { ... }  // readOnly 상속
}
```

### 4.4 예외 처리 규칙

* 모든 예외는 **`BusinessException(ErrorCode.XXX)`** 형식으로 던집니다.
* `RuntimeException`, `IllegalArgumentException` 직접 사용은 **금지**합니다.
* 새 에러 코드가 필요하면 `ErrorCode` enum에 항목을 추가합니다. **새 예외 클래스는 만들지 않습니다.**
* 에러 코드 접두사 규칙: `C`(공통), `A`(인증), `M`(회원), `S`(가게), `W`(웨이팅), `R`(리뷰), `F`(즐겨찾기) + 3자리 숫자

```java
// ❌ 금지
throw new IllegalArgumentException("Waiting not found");

// ✅ 올바른 방법
throw new BusinessException(ErrorCode.WAITING_NOT_FOUND);
```

### 4.5 Entity 규칙

* 모든 Entity는 **`BaseEntity`를 상속**합니다. (`createdAt`, `updatedAt`, `isDeleted` 포함)
* **물리 삭제(DELETE SQL) 금지** — `softDelete()` 메서드를 호출합니다.
* Entity를 직접 반환하지 않고 DTO로 변환하여 반환합니다.

### 4.6 웨이팅 등록 규칙

* 웨이팅 등록은 **반드시 `WaitingLockFacade`를 경유**합니다.
* Controller에서 `WaitingService.registerWaiting()`을 직접 호출하는 것을 금지합니다.
* 이는 Redisson 분산락으로 동시 등록 시 Race Condition을 방지하기 위함입니다.

### 4.7 SSE 알림 순서 규칙

* 상태 변경 후 SSE 알림을 전송하기 전에 반드시 `waitingRepository.flush()`를 호출합니다.
* DB 반영이 보장된 이후에 알림을 전송하여 클라이언트가 최신 상태를 조회할 수 있게 합니다.

```java
waiting.changeStatus(WaitingStatus.CANCEL);
waitingRepository.flush();        // 반드시 flush 먼저
notificationService.sendToClient(...);
```

---

## 5. 종합 예시 (Code Example)

```java
package OneTwo.SmartWaiting.domain.waiting.service;

import OneTwo.SmartWaiting.common.exception.BusinessException;
import OneTwo.SmartWaiting.common.exception.ErrorCode;
import OneTwo.SmartWaiting.domain.waiting.dto.responseDto.WaitingStatusResponse;
import OneTwo.SmartWaiting.domain.waiting.entity.Waiting;
import OneTwo.SmartWaiting.domain.waiting.enums.WaitingStatus;
import OneTwo.SmartWaiting.domain.waiting.repository.WaitingRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Arrays;

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class WaitingService {

    private final WaitingRepository waitingRepository;

    // 읽기 전용 — 클래스 레벨 readOnly 상속
    public WaitingStatusResponse getWaitingStatus(Long waitingId, String email) {
        Waiting waiting = waitingRepository.findById(waitingId)
                .orElseThrow(() -> new BusinessException(ErrorCode.WAITING_NOT_FOUND));

        if (!waiting.getMember().getEmail().equals(email)) {
            throw new BusinessException(ErrorCode.NOT_YOUR_WAITING);
        }

        long teamsAhead = 0L;
        int expectedWaitMin = 0;

        if (waiting.getStatus() == WaitingStatus.WAITING || waiting.getStatus() == WaitingStatus.CALL) {
            teamsAhead = waitingRepository.countByStoreIdAndStatusInAndTicketTimeLessThan(
                    waiting.getStore().getId(),
                    Arrays.asList(WaitingStatus.WAITING, WaitingStatus.CALL),
                    waiting.getTicketTime()
            );
            expectedWaitMin = (int) (teamsAhead * waiting.getStore().getAverageWaiting());
        }

        int currentRank = (waiting.getStatus() == WaitingStatus.WAITING || waiting.getStatus() == WaitingStatus.CALL)
                ? (int) teamsAhead + 1
                : 0;

        return new WaitingStatusResponse(waiting.getStatus(), currentRank, teamsAhead, expectedWaitMin);
    }

    // 쓰기 메서드 — @Transactional 추가 선언
    @Transactional
    public void cancelWaiting(Long waitingId, String email) {
        Waiting waiting = waitingRepository.findById(waitingId)
                .orElseThrow(() -> new BusinessException(ErrorCode.WAITING_NOT_FOUND));

        waiting.changeStatus(WaitingStatus.CANCEL);

        waitingRepository.flush(); // 상태 변경 DB 반영 후 알림 전송
        // notificationService.closeConnection(waiting.getMember().getId());
    }
}
```
