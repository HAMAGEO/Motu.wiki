## 💥 왜 TypeScript를 Strict하게 사용해야 할까? 
### TypeScript의 목적
- JavaScript에 타입 안정성을 추가한다. 
- 런타임 에러를 컴파일 타임에 미리 발견한다. 
- 코드의 가독성과 유지보수성을 향상한다. 

### Strict Mode의 필요성
- 런타임 에러 방지: `Cannot read property 'name' of null` 같은 에러를 사전에 차단한다. 
- 개발 생산성 향상: IDE에서 정확한 자동완성과 리팩토링을 지원한다. 
- 팀 협업 개선: 명확한 타입으로 코드 의도를 전달한다. 
- 버그 감소: 타입 불일치로 인한 예상치 못한 동작을 방지한다. 

### 기본 설정의 한계
- TypeScript 기본 설정을 JavaScript 호환성을 우선으로 한다. 
- `any` 타입 남용으로 인해 타입 체크를 무력화하고, 이는 TypeScript 사용 목적에 멀어진다. 
- `null`, `undefined` 처리가 미흡하다. 


### NestJS 기본 설정의 한계
NestJS CLI로 새로운 프로젝트를 생성하면 `tsconfig.json`에서 다음과 같은 설정을 발견할 수 있다. 

```typescript
{
  "compilerOptions": {
    "module": "commonjs",
    "declaration": true,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "allowSyntheticDefaultImports": true,
    "target": "ES2021",
    "sourceMap": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true,
    "skipLibCheck": true,
    // JavaScript 친화적 설정 ------
    "strictNullChecks": false,
    "noImplicitAny": false,
    "strictBindCallApply": false,
    "forceConsistentCasingInFileNames": false,
    "noFallthroughCasesInSwitch": false
  }
}

```
**왜 NestJS는 기본적으로 느슨한 설정을 사용할까?**
1. 프레임워크 호환성: NestJS는 내부적으로 Express나 Fastify 같은 HTTP 프레임워크 위에서 동작한다. 이 프레임워크들은 JavaScript로 만들어져서 복잡하고 유연한 객체 구조를 가지고 있다. 동적인 특성들을 TypeScript의 엄격한 타입 시스템으로 완벽하게 표현하기가 어렵기에 기본적으로 `any` 타입을 허용하는 느슨한 설정을 채택했다. 
2. 빠른 프로토타이핑: 프로토타이핑은 아이디어를 빠르게 구현해서 검증하는 과정으로, 새로운 기능을 실험할 때는 완벽한 타입정의보다는 빠른 구현이 우선이 될 때가 많다. NestJS의 느슨한 기본 설정은 "일단 만들어보고 나중에 개선하자" 방식의 개발을 지원한다.
3. 써드파티 라이브러리 통합: 써드파티(Third-party) 라이브러리란 우리가 직접 만들지 않은 외부 라이브러리를 말한다. 이런 라이브러리들이 모두 완벽한 TypeScript 지원을 제공하지 않는 경우가 많기 때문에 현실적인 제약사항들을 고려하여 써드파티 라이브러리를 쉽게 통합할 수 있도록 느슨한 타입 설정을 채택했다. 

> NestJS의 기본 설정은 개발 편의성 및 학습 편의성을 위한 세팅이고, 실제 프로덕션에서는 엄격한 관리를 위해서 Strict 모드로 사용하는 것이 필수적이다! <br/>
> 이번 프로젝트에서는 TypeScript의 사용 목적을 느끼고 학습하기 위해서 개발 과정에서부터 `strictNullChecks`, `noImplicitAny`를 `true`로 설정하도록 결정했다. 

## 🫥 strictNullChecks는 무엇일까?
> `null과 undefined를 다른 타입에 자동으로 할당하는 것을 금지`하는 TypeScript 컴파일러 옵션이다. 이 옵션을 활성화하면 null과 undefined가 모든 타입의 유효한 값이 아니게 되어 명시적으로 허용해야만 사용할 수 있다. 

```typescript
// strictNullChecks: false
let name: string = null;      // ✅ 컴파일 통과, 하지만 런타임 에러 가능
let age: number = undefined;  // ✅ 컴파일 통과, 하지만 예상치 못한 동작

// strictNullChecks: true 
let name: string = null;      // ❌ 컴파일 에러, Type 'null' is not assignable to type 'string'
let age: number = undefined;  // ❌ 컴파일 에러, Type 'undefined' is not assignable to type 'number'
```
### strictNullChecks: true로 설정했을 때 
```typescript
// 명시적으로 null/undefined 허용
let name: string | null = null;           // ✅ null 허용
let age: number | undefined = undefined;  // ✅ undefined 허용
let data: string | null | undefined;     // ✅ 둘 다 허용

// 옵셔널 프로퍼티
interface User {
  name: string;
  email?: string;  // string | undefined와 동일
}
```

## ❔ noImplicitAny는 무엇일까? 
> `타입을 명시하지 않아서 TypeScript가 암시적으로 any 타입을 추론하는 것을 금지`하는 컴파일러 옵션이다. 이 옵션을 활성화하면 모든 변수, 매개변수, 반환값에 명시적인 타입 지정이나 충분한 타입 추론 정보가 필요하다.

```typescript
// noImplicitAny: false - any 타입으로 추론
function calculate(x, y) {        // x: any, y: any
    return x + y;                 // any 반환 - 모든 타입 안전성 사라짐
}

calculate(5, "10");               // 문자열과 숫자 더하기 = "510" (의도하지 않은 결과)
calculate({}, []);                // 객체와 배열 더하기 = "[object Object]" (런타임 에러 가능)

// noImplicitAny: true - 컴파일 에러로 사전 차단
function calculate(x, y) {        // ❌ Parameter 'x' implicitly has an 'any' type
    return x + y;
}

// 올바른 해결책
function calculate(x: number, y: number): number {
    return x + y;                 // 타입 안전한 덧셈
}
```

**Strict Mode에서 DTO는 거의 필수라고 볼 수 있다.** <br/>
→ strictNullChecks + noImplicitAny 설정으로 인해 모든 API 엔드포인트에서 명확한 타입 정의가 필요하므로 DTO는 거의 필수라고 볼 수 있다. <br/>
→ Swagger를 통한 API 문서 자동 생성이 필요해보인다.