## Yarn Berry란 무엇일까?
> `Yarn Berry`는 Facebook에서 만든 npm 대체 패키지 매니저로 빠른 설치 속도와 lockfile 등을 강점으로 급속히 퍼지게 되었다.

### 기존 npm의 한계
- node_modules 트리가 지나치게 깊고 무거워서 디스크 사용량, 성능 측면에서 비효율적이다.
- 복잡한 모노레포 지원에 한계가 있다.

## Yarn Berry의 핵심 특징
### 1. PnP 방식
- 전통적으로 node_modules 디렉터리에 파일을 풀어 설치하던 방식을 버리고, 패키지를 압축된 형태로 저장한 뒤 런타임에 가상으로 모듈을 해석한다.
- 설치 속도가 향상되고, 디스크 사용량이 대폭 절감되었으며 의존성 경로 문제도 해소되었다.

### 2. Zero install
- 의존성 캐시를 Git에 커밋하면 다른 개발자는 git clone 후 곧바로 빌드와 실행이 가능하다.
- CI/CD 환경에서도 별도의 yarn install 단계가 필요 없다.

### 3. 워크 스페이스와 모노레포 개선
- 패키지 간 의존성 링크 처리가 매우 경량화되었다.
- 각 워크스페이스의 설정을 중앙에서 통제하고, 변경 시 일괄 적용 가능하다.

### 4. 플러그인 아키텍처
- 캐싱, PnP 해석, 다양한 명령어 등이 플러그인 형태로 제공된다.
- 필요 없는 기능은 제외하고 원하는 기능만 골라서 사용 가능하기 때문에 가벼운 바이너리를 유지한다.

### 5. 강화된 설정 파일
- CLI 플래그 대신 설정 파일인 .yarnrc.yml로 대부분 커스터마이징 가능하다.
- 레지스트리, 플러그인 경로, PnP 옵션 등 통합 관리가 가능하다.

### 6. 제약 및 정책
- 의존성 규칙 검사를 통해 특정 버전 이하 패키지가 사용 금지되는지를 알 수 있다.
- 커밋 전 자동으로 검사해 빌드 안정성과 보안성을 강화한다.

## 설치 및 사용법
1. Yarn Berry로 전환
``` bash
yarn set version berry
yarn set version stable // 안정 버전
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