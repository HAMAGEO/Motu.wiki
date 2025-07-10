## 📄 AsyncAPI란 무엇일까?
> AsyncAPI는 이벤트 기반 아키텍처(Event-Driven Architecture)를 위한 API 문서화 표준이다. HTTP 기반의 RESTful API를 위한 OpenAPI(Swagger)와 유사하지만, 비동기 메세지 전송을 다루는 API를 위해 특별히 설계되었다. 

### AsyncAPI 주요 특징
- 이벤트 기반 통신: 웹소켓, 메세지큐, 스트리밍 API 등을 지원한다.
- 양방향 통신: 클라이언트와 서버 간의 실시간 데이터 교환을 문서화한다.
- 다양한 프로토콜 지원: WebSocket, AMQP, MQTT, Kafka, Server-Sent Events 등 다양한 프로토콜을 지원한다.
- YAML/JSON 기반: 사람이 읽기 쉬운 형태로 API 스펙을 정의한다. 

### AsyncAPI vs OpenAPI(Swagger) 비교
| 구분 | OpenAPI (Swagger) | AsyncAPI |
|------|-------------------|----------|
| 통신 방식 | 동기식 (Request-Response) | 비동기식 (Event-Driven) |
| 프로토콜 | HTTP/HTTPS | WebSocket, AMQP, MQTT, Kafka 등 |
| 데이터 흐름 | 단방향(클라이언트 → 서버) | 양방향 (Publish/Subscribe) |
| 사용 사례 | RESTful API | 실시간 채팅, 알림, 스트리밍 |

### 프로젝트에서 AsyncAPI를 사용하기로 결정한 이유
- 기존 Swagger의 한계: Swagger의 경우 이벤트 기반 API 문서화가 불가했기에 웹소켓을 사용하는 우리 프로젝트에서는 이벤트 기반 API를 관리할 문서가 필요하다고 판단했다. 
- 문서화 자동화: 노션 같은 툴을 사용해서 이벤트 기반 API를 문서화할까 고민했지만, 프로젝트를 진행하면서 노션에 변경사항을 바로 적용하는 것은 효율적이지 못하다고 생각했다. AsyncAPI를 사용하게 되면 코드를 구현하면서 yaml 파일에 같이 추가 혹은 수정해주면 되기 때문에 문서가 동기화되어 관리될 수 있다고 판단했다. 
- 팀 협업 개선: 프론트엔드와 백엔드 간에 명확한 API 계약이 정의될 수 있고, Swagger와 비슷하게 시각적인 UI를 제공하기 때문에 팀 협업에 도움이 된다고 판단했다. 

## ⚙️ AsyncAPI 기본 세팅하기 
### 도입 과정에서 겪은 문제점
처음에는 로컬에서 AsyncAPI 라이브러리를 설치해서 직접 문서를 생성하려고 했다. 
명령어 `yarn add -D @asyncapi/cli @asyncapi/html-template`을 통해 설치하면, 라이브러리 설치까지는 되지만 cli가 제대로 동작하지 않아서 asyncapi.yaml 파일이 명령어를 통해 자동으로 문서화되지 않았다. 

