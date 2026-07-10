# PostGIS랑 pgvector를 한 DB에 같이 얹느라 도커 이미지를 직접 구웠던 이야기

> Phase 9 · RAG 고도화(#42) · 관련 PR #51 · [[🛠 트러블슈팅 (Troubleshooting)]]

## 배경

먼저 이 프로젝트가 DB를 어떻게 띄우는지부터. 개발할 때 내 노트북에 PostgreSQL을 직접 설치하는 대신, 도커(Docker)로 띄워서 쓰고 있었다. 도커를 아주 짧게 설명하면, 프로그램을 실행에 필요한 환경까지 통째로 싸서 어디서든 똑같이 돌리는 도구다. 여기서 두 단어만 알면 된다.

- **이미지(image)**: 프로그램이랑 필요한 것들을 다 담아 구워둔 틀. "PostgreSQL 15가 깔려있는 상태"를 그대로 찍어낸 붕어빵 틀이라고 보면 된다.
- **컨테이너(container)**: 그 틀로 실제로 찍어낸 붕어빵. 이미지를 실행하면 컨테이너가 뜨고, 그게 진짜 돌아가는 DB다.

그래서 보통은 남이 만들어둔 공식 이미지(`postgres`, `redis` 같은)를 받아다 컨테이너로 띄우기만 하면 된다. 이 프로젝트도 docker-compose라는 걸로 DB랑 Redis 컨테이너를 한 번에 띄우고 있었다.

문제는 이 DB에 얹어야 할 게 두 개였다는 거다.

이 프로젝트는 원래 식당 좌표를 저장하고 "내 근처 식당"을 거리로 찾는 기능이 있다. 이걸 PostGIS라는 PostgreSQL 확장으로 하고 있었다. 확장(extension)이라는 건 PostgreSQL에 원래 없는 기능을 나중에 끼워넣는 플러그인 같은 거다. PostGIS를 켜면 위경도 좌표를 `geometry`라는 특별한 타입으로 저장하고, "이 점에서 몇 km 안" 같은 검색을 DB가 직접 해준다.

그러다 RAG(#42)를 붙이면서 벡터도 저장해야 했다. 매뉴얼 글을 숫자 배열(임베딩)로 바꿔서 넣고, 질문이랑 가까운 걸 찾는 거다. 이 벡터 저장/검색은 pgvector라는 또 다른 확장이 해준다. 원래 PostgreSQL을 쓰고 있으니 벡터 저장하겠다고 새 DB를 따로 붙이는 것보다, 기존 DB에 확장만 하나 더 얹는 게 편해서 pgvector를 골랐다.

그러니까 이 DB 하나에 PostGIS랑 pgvector를 같이 올려야 하는 상황이 된 거다.

## 증상

pgvector를 쓰려고, pgvector가 들어있는 공식 이미지(`pgvector/pgvector`)로 DB 이미지를 갈아끼워 봤다. 그랬더니 이번엔 그 이미지엔 PostGIS가 없어서 식당 좌표 쪽이 안 돌았다.

반대로 원래 쓰던 PostGIS 공식 이미지(`postgis/postgis`)를 그대로 두면, 이번엔 pgvector가 없어서 벡터 저장이 안 됐다.

공식 이미지들이 각자 자기 확장 하나씩만 넣어둔 거라, 어느 한쪽 이미지만 골라선 둘 다 만족시킬 수가 없었다. 이미지를 이거 썼다 저거 썼다 하면서 한참 헤맸다.

## 원인

당연한 얘기였는데, 확장은 이미지에 미리 깔려 있어야 DB에서 켤 수 있다. PostGIS 이미지엔 PostGIS만, pgvector 이미지엔 pgvector만 들어있으니, 둘 다 필요한 내 상황엔 맞는 기성 이미지가 아예 없었던 거다. 붕어빵 틀에 비유하면, 팥 붕어빵 틀이랑 슈크림 붕어빵 틀은 있는데 나는 팥+슈크림이 같이 든 붕어빵이 필요한 상황이었다.

그리고 하나 더 헷갈렸던 게, 확장은 "설치"랑 "활성화"가 다른 단계라는 점이었다.

- **설치**: 이미지 안에 확장 파일(바이너리)이 들어있는 것. 이건 도커 이미지를 만들 때 정해진다.
- **활성화**: 실제 DB에서 `CREATE EXTENSION`을 실행해서 "이 DB에서 이 확장 쓸게" 하고 켜는 것.

이미지에 확장이 깔려 있어도, DB에서 켜주지 않으면 못 쓴다. 처음엔 이걸 몰라서 이미지만 맞추면 끝인 줄 알았다.

## 해결

기성 이미지가 없으니 도커 이미지를 직접 하나 구웠다. 이게 도커의 좋은 점인데, 남의 이미지를 베이스로 깔고 그 위에 내가 필요한 걸 더 얹어서 나만의 이미지를 만들 수 있다. 이 "이렇게 이미지를 만들어라" 하는 설명서가 `Dockerfile`이다.

PostGIS 공식 이미지를 베이스로 깔고, 그 위에 pgvector를 얹는 방식으로 갔다. 굳이 PostGIS를 베이스로 잡은 이유가 있다. PostGIS 공식 이미지는 공식 postgres(Debian) 이미지를 기반으로 만들어져서, PGDG라는 PostgreSQL 공식 패키지 저장소가 이미 설정돼 있다. 그래서 pgvector를 `apt install postgresql-15-pgvector` 한 줄로 간단히 깔 수 있었다. 반대로 pgvector 이미지에 PostGIS를 나중에 얹는 건 훨씬 번거로웠다.

```dockerfile
# docker/postgres/Dockerfile
FROM postgis/postgis:15-3.3

RUN apt-get update \
    && apt-get install -y --no-install-recommends postgresql-15-pgvector \
    && rm -rf /var/lib/apt/lists/*
```

`FROM`이 "이 이미지를 베이스로 시작해라", `RUN`이 "그 위에서 이 명령을 실행해라"다. 그러니까 이 세 줄이 곧 "PostGIS 이미지 가져와서 그 위에 pgvector 깔아라"라는 뜻이다.

다만 이렇게 만든 이미지는 도커 허브에서 받는 게 아니라 이 Dockerfile로 매번 빌드해야 한다. 그래서 docker-compose에선 남의 이미지를 받는 `image:` 대신, "이 폴더의 Dockerfile로 직접 빌드해라"라는 `build:`로 걸어줬다.

```yaml
# docker-compose.yml
services:
  db:
    build:
      context: ./docker/postgres   # 이 폴더의 Dockerfile로 이미지를 직접 굽는다
```

그리고 아까 말한 "활성화" 단계. 컨테이너가 처음 뜰 때 DB에서 확장을 켜주도록 init 스크립트를 하나 넣었다. PostgreSQL 이미지는 `/docker-entrypoint-initdb.d`라는 폴더에 `.sql` 파일을 넣어두면, **데이터가 하나도 없는 최초 기동 때 딱 한 번** 자동으로 실행해준다. 이걸 이용해서 확장 켜는 SQL을 넣어둔 거다.

```sql
-- docker/postgres/init/01-init-extensions.sql
CREATE EXTENSION IF NOT EXISTS postgis;   -- 식당 좌표
CREATE EXTENSION IF NOT EXISTS vector;    -- 임베딩 벡터
CREATE EXTENSION IF NOT EXISTS hstore;        -- PgVectorStore가 metadata 처리에 사용
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";   -- 벡터 레코드 식별자
```

docker-compose에서 이 init 폴더를 컨테이너 안 `/docker-entrypoint-initdb.d`에 연결(볼륨 마운트)해두면, 컨테이너가 처음 뜰 때 이 SQL이 돌면서 확장이 켜진다. 이렇게 이미지(설치) + init 스크립트(활성화)를 둘 다 맞춰주고 나서야 좌표랑 벡터가 한 DB에서 같이 굴러갔다.

## 남는 이야기

init 스크립트가 "데이터가 하나도 없는 최초 기동 때만 1회" 실행된다는 게 나중에 발목을 잡을 수 있다. 컨테이너를 지워도 DB 데이터는 볼륨(`postgres_data` 폴더)에 남아있는데, 이 데이터가 남은 상태에선 컨테이너를 다시 띄워도 init 스크립트가 다시 안 돈다. 그래서 새 확장을 추가하고 스크립트를 고쳐봤자 반영이 안 된다. 이럴 땐 로컬에선 볼륨을 통째로 밀고 다시 띄우거나, 아니면 그냥 DB에 직접 `CREATE EXTENSION`을 한 번 쳐줘야 한다.

`CREATE EXTENSION IF NOT EXISTS`로 적어둔 것도 이것 때문에 마음이 편했다. 이미 켜져 있으면 조용히 넘어가니까, 스크립트가 어쩌다 또 돌아도 터지지 않는다.

## 참고

- PR #51, 이슈 #50
- `docker/postgres/Dockerfile` — PostGIS 베이스 + pgvector 설치
- `docker/postgres/init/01-init-extensions.sql` — 확장 활성화
- `docker-compose.yml` — `db` 서비스 `build` 설정
