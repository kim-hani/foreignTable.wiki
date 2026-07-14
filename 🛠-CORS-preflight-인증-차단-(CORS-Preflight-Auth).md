# preflight가 인증 필터에 막혀서 채팅 API가 시작도 못 했던 이야기

> Phase 9 · 실시간 채팅(#43) · 관련 PR #53 · [[🛠 트러블슈팅 (Troubleshooting)]]

## 배경

실시간 채팅을 붙이면서 프론트를 따로 띄워서 백엔드 API를 호출하기 시작했다. 프론트는 `localhost:3000`, 백엔드는 `localhost:8080`으로 떠 있었다. 여기서 CORS라는 게 걸린다. 먼저 용어를 정리해보자.

**출처(Origin)** 는 프로토콜 + 주소 + 포트를 묶은 거다. `http://localhost:3000` 이 통째로 하나의 출처다. 포트만 달라도 다른 출처로 친다. 그래서 프론트(`localhost:3000`)랑 백엔드(`localhost:8080`)는 주소는 비슷해 보여도 서로 다른 출처다.

**CORS** 는 브라우저의 보안 규칙이다. 내가 켠 사이트가 마음대로 다른 출처의 서버를 호출하지 못하게 막는다. 안 그러면 악성 사이트가 몰래 남의 API를 찌를 수 있으니까. 그래서 기본적으로 다른 출처로의 요청은 막아두고, 서버가 이 출처는 허용한다고 알려주면 그때 풀어준다. 이 허용 규칙이 CORS다.

**preflight(예비 요청)** 는 브라우저가 다른 출처로 조금 민감한 요청을 보내기 전에, 진짜 요청을 보내도 되는지 서버에 먼저 확인하는 예비 요청이다. `Authorization` 헤더(로그인 토큰)를 달고 가는 요청 같은 게 여기 해당한다. 브라우저는 `OPTIONS`라는 특별한 메서드로, 이 출처에서 이런 헤더를 달고 요청해도 되는지 미리 물어본다. 서버가 허용한다고 답해야 비로소 진짜 요청을 보낸다.

여기서 이 글의 핵심이 되는 포인트가 하나 있다. 이 예비 요청에는 로그인 토큰을 일부러 붙이지 않는다. 아직 본 요청이 아니라 가능 여부만 확인하는 단계라서 그렇다.

## 증상

채팅 프론트에서 로그인해야 쓸 수 있는 API(채팅방 목록 같은 거)를 호출했더니, 요청이 서버에 닿지도 못하고 프론트에서 CORS 에러로 튕겼다.

브라우저 개발자 도구로 보니 진짜 요청은 나가지도 않았고, 그 앞의 예비 요청(OPTIONS)이 401(인증 실패)로 막혀 있었다. 순서를 그려보면 이렇다.

```
[브라우저]
  ① 토큰 달고 요청해도 되는지 먼저 확인   ← preflight (OPTIONS, 토큰 없음)
  ② 서버가 허용하면 → 진짜 요청 (토큰 붙음)
```

①번이 401로 죽으니 ②번은 시작도 못 했다. 브라우저는 예비 요청이 거절당하면 본 요청을 아예 보내지 않기 때문이다. 그래서 정작 토큰은 멀쩡히 갖고 있는데도 API를 한 번도 제대로 호출하지 못하는 상황이 됐다.

## 원인

왜 예비 요청이 401로 막혔는지가 문제였다.

우리 서버엔 JWT 인증 필터가 있다. 요청이 들어오면 토큰이 없는 요청은 통과시키지 않고 401로 막는 문지기 역할이다. 그런데 앞에서 말했듯 preflight에는 토큰이 없다. 그래서 인증 필터가 이걸 그냥 토큰 없는 요청으로 보고 막아버린 거다.

여기서 한 걸음 더 들어가면, 진짜 원인은 CORS 허용 설정을 걸어둔 위치였다. 원래는 `WebConfig`(Spring MVC 쪽 설정)에 CORS를 걸어놨는데, 요청이 서버에서 처리되는 순서가 이렇게 흘러간다.

```
요청 → [보안 필터(문지기)] → [실제 처리 로직(CORS 허용 설정이 여기 있었음)]
```

CORS 허용 설정이 보안 필터보다 뒤쪽에 있었다. 그러니 preflight가 CORS 허용 단계까지 가보지도 못하고, 앞단의 인증 필터에 먼저 걸려서 막혔다. 허용해줄 담당자는 문 안쪽에 있는데 손님이 문턱을 못 넘은 셈이다.

거기다 그 CORS 설정의 허용 메서드 목록도 문제였다. `GET, POST, PUT, DELETE, PATCH`만 적혀 있고, 정작 preflight가 쓰는 `OPTIONS`가 빠져 있었다. 위치를 고쳐도 이게 빠져 있으면 preflight를 허용 못 한다.

## 해결

CORS 허용 처리를 보안 필터 안쪽으로 옮겼다. Spring Security에 `.cors(...)`로 CORS를 통합하면, 인증을 검사하기 전에 preflight를 먼저 처리해준다. 순서가 이렇게 바뀐다.

```
요청 → [보안 필터: preflight면 인증 검사 없이 통과 + CORS 허용 처리] → ...
```

구체적으로 세 가지를 손봤다.

첫째, CORS 설정을 `SecurityConfig`로 옮기고 `.cors()`로 필터 체인에 연결했다. 이제 preflight가 인증 앞단에서 처리된다.

```java
// SecurityConfig.java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("http://localhost:3000", "http://127.0.0.1:3000"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS")); // OPTIONS 추가
    config.setAllowedHeaders(List.of("*"));
    config.setAllowCredentials(true);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    return source;
}

// 필터 체인에 통합
http.cors(cors -> cors.configurationSource(corsConfigurationSource()));
```

둘째, 허용 메서드 목록에 `OPTIONS`를 넣었다. 이래야 preflight 자체가 허용된다.

셋째, 원래 `WebConfig`에 있던 CORS 설정은 지웠다. 두 군데에 CORS가 걸려 있으면 응답에 CORS 헤더가 중복으로 붙어서 브라우저가 또 거부한다. 그래서 한쪽으로 일원화하고, 나중에 실수로 다시 추가하지 않게 주석을 남겨뒀다.

```java
// WebConfig.java — CORS를 여기 다시 두지 않도록 남겨둔 주석
/**
 * CORS 설정은 SecurityConfig의 corsConfigurationSource로 일원화했다
 * (Security 필터 체인에서 preflight까지 처리해야 인증 API가 브라우저에서 막히지 않기 때문).
 * 여기에 addCorsMappings를 다시 두면 CORS 헤더가 이중으로 붙으니 추가하지 말 것.
 */
```

이렇게 바꾸고 나니 preflight가 정상적으로 허용을 받고, 뒤이어 토큰이 붙은 진짜 요청도 문제없이 들어왔다.

이왕 손보는 김에 `localhost`랑 `127.0.0.1`을 둘 다 허용 출처에 넣었다. 같은 내 컴퓨터를 가리키는데도 브라우저나 환경에 따라 어떤 쪽으로 접속하느냐가 갈려서, 한쪽만 넣어두면 다른 쪽으로 들어올 때 또 CORS에 막힌다.

## 남는 이야기

CORS 문제는 에러 메시지만 보면 프론트 잘못 같지만, 실제로는 백엔드에서 요청이 처리되는 순서 문제인 경우가 많다는 걸 이때 알았다. 특히 인증 필터를 쓰는 프로젝트라면 CORS를 어디에 걸었는지가 중요하다. MVC 레벨에 걸면 인증 필터 뒤라서 preflight가 인증에 먼저 막히고, Security 레벨(`.cors()`)에 걸어야 인증 앞에서 처리된다.

디버깅할 때도, 실패한 진짜 요청만 붙잡고 보면 원인이 안 보인다. 그 앞에 조용히 먼저 나갔다 막힌 preflight(OPTIONS)를 봐야 진짜 원인이 보인다.

## 참고

- PR #53, 이슈 #52
- `src/main/java/OneTwo/SmartWaiting/config/SecurityConfig.java` — `corsConfigurationSource`, `.cors(...)`
- `src/main/java/OneTwo/SmartWaiting/config/WebConfig.java` — CORS 제거(일원화)
- 이어지는 글: [[🛠 WebSocket 핸드셰이크 인증 (WebSocket Handshake Auth)]] — 같은 커밋에서 `/ws/**`를 permitAll로 열어둔 이유