```yaml
asyncapi: 2.6.0
info:
  title: Mo-Tu WebSocket API
  version: 1.0.0
  description: Mo-Tu WebSocket API document

servers:
  development:
    url: ws://localhost:3000
    protocol: ws

channels:
  test:
    subscribe:
      message:
        payload:
          type: string
          example: github actions test 3

```
자동으로 문서화되는 지 테스트를 위해서 임시로 작성한 파일은 위와 같다. 문서화가 되지 않아 yaml 파일이 잘못되었는 지 확인하기 위해서 [AsyncAPI Studio](https://studio.asyncapi.com) 에서 확인해보았다. 확인 결과 yaml 파일 자체는 올바르게 작성되어 있다는 것을 판단했고, cli가 제대로 동작하지 않는다는 결론을 내렸다. 

이런 문제로 인해 직접 라이브러리를 설치하여 사용하지 않고 Github Actions를 통해 자동으로 문서를 생성하고 레포지토리에 push 하는 방식을 선택했다. 

### GitHub Actions 기반 AsyncAPI 문서 생성 흐름
1. AsyncAPI yaml 파일 작성
2. GitHub Actions 워크플로우 설정
3. Personal Access Token 생성
4. 워크플로우 실행 및 문서 확인

### 1. AsyncAPI yaml 파일 작성
위에 작성한 yaml 파일 내용을 그대로 사용해 테스트를 진행했다.

### 2. GitHub Actions 워크플로우 설정
```yaml 
name: AsyncAPI Documentation Workflow

on:
  push:
    branches: [main, develop]
    paths:
      - 'docs/asyncapi.yaml'

permissions:
  contents: write
  actions: read

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          token: ${{ secrets.ASYNCAPI_PERSONAL_TOKEN }}

      - name: Generate AsyncAPI Documentation
        uses: asyncapi/cli@v2.16.0
        with:
          template: '@asyncapi/html-template@0.9.0'
          filepath: docs/asyncapi.yaml
          output: docs/generated

      - name: Commit generated documentation
        uses: stefanzweifel/git-auto-commit-action@v4
        with:
          commit_message: 'docs: auto-update AsyncAPI documentation [skip ci]'
          file_pattern: 'docs/generated/'
          commit_user_name: 'GitHub Action'
          commit_user_email: 'action@github.com'
          commit_author: 'GitHub Action <action@github.com>'

```
프로젝트의 root에 `.github/workflows 폴더`를 생성하고 워크플로우를 위한 yaml 파일을 작성했다. 
main 혹은 develop 브랜치에 push가 일어날 때, `docs/asyncapi.yaml` 파일이 변경된 경우에만 해당 워크플로우가 동작하도록 세팅했다. 

권한의 경우 파일 생성/수정 권한을 부여하고, Github Actions 읽기 권한을 부여했다.

작업의 흐름은 `저장소 체크아웃` → `AsyncAPI 문서 생성` → `생성된 문서 자동 커밋`을 따른다. 
- 저장소 체크아웃: Personal Access Token을 사용해 인증하며, 해당 토큰은 아래 3번 Personal Access Token 생성에 나와있다. 
- AsyncAPI 문서 생성: AsyncAPI CLI를 사용해 HTML 문서를 생성한다. `asyncapi/cli@v2.16.0`을 사용하며, docs/asyncapi.yaml 파일을 읽어서 docs/generated 폴더에 HTML을 생성한다.
- 생성된 문서 자동 커밋: 생성된 문서를 자동으로 커밋하고 푸시한다. `[skip ci]`를 통해 무한 루프를 방지한다. 

### 3. Personal Access Token 생성
처음 워크플로우 yaml 파일을 작성할 때는 `Personal Access Token` 대신 기본적으로 제공되는 `GITHUB_TOKEN`을 사용하였더니 권한 문제가 발생하여 커밋이 제대로 되지 않았다. 그래서 Personal Access Token을 사용하는 방향으로 변경해주었다. 

먼저 `프로필 → Settings → Developer settings → Personal access tokens`에서 `repo`, `workflow` 권한을 추가한 토큰을 생성해주었다. 

<img width="626" height="175" alt="스크린샷 2025-07-11 오전 3 15 46" src="https://github.com/user-attachments/assets/459d517d-cbee-4f2e-b454-4a3596af128f" />

해당 토큰을 `레포지토리 → Settings → Secrets and variables → Actions`으로 들어가서 `Repository secrets` 에 추가해주었다. 

<img width="641" height="155" alt="스크린샷 2025-07-11 오전 3 05 15" src="https://github.com/user-attachments/assets/6a5e52a3-ef08-4d4c-8f43-dbd0792ed2fd" />

위 세팅까지 완료하면 GitHub Actions에서 `secrets.ASYNCAPI_PERSONAL_TOKEN` 의 형태로 접근할 수 있게된다. 

### 4. 워크플로우 실행 및 문서 확인

마지막으로 제대로 워크플로우가 실행되는 지 확인해주었다. 
<img width="673" height="407" alt="스크린샷 2025-07-11 오전 2 45 55" src="https://github.com/user-attachments/assets/d9c70b9c-cc76-4449-b5ec-c27e8ed74237" />

로컬 환경으로 돌아와서 `git pull` 해오고 docs/generated에 생성된 HTML 파일을 열어보았다. 
`open docs/generated/index.html` 명령어를 통해 열 수 있다. 

<img width="926" height="758" alt="스크린샷 2025-07-11 오전 2 46 07" src="https://github.com/user-attachments/assets/99afbb9f-f571-4e71-bf29-936f8b83d8a7" />

## 🧩 향후 적용 방향

> 웹소켓 이벤트를 추가할 때 해당 이벤트에 맞는 yaml 코드를 docs/asyncapi.yaml에 추가해주면 자동으로 문서가 생성된다. 

