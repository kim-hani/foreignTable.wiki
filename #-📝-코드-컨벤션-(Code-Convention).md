# 📝 코드 컨벤션 (Code Convention)

Smart Waiting 프로젝트는 **Java 17** 및 **Spring Boot 3.x** 환경에서 개발됩니다.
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
| **패키지** | 소문자 구성 (구분자 없이 연결) | `com.flab.tabling` | `com.Flab.Tabling` |
| **클래스** | **PascalCase** (명사) | `MemberService` | `memberService` |
| **메서드** | **camelCase** (동사/전치사로 시작) | `findMemberById` | `FindMember`, `member` |
| **변수** | **camelCase** (2글자 이상) | `userName` | `un`, `u_name` |
| **상수** | **UPPER_SNAKE_CASE** | `MAX_LOGIN_TRY` | `MaxLoginTry` |
| **테스트** | 클래스명 뒤에 `Test` 붙임 | `OrderServiceTest` | `TestOrderService` |

### 1.3 연속 대문자 제한 (CamelCase 준수)
카멜케이스의 가독성을 해치지 않기 위해, **대문자 직전에는 반드시 소문자**가 와야 합니다.
약어(Abbreviation)라도 예외는 없습니다.

* **Good**: `XmlParser`, `HttpConnection`, `JsonProcessing`
* **Bad**: `XMLParser`, `HTTPConnection`, `JSONProcessing`

---

## 2. 선언 규칙 (Declaration)

### 2.1 제한자(Modifier) 순서
Java 표준 순서를 따릅니다.
> `public` -> `protected` -> `private` -> `abstract` -> `static` -> `final` -> `transient` -> `volatile` -> `synchronized` -> `native` -> `strictfp`

### 2.2 변수 및 자료형
* **1라인 1선언**: 하나의 선언문에는 하나의 변수만 선언합니다.
* **배열(Array)**: 대괄호(`[]`)는 반드시 **타입 뒤**에 선언합니다.
    * `String[] args` (O)
    * `String args[]` (X)
* **Long 리터럴**: 숫자 뒤에 대문자 **`L`**을 붙입니다. (소문자 `l`은 숫자 1과 혼동됨)
    * `long count = 100L;` (O)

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
    * *예외: 내용이 아예 없는 빈 블록은 한 줄에 쓰고 닫는 것을 허용합니다.* (`{ }`)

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

### 4.2 아키텍처 원칙 (Hexagonal)
* **DTO 사용 필수**: Controller는 절대 Entity를 직접 반환하지 않습니다. (Request/Response DTO 사용)
* **기술 격리**: Service 계층은 Web(Controller)이나 Persistence(JPA) 기술에 의존하지 않도록 주의합니다.

---

## 5. 종합 예시 (Code Example)

위의 모든 규칙이 적용된 예시 코드입니다.

```java
package com.flab.tabling.member.service; // 패키지 소문자

import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor // 어노테이션 후 줄바꿈
public class MemberService { // 클래스: PascalCase

    // 상수: 대문자_언더스코어, static final 순서
    private static final long MAX_LOGIN_TRY_COUNT = 5L; // long형은 'L'

    private final MemberRepository memberRepository;

    // 메서드: camelCase, 동사 시작
    @Transactional
    public MemberResponseDto login(String userEmail, String password) { // 변수: 2글자 이상
        
        // 배열 선언 예시: 타입 뒤에 대괄호
        String[] loginHistory = new String[10];

        Member member = memberRepository.findByEmail(userEmail)
            .orElseThrow(() -> new IllegalArgumentException("User not found"));

        // 제어문 중괄호(K&R 스타일)
        if (!member.matchPassword(password)) { // 시작 중괄호는 같은 줄
            throw new IllegalArgumentException("Password mismatch");
        } else { // 닫는 중괄호와 else는 같은 줄
            member.updateLastLoginTime();
        }

        return MemberResponseDto.from(member);
    }
    
    // 내용이 없는 블록 예외 허용
    public void doNothing() { } 
}