## 🤟 Swagger란 무엇일까? 
> Swagger는 RESTful API를 문서화하고 테스트할 수 있는 오픈소스 도구이다. OpenAPI Specification이라는 이름으로 표준화되어 있으며, API의 구조를 명세하고 자동으로 문서를 생성해주는 강력한 도구이다. 

### 전통적인 API 문서의 문제점
- 별도의 문서 작성: 코드와 문서가 분리되어 있어서 동기화 문제가 발생한다. 
- 수동 업데이트: API가 변경될 때마다 문서를 수동으로 수정해야한다. 
- 테스트의 어려움: API를 테스트하기 위해서 별도의 도구나 설정이 필요하다. 
- 협업의 비효율성: 프론트엔드 개발자가 API 스펙을 파악하기 어려울 수 있다. 

### Swagger의 장점
- 자동 문서 생성: 코드를 바탕으로 직접 문서를 생성하기 때문에 항상 최신 API 상태를 유지할 수 있다. 
- 대화형 테스트: 웹 UI에서 직접 API를 호출하고 테스트가 가능하다. 
- 명확한 API 스펙: 요청/응답 형태, 필수 파라미터 등 API 스펙이 명확하게 표시되어 있다. 
- 다양한 언어 지원: 클라이언트 코드를 여러 언어로 자동 생성이 가능하다. 
- 팀 협업 향상: 백엔드-프론트엔드 간 명확한 API 명세를 작성할 수 있다. 

### 프로젝트에서 Swagger를 사용하기로 결정한 이유
- TypeScript Strict Mode 사용: `strictNullChecks`와 `noImplicitAny`를 활성화하여 엄격한 타입 관리를 하기로 결정했기에 필연적으로 모든 API에 DTO가 필요하다. 이에 따라 명확한 타입 정리가 필요하고 문서화하는 것이 필요하다고 판단했다. 
- 개발 효율성 극대화: 2명으로 구성된 프로젝트이기 때문에 효율적인 작업이 필요하다고 판단하였다. API 스펙이 명확해지기 때문에 프론트엔드 개발자와 소통이 개선되고 요청/응답 형태를 시각적으로 확인도 가능하다는 장점이 있다.
- 명확하고 표준화된 API 문서가 프로젝트의 완성도를 높여줄 것이라고 판단했다. 

## ⚙️ Swagger 기본 세팅하기
### 1. 설치
```bash
# Swagger 관련 패키지 설치
yarn add @nestjs/swagger swagger-ui-express
```

### 2. Swagger 설정 파일 생성
별도 설정 파일을 생성하여 Swagger 관련 세팅을 해주었다. 
```typescript
// src/config/swagger.config.ts
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';
import { INestApplication } from '@nestjs/common';

export class APIDocumentationConfig {
  static setupSwagger(app: INestApplication) {
    const options = new DocumentBuilder()
      .setTitle('Mo-Tu API')
      .setDescription('The Mo-Tu API description')
      .setVersion('1.0')
      .addServer('http://localhost:3000', 'Development server')
      .build();

    const document = SwaggerModule.createDocument(app, options);
    SwaggerModule.setup('api-docs', app, document);
  }
}

```
**static 메서드 사용 이유** <br/>
`static` 키워드를 사용함으로써 클래스 인스턴스를 생성하지 않고 메서드를 직접 호출할 수 있다. Swagger 설정은 애플리케이션 전체에서 단 한 번만 실행되면 되는 작업이므로, 인스턴스를 생성할 필요없이 유틸리티 함수처럼 사용하는 것이 효율적이다. 

**DocumentBuilder() 설정 옵션 설명** <br/>
- setTitle(): API 문서화의 제목 설정한다. Swagger UI 상단에 표시되는 메인 제목이며, 프로젝트명이나 API 서비스명을 명시한다.
- setDescription(): API에 대한 전반적인 설명을 작성한다. 이 API가 무슨 일을 하는 지 어떤 서비스인지에 대한 간략한 소개를 제공한다. 
- setVersion(): API 명세서의 버전을 정의한다. API가 업데이트될 때마다 버전을 관리하며 호환성 및 변경사항을 추적할 수 있다. 
- addServer(): API가 실행되는 서버 URL을 설정한다. 개발 환경뿐만 아니라 스테이징, 프로덕션 등 여러 환경의 서버를 추가할 수 있러서 환경별로 API 테스트가 가능하다. 


### 3. main.ts에 적용
```typescript
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { APIDocumentationConfig } from './config/swagger.config';


async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  APIDocumentationConfig.setupSwagger(app);
  
  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();

```

### 4. 설정 확인
서버 실행 후 브라우저에서 다음 URL로 접속해 Swagger UI를 확인할 수 있다. 
```
http://localhost:3000/api-docs
```
<img width="395" alt="스크린샷 2025-07-07 오후 7 05 50" src="https://github.com/user-attachments/assets/49b83cf5-8c6f-4df5-8951-6d3f3cdc60b8" />

## 🧩 향후 적용 예정 사항
> API 개발이 진행되면서 다음 내용들을 단계적으로 추가하고 문서 업데이트 예정이다. <br/>
> Swagger 적용 부분 또한 추가적으로 업데이트 될 수 있다. 
- [x] Swagger 기본 세팅하기
- [ ] DTO 기반 자동 문서화
- [ ] 컨트롤러 문서화 
- [ ] 응답 타입 문서화 
- [ ] 인증 관련 문서화 
