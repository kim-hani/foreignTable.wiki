# 리뷰 요약에 쓰던 Gemini 키를 임베딩에도 쓰려다 project-id를 달라고 터진 이야기

> Phase 9 · RAG 고도화(#42) · 관련 PR #51 · [[🛠 트러블슈팅 (Troubleshooting)]]

## 배경

이 프로젝트는 RAG를 붙이기 전부터 Gemini를 쓰고 있었다. 리뷰가 50개 넘게 쌓인 가게는 리뷰들을 모아서 맛/분위기/서비스 3줄로 요약해주는 기능이 있는데, 이 요약을 Gemini한테 시키고 있었다. 여기 쓰는 모델이 채팅 모델(`gemini-2.5-flash`)이다. 글을 넣으면 글로 답해주는, 우리가 흔히 아는 그 챗봇 모델.

이걸 쓰려고 설정 파일(application.yml)에 Gemini API 키를 하나 넣어뒀었다. Google에서 발급받은 키 한 줄(`GEMINI_API_KEY`)이고, 이걸 넣으니 리뷰 요약이 잘 돌아갔다.

```yaml
spring:
  ai:
    google:
      genai:
        api-key: ${GEMINI_API_KEY}     # 리뷰 요약(채팅)용으로 넣어둔 키
        chat:
          options:
            model: gemini-2.5-flash
```

여기서 잠깐 용어 하나. Spring AI라는 라이브러리를 쓰고 있는데, 이게 Gemini든 OpenAI든 여러 AI를 비슷한 방식으로 갖다 쓸 수 있게 감싸주는 도구다. 위 설정도 Spring AI가 읽어서 "아 Google Gemini를 이 키로 쓰겠구나" 하고 알아서 연결해준다.

그러다 RAG(#42)를 붙였다. RAG를 하려면 매뉴얼 글을 숫자 배열(임베딩)로 바꿔주는 **임베딩 모델**이 따로 필요하다. 채팅 모델이 글로 답하는 모델이라면, 임베딩 모델은 글을 벡터로 바꿔주는 다른 종류의 모델이다. 그런데 이 임베딩 모델도 마침 Gemini가 제공한다(`text-embedding-004`). 그래서 나는 자연스럽게 생각했다. "키는 이미 위에 넣어놨고 리뷰 요약도 잘 되니까, 임베딩 모델만 하나 추가하면 그 키를 그대로 쓰겠지."

## 증상

그 생각으로 임베딩 설정만 딱 추가했다. 키는 이미 최상위에 있으니 모델 이름만 적으면 될 줄 알았다.

```yaml
spring:
  ai:
    google:
      genai:
        api-key: ${GEMINI_API_KEY}
        chat:
          options:
            model: gemini-2.5-flash
        embedding:                      # 임베딩만 추가하면 위 키를 쓰겠지?
          text:
            model: text-embedding-004
```

그런데 앱을 띄우니까 임베딩 쪽에서 에러가 났다. 그것도 키가 없다는 얘기가 아니라, **project-id(구글 클라우드 프로젝트 ID)를 내놓으라**는 엉뚱한 에러였다. 나는 project-id 같은 건 설정한 적도 없고, 애초에 API 키 하나로 쓰고 있었는데 갑자기 웬 클라우드 프로젝트 ID를 달라고 하니 한참 헤맸다. 리뷰 요약(채팅)은 같은 키로 멀쩡히 잘 되는데 임베딩만 이러니 더 이상했다.

## 원인

파보고 나서 안 건, Gemini를 쓰는 길이 사실 두 갈래라는 거였다.

1. **API 키 방식**: Google AI Studio에서 발급한 API 키 한 줄로 쓰는 방식. 개인/소규모에 간단하다. 우리가 리뷰 요약에 쓰던 게 이거다.
2. **Vertex AI 방식**: 구글 클라우드(GCP) 위에서 쓰는 방식. 이건 API 키가 아니라 GCP 프로젝트(project-id)랑 인증으로 붙는다.

Spring AI는 설정을 보고 "얘가 둘 중 어느 방식으로 쓰려는 거지?"를 판단하는데, **그 판단을 채팅이랑 임베딩이 각자 따로 한다.** 그리고 판단 기준이 "그 연결에 api-key가 있느냐"였다.

문제가 여기서 생겼다. 최상위에 적어둔 `api-key`는 채팅 연결이 읽어가는 거였고, 임베딩 연결은 **그 최상위 키를 물려받지 않았다.** 임베딩 입장에선 자기한테 api-key가 안 보이니까 "아 이건 API 키 방식이 아니라 Vertex AI 방식이구나" 하고 넘겨짚었고, 그래서 project-id를 달라고 한 거였다.

그러니까 project-id 에러는 사실 "임베딩에 키가 상속이 안 됐다"는 말이 엉뚱한 얼굴로 나온 거였다. 표면에 뜬 에러 메시지랑 진짜 원인이 달라서 헷갈렸던 거고.

## 해결

허무할 만큼 간단했다. 임베딩 밑에도 api-key를 똑같이 한 줄 명시적으로 박아줬다.

```yaml
spring:
  ai:
    google:
      genai:
        api-key: ${GEMINI_API_KEY}      # 채팅(리뷰 요약)이 읽음
        chat:
          options:
            model: gemini-2.5-flash
        embedding:
          api-key: ${GEMINI_API_KEY}    # ← 임베딩은 이걸 따로 읽는다. 없으면 Vertex 모드로 오인
          text:
            model: text-embedding-004
            task-type: RETRIEVAL_DOCUMENT
```

같은 `GEMINI_API_KEY`를 가리키는 같은 값인데, 위치를 embedding 밑에 한 번 더 적어준 것뿐이다. 이러니까 임베딩도 "아 API 키 방식이구나" 하고 제대로 붙어서 project-id 타령이 사라졌다.

## 남는 이야기

"설정 위쪽에 한 번 넣으면 아래가 다 물려받겠지"라는 게 늘 맞는 건 아니라는 걸 이때 배웠다. 특히 채팅이랑 임베딩처럼 연결을 각자 따로 맺는 경우엔, 인증도 각자 챙겨줘야 한다.

에러 메시지를 곧이곧대로 믿고 파면 헤맬 수 있다는 것도. "project-id가 없다"는 메시지만 보고 GCP 프로젝트를 만들어야 하나 고민했는데, 진짜 원인은 그냥 키 한 줄을 상속 못 받은 거였다. 에러가 가리키는 곳(project-id)이 아니라, 왜 그 방식으로 가려고 했는지(키가 없어서 Vertex로 오인)를 거슬러 올라가니까 풀렸다.

## 참고

- PR #51, 이슈 #50
- `src/main/resources/application.yml` — `spring.ai.google.genai.embedding.api-key`
- 리뷰 요약(채팅) 쪽은 [docs/05-review-ai.md](https://github.com/kim-hani/foreignTable/blob/main/docs/05-review-ai.md) 참고
