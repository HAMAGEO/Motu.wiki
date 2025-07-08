## 🌪️ Winston이란 무엇일까? 
> Winston은 NodeJS를 위한 범용 로깅 라이브러리다. 다양한 전송 방식(transport)을 지원하며, 로그 레벨과 형식을 자유롭게 설정할 수 있어서 대부분의 NodeJS 애플리케이션에서 표준으로 사용된다.

### 주요 특징 
- 다양한 로그 레벨: error, warn, info, http, verbose, debug, silly 레벨이 존재한다. 
- 여러 Transport 지원: 콘솔, 파일, 데이터베이스, 외부 서비스 등 다양한 방식으로 기록할 수 있다. 
- 유연한 포맷팅: JSON, 일반 텍스트, 커스텀 포맷 등을 지원한다.
- 비동기 처리: 고성능 비동기 로깅을 할 수 있다. 
- 프로파일링: 성능 측정 기능이 있다.

### 로깅을 왜 해야할까? 
1. 디버깅과 문제 해결: 로그는 시스템에서 발생하는 오류의 원인을 파악하는 데 핵심적인 역할을 한다. 어떤 단계에서 문제가 발생했는지, 어떤 데이터가 잘못되었는지 정확하게 추적할 수 있다. 
2. 시스템 모니터링: 애플리케이션의 성능과 상태를 실시간으로 파악할 수 있게 해준다. API 응답 시간, 데이터베이스 쿼리 실행 시간, 메모리 사용량 등을 기록해 시스템 성능 저하를 사전에 감지하고 대응할 수 있다. 
3. 보안 감사: 비정상적인 로그인 시도, 권한 없는 API 호출, 데이터 접근 패턴 등을 기록해 보안 위협을 탐지하고 사후 분석 할 수 있다. 특히나 금융 관련 서비스에서는 컴플라이언스를 위해 모든 거래 기록을 로그로 남기는 것이 의무화되어 있다. 
4. 비즈니스 분석: 로그는 사용자 행동 패턴을 파악하고 서비스 개선 방향을 결정하는 데 중요한 데이터 소스가 된다. 어떤 기능이 많이 사용되고, 사용자들이 어떤 지점에서 많이 이탈하는 지 다양한 패턴을 분석해 더 나은 사용자 경험을 제공할 수 있다. 

## ⚙️ Winston 기본 세팅하기
### 1. 설치
```bash
# Winston 관련 패키지 설치
yarn add winston nest-winston
```

### 2. winston 설정 객체 파일 작성 및 의존성 주입

```typescript
// src/config/winston.config.ts
import { utilities } from 'nest-winston';
import * as winston from 'winston';

export const winstonConfig = {
  transports: [
    new winston.transports.Console({
      level: process.env.NODE_ENV === 'production' ? 'info' : 'debug',
      format: winston.format.combine(
        winston.format.timestamp(),
        utilities.format.nestLike('MoTu', {
          prettyPrint: true,
          colors: true,
        }),
      ),
    }),
  ],
};

```

- `transports 배열`: 로그를 어디로 출력할지 정의하는 전송자 목록
    - `winston.transports.Console`: 콘솔로 로그를 출력하는 전송자
- `level 속성`: winston 로그 레벨(error, warn, info 등)
- `format 속성`: 로그의 출력 형식 정의
    - `winston.format.combine()`: 여러 포맷터를 조합하는 메소드로 각 포맷터가 순서대로 적용된다. 
    - `winston.format.timestamp()`: 각 로그에 타임스탬프를 추가한다. 
    - `utilities.format.nestLike()`: nest-winston 패키지에서 제공하는 NestJS 스타일 포맷터
        - 첫 번째 매개변수: 애플리케이션 이름 또는 컨텍스트 이름
        - 두 번째 매개변수: 
            - `prettyPrint: true`: JSON 객체를 보기 좋게 정렬해서 출력하며 객체가 여러 줄로 예쁘게 포맷된다.
            - `colors: true`: 로그 레벨별로 다른 색을 적용한다.



```typescript
// src/app.module.ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { WinstonModule } from 'nest-winston';
import { winstonConfig } from './config/winston.config';
import { LoggingInterceptor } from './common/interceptors/logging.interceptor';

@Module({
  imports: [WinstonModule.forRoot(winstonConfig)],
  controllers: [AppController],
  providers: [AppService, LoggingInterceptor],
})
export class AppModule {}

```
imports에 WinstonModule.forRoot()에 위에서 작성한 설정 파일을 넣어준다. 

설정 후 모든 레벨의 log들을 출력해서 형태를 확인해보았다. 

<img width="606" alt="스크린샷 2025-07-07 오후 11 57 43" src="https://github.com/user-attachments/assets/6fcd0b20-4190-4350-8651-5b9fb642400e" />

이 후 custom interceptor를 작성하고 providers에 추가해주었다.

### 3. custom interceptor 코드 작성
```typescript
// src/common/interceptors/loggin.interceptor.ts
import {
  NestInterceptor,
  Inject,
  CallHandler,
  ExecutionContext,
  Injectable,
} from '@nestjs/common';
import { WINSTON_MODULE_PROVIDER } from 'nest-winston';
import { Logger as WinstonLogger } from 'winston';
import { Observable, tap } from 'rxjs';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  constructor(
    @Inject(WINSTON_MODULE_PROVIDER) private readonly logger: WinstonLogger,
  ) {}

  intercept(
    context: ExecutionContext,
    next: CallHandler<any>,
  ): Observable<any> | Promise<Observable<any>> {
    this.logger.info('Logging interceptor test start');

    return next.handle().pipe(
      tap((data) => {
        this.logger.info('Logging interceptor test end');
      }),
    );
  }
}

```
간단한 logging interceptor 코드를 작성해주었다. 
- `NestInterceptor`: 요청/응답 처리 과정을 가로채는 인터페이스
- `ExecutationContext`: 현재 실행 중인 핸들러의 컨텍스트 정보
- `CallHandler`: 다음 처리 단계로 넘어가는 핸들러
- `tap()`: RxJS 연산자로 데이털르 변경하지 않고 사이드 이펙트만 실행

```typescript
// src/app.controller.ts
import { Controller, Get, UseInterceptors } from '@nestjs/common';
import { AppService } from './app.service';
import { LoggingInterceptor } from './common/interceptors/logging.interceptor';

@Controller()
@UseInterceptors(LoggingInterceptor)
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get()
  getHello(): string {
    return this.appService.getHello();
  }
}

```
app.controller.ts에 `UseInterceptors(LoggingInterceptor)`을 통해서 의존성 인식이 되도록 하고 해당 세팅을 통해 app.controller.ts 속 메소드가 실행되기 전과 후에 LoggingInterceptor이 동작한다. 

<img width="680" alt="스크린샷 2025-07-08 오후 4 20 00" src="https://github.com/user-attachments/assets/13e991c0-4989-4c51-9a18-421a620e15ee" />

## 🧩 향후 적용 방향

> 기본 interceptor 코드를 바탕으로 상황에 맞는 custom interceptor 코드를 작성하여 프로젝트에 맞게 진행할 예정이다.
