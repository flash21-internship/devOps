# devOps

교수 채용 검색 서비스 전체를 Docker로 실행하는 설정입니다.

## 서비스

| 서비스 | 이미지 | 접근 |
|---|---|---|
| `frontend` | `ghcr.io/flash21-internship/frontend` | http://localhost:3000 |
| `backend` | `ghcr.io/flash21-internship/backend` | `frontend`의 `/api`를 통해서만 |
| `ai` | `ghcr.io/flash21-internship/ai` | `backend`에서만 |
| `db` | `pgvector/pgvector:pg18` | `backend`에서만 |

Ollama는 컨테이너가 아닌 PC에 직접 설치합니다. Mac에서는 컨테이너 안에서 GPU를 쓸 수 없기 때문입니다.

## 실행

레포 4개를 같은 폴더에 받고, Docker와 Ollama를 실행한 뒤 `devOps`에서 진행합니다.

```bash
cp .env.example .env      # Windows PowerShell: copy .env.example .env
                          # .env의 비밀번호를 바꾸고, 회사 DB 접속 정보(SOURCE_DB_*)를 채웁니다.
ollama pull qwen3:8b
docker compose up -d --build
```

기본값은 가짜 검색입니다. 회사 DB에서 검색하려면 따로 전달받은 매핑 파일을 `backend/private/source_mapping.sql`에 두고 `.env`를 다음과 같이 바꾼 뒤 다시 실행합니다.

```bash
SOURCE_DB_MAPPING=private/source_mapping.sql
FIRST_SEARCH_BACKEND=database
```

http://localhost:3000 에서 백엔드, DB, AI가 모두 "정상"인지 확인합니다.

내 코드 대신 `main`에서 배포된 이미지를 쓰려면 다음과 같이 실행합니다.

```bash
docker login ghcr.io      # 비공개 이미지일 때만. read:packages 권한의 토큰 필요
docker compose pull
docker compose up -d --no-build
```

종료는 `docker compose down`입니다. `-v`를 붙이면 **DB 데이터까지 삭제됩니다.**

회사 DB 접속 정보와 실제 테이블 구조는 커밋, PR, 이슈에 적지 않습니다.

## CI/CD

| 시점 | 동작 |
|---|---|
| PR | 테스트(frontend는 빌드), Docker 이미지 빌드, 컨테이너 실행 확인 |
| `main`에 병합 | 위 확인을 통과하면 GHCR에 `latest`와 커밋 SHA 태그로 배포 (amd64, arm64) |

이전 버전으로 되돌리려면 `.env`에 `BACKEND_TAG=<커밋 SHA>`처럼 지정하고 배포된 이미지를 다시 실행합니다. `AI_TAG`, `FRONTEND_TAG`도 같습니다.

서버 자동 배포는 배포할 서버가 정해진 뒤 추가합니다.
# devOps
