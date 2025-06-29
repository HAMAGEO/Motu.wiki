## 🫐 Yarn Berry란 무엇일까?
> `Yarn Berry`는 Facebook에서 만든 npm 대체 패키지 매니저로 빠른 설치 속도와 lockfile 등을 강점으로 급속히 퍼지게 되었다.

### 기존 npm의 한계
- node_modules 트리가 지나치게 깊고 무거워서 디스크 사용량, 성능 측면에서 비효율적이다.
- 복잡한 모노레포 지원에 한계가 있다.

**node_modules 트리가 문제가 될까?**
> node_modules는 각 패키지의 모든 하위 의존성을 자신의 node_modules 디렉토리 구조 안에 중첩하여 풀어 놓는다.
- 파일, 디렉토리 수가 많아진다.
  - 심각한 경우 수만 개 이상의 폴더, 파일이 생성되어 파일 시스템의 메타데이터 관리 오버헤드가 커진다.
  - HDD 환경에서 디렉토리 탐색, 복사, 삭제는 수십 초에서 몇 분이 걸릴 수 있다.
- 경로 길이 제한 및 호환성 문제가 있다.
  - 윈도우 파일 시스템의 경로 길이인 약 260자를 초과하면 에러가 발생하고, 도구가 파일을 읽지 못한다.
  - Mac/Linux에서도 cache miss로 인한 I/O 비용이 증가한다.
- 디스크 사용량이 증가한다.
  - 동일한 패키지라도 각 위치에 별도 복제되어 저장되기 때문에, 대형 프로젝트일수록 수백~수천 MB 단위로 디스크가 낭비된다.
  - 복수 프로젝트 혹은 모노레포에서 이 중복이 극대화된다.

**npm은 왜 모노레포 지원에 한계가 있을까?**
> npm은 v7부터 워크스페이스를 도입했지만, 복잡한 모노레포 운영 시 한계가 있다.
- 태스크 의존성 정의가 부재하다.
  - 워크스페이스 간 빌드, 테스트 순서를 어떤 패키지가 어떤 패키지에 의존한다 식으로 선언할 수 있는 기능이 부족하다.
  - 결과적으로 수작업으로 스크립트를 순서대로 작성하거나 외부 도구에 의존해야한다.
- 결과 캐싱 및 affected 확인 기능을 지원하지 않는다.
  - 변경된 워크스페이스만 다시 빌드하는 기능이 없다.
  - 대규모 코드베이스에서는 전체 워크스페이스를 매번 다시 처리해야하기 때문에 CI/CD 시간이 크게 늘어난다.
- 다양한 언어, 툴 체인 통합이 부족하다.
  - 백엔드와 프론트엔드를 한 레포에서 관리할 때 npm 워크스페이스만으로는 모든 언어의 빌드, 테스트 파이프라인을 통합하기 어렵다.
  - Yarn이나 Turborepo, Bazel 등이 제공하는 플러그인 생태계에 비해 생태계가 빈약하다.

## 🪴 Yarn Berry의 핵심 특징
### 1. PnP 방식
- 전통적으로 node_modules 디렉터리에 파일을 풀어 설치하던 방식을 버리고, 패키지를 압축된 형태로 저장한 뒤 런타임에 가상으로 모듈을 해석한다.
- 설치 속도가 향상되고, 디스크 사용량이 대폭 절감되었으며 의존성 경로 문제도 해소되었다.

