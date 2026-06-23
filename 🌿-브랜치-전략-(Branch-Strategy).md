# 🌿 브랜치 전략 (Branch Strategy)

기능 단위의 개발을 지향하며, 브랜치명은 소문자와 슬래시(`/`)를 사용하여 계층적으로 관리합니다.

---

## 1. 명명 규칙 (Naming Convention)

`{Prefix}/{Description}`

* **구분자**: `/` (슬래시)
* **설명**: 영문 소문자 사용, 단어 사이는 `-` (하이픈)으로 연결

---

## 2. Prefix (접두어) 상세

| Prefix | 설명 (Description) | 예시 |
| :--- | :--- | :--- |
| **feat** | 새로운 기능 추가 | `feat/login`, `feat/waiting-queue` |
| **fix** | 버그 수정 | `fix/jwt-token-error` |
| **refactor** | 코드 리팩토링 (기능 변경 없음) | `refactor/member-service` |
| **docs** | 문서 수정 | `docs/readme-update` |
| **style** | 코드 포맷팅, 세미콜론 누락 등 | `style/format-correction` |
| **test** | 테스트 코드 추가 및 수정 | `test/waiting-service-test` |
| **chore** | 빌드 설정, 패키지 매니저 설정 등 | `chore/gradle-update` |
| **infra** | 인프라 설정 (Docker, CI/CD) | `infra/docker-compose` |

---

## 3. 작업 흐름

1. `main` 브랜치에서 최신 내용을 `pull` 받습니다.
2. 위 규칙에 따라 새로운 브랜치를 생성합니다. (`git checkout -b feat/login`)
3. 작업 완료 후 원격 저장소로 `push` 하고 Pull Request를 생성합니다.
4. PR이 `main`에 머지된 후 작업 브랜치를 삭제합니다.

---

## 4. 브랜치 보호 규칙

* `main` 브랜치에 **직접 push는 금지**합니다.
* 모든 변경 사항은 **Pull Request를 통해** `main`에 병합합니다.
* PR 머지 전 **GitHub Issue와 연결**하여 변경 목적을 명확히 합니다.

---

## 5. 머지 전략

* **Squash and Merge** 또는 **Merge Commit** 방식을 사용합니다.
* 작업 브랜치의 커밋 히스토리는 PR 단위로 정리합니다.
* 머지 후 작업 브랜치는 **즉시 삭제**합니다.