**PnP 자세히 알아보기**
> .pnp.cjs라는 매핑 파일과 전역 캐시를 이용해 의존성을 해결하고, 모든 패키지와 버전 정보를 테이블로 유지하여 require()/import 시 파일 시스템 탐색 없이 즉시 위치를 반환한다.
- 설치 시 .yarn/cache/*.zip 형태의 압축 아카이브를 만들고, 각 패키지의 파일 경로 정보를 .pnp.cjs에 기록한다.
- Node.js가 모듈을 요청하면 PnP 전용 런처가 파일 시스템 대신 .pnp.cjs를 조회하고, 해당 모듈은 어떤 zip 파일의 경로인지 즉시 반환해 zip 내부에서 해당 파일만 스트리밍 방식으로 추출한다.

node_modules 폴더를 전체 스캔하거나 순회하는 대신, 단일 매핑 파일 조회로 의존성을 해결해 I/O 오버헤드를 크게 줄인다. 또한 깊게 중첩된 디렉토리가 사라지고 대규모 모노레포에서도 경로 충돌 걱정이 없다. package.json에 명시되지 않은 모듈 접근 시 즉시 에러를 발생시켜, 숨은 의존성을 초기에 방지한다.

### 2. Zero install
- 의존성 캐시를 Git에 커밋하면 다른 개발자는 git clone 후 곧바로 빌드와 실행이 가능하다.
- CI/CD 환경에서도 별도의 yarn install 단계가 필요 없다.

**Zero Install 자세히 알아보기**
> 설치 단계를 생략하는 것을 목표로 .yarn/cache와 .pnp.cjs, yarn.lock을 git에 커밋한다. 클론 직후 yarn install 없이도 의존성 캐시를 로컬에서 즉시 사용 가능하다.
- .yarn/cache에 압축된 패키지를 모두 보관하므로, 네트워크 호출 없이 zip 파일을 곧바로 참조한다.
- .pnp.cjs가 매핑 정보를 담고 있어 별도 설치 없이도 모듈 로더가 즉시 경로를 해석한다.

동료가 레포지토리를 클론만 해도 즉시 개발 서버 가동이 가능하고, 설치 단계가 제거되어 빌드, 테스트 파이프라인이 클론에서 스크립트 실행만으로 완료된다. 또한 레지스트리 장애나 네트워크 지연 없이 항상 캐시된 의존성으로 빌드 가능하다.

### 3. 워크 스페이스와 모노레포 개선
- 패키지 간 의존성 링크 처리가 매우 경량화되었다.
- 각 워크스페이스의 설정을 중앙에서 통제하고, 변경 시 일괄 적용 가능하다.

### 4. 플러그인 아키텍처
- 캐싱, PnP 해석, 다양한 명령어 등이 플러그인 형태로 제공된다.
- 필요 없는 기능은 제외하고 원하는 기능만 골라서 사용 가능하기 때문에 가벼운 바이너리를 유지한다.

### 5. 강화된 설정 파일
- CLI 플래그 대신 설정 파일인 .yarnrc.yml로 대부분 커스터마이징 가능하다.
- 레지스트리, 플러그인 경로, PnP 옵션 등 통합 관리가 가능하다.

**.yarnrc.yml로 가능한 커스터마이징**
``` yaml
nodeLinker: "pnp"               # PnP vs node_modules 선택
yarnPath: ".yarn/releases/yarn-berry.cjs" # 사용할 Yarn 바이너리 지정
cacheFolder: ".yarn/cache"      # 의존성 ZIP 캐시 위치
enableConstraintsChecks: true   # 설치 후 자동 의존성 제약 검사 실행
enableImmutableInstalls: true   # CI 환경에서 lockfile 변경 방지
enableHardenedMode: false       # 레지스트리 무결성 검증 (Pull Request 전용)
enableGlobalCache: true         # 전역 캐시 폴더 공유 여부
enableOfflineMode: false        # 네트워크 요청 금지 모드
httpTimeout: 600000             # 네트워크 타임아웃(ms)
networkConcurrency: 8           # 동시 네트워크 요청 수
npmScopes:                      # 스코프별 레지스트리 설정
  my-org:
    npmRegistryServer: "https://registry.my-org.com"
plugins:                        # 플러그인 추가
  - path: .yarn/plugins/@yarnpkg/plugin-workspace-tools.cjs
  - path: .yarn/plugins/@yarnpkg/plugin-constraints.cjs

```

### 6. 제약 및 정책
- 의존성 규칙 검사를 통해 특정 버전 이하 패키지가 사용 금지되는지를 알 수 있다.
- 커밋 전 자동으로 검사해 빌드 안정성과 보안성을 강화한다.

## ☑️ 설치 및 사용법
1. Yarn Berry로 전환
``` bash
yarn set version berry
```
2. 의존성 설치
``` bash
yarn install
```
- 기본적으로 PnP 모드로 설치된다.
- node_modules 폴더 대신 .yarn/cache, .yarn/unplugged 등이 생성된다.
3. 스크립트 실행
``` bash
yarn run build
yarn test
```
4. .yarnrc.yml 파일
``` bash
nodeLinker: "pnp"
cacheFolder: ".yarn/cache"
plugins:
  - path: .yarn/plugins/@yarnpkg/plugin-workspace-tools.cjs
  - path: .yarn/plugins/@yarnpkg/plugin-version.cjs
```

## 👀 Yarn Berry 더 알아보기
- [node_modules로부터 우리를 구원해 줄 Yarn Berry](https://toss.tech/article/node-modules-and-yarn-berry)