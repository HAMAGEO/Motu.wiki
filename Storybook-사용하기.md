## 📔 Storybook은 무엇일까?
`Storybook`은 UI 컴포넌트를 독립적으로 개발, 테스트, 문서화할 수 있는 도구다.

> React, Vue, Svelte 등 다양한 프레임워크에서 UI 컴포넌트를 앱과 분리된 환경에서 하나씩 만들어보고 조정해보고 설명도 붙일 수 있게 하는 도구이다.

### Story란?

Story는 하나의 UI 컴포넌트가 특정 상태/구성으로 렌더링 되는 예시이다.

### Storybook의 목적
1. 컴포넌트 단위 개발: 컴포넌트를 앱에 사용하기 전, 독립적으로 테스트 및 디자인 확인이 가능하다.
2. 디자인 시스템: 버튼, 카드 등 재사용 가능한 UI 라이브러리를 일관되게 관리한다.
3. 비주얼 테스트: 잘못된 UI 변화를 감지할 수 있다.
4. 문서 자동 생성: prop, 이벤트, 상태 등을 자동 문서화해서 디자이너, 기획자와 공유할 수 있다.
5. 협업: 디자이너, 기획자는 Storybook을 보고 피드백할 수 있다.

### Storybook의 docs
> Storybook에서 각 컴포넌트를 문서화하는 기능이다. 

컴포넌트에 어떤 상태가 있다만을 보여주는 것이 아닌, prop, default, 이벤트 발생, 예시 등을 정리해서 보여줄 수 있다.

**대표적 기능**
- Props 자동 테이블 생성
- Controls UI 제공
- Description/Docs Page 자동 생성
- MDX(Markdown+JSX)로 설명 추가

## 🔖 Storybook 사용 방법
### 기본 폴더 구조
```
src/
  components/
    Button/
      Button.tsx
      Button.stories.tsx
```
### 기본 Story 작성하기
```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Components/Button', // Storybook에서 보여질 경로
  component: Button,          // 대상 컴포넌트
  args: {                     // 기본 prop 값
    label: '클릭',
  },
};

// export default에 기반 컴포넌트를 정의
export default meta;

type Story = StoryObj<typeof Button>; // 하나의 컴포넌트 상태

export const Default: Story = {};

export const Large: Story = {
  args: { size: 'large' },
};

export const Primary: Story = {
  args: { variant: 'primary' },
};
```

> StoryObj<T>는 Storybook 7에 도입된 타입 안전한 스토리 객체 정의 도구이다.

### addons 기능
- @storybook/addon-docs: 문서 자동화
- @storybook/addon-controls: props 시각적 제어
- @storybook/addon-actions: 이벤트 로그 추적
- @storybook/addon-a11y: 접근성 검사
- @storybook/testing-react: React Testing Library 연동
- msw-storybook-addon: API mocking 가능

## 🪴 어떻게 잘 활용할 수 있을까?

### 1. play() 함수
> @storybook/test 환경에서 사용하며, **실제 유저 동작을 자동 시뮬레이션할 수 있게 해주는 테스트 함수**이다.

**사용 예시**
- 클릭, 타이핑 등 유저 동작을 테스트하고 싶을 때
- 비주얼 테스트 자동화할 때
- 클릭 시 상태 변화를 확인할 때
- 버튼을 누르면 모달이 열리는지 확인할 때
- 로그인 폼을 입력하고 제출하는 것까지의 흐름을 확인할 때

```tsx
import { userEvent, within } from '@storybook/testing-library';
import { expect } from '@storybook/jest';
import { Button } from './Button';

export default {
  component: Button,
};

export const ClickTest = {
  args: {
    label: '클릭',
  },
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    const button = await canvas.getByRole('button');
    
    await userEvent.click(button);
    expect(button).toHaveTextContent('다시 클릭');
  },
};
```

> Storybook UI에서 해당 스토리를 클릭하게 되면 실행된다.

- canvasElement: 스토리가 렌더된 실제 DOM 루트
- within(canvasElement): 해당 DOM 안에서 getByRole, getByText를 쓸 수 있도록 설정
- userEvent.click(button): within()으로 DOM 안의 button을 가져와 해당 button 클릭을 시뮬레이션
- expect(button).toHaveTextContent('다시 클릭'): 버튼 안에 '클릭'이라는 글자가 사용자가 클릭 후 '다시 클릭'으로 변경되었는지 검사

### 2. parameters
> Story 별로 렌더링 방식, 레이아웃, 배경, 뷰포트 등 Storybook UI 동작을 제어할 수 있는 설정 값이다.

**사용 시기**
- 특정 Story만 배경을 어둡게 하고 싶을 때
- 레이아웃을 중앙 정렬하거나 전체 화면으로 보여주고 싶을 때
- play() 테스트용 뷰포트를 다르게 하고 싶을 때

```tsx
export const DarkBackground = {
  args: { label: 'Dark Mode' },
  parameters: {
    layout: 'centered',
    backgrounds: {
      default: 'dark', 
    },
    docs: {
      description: {
        story: '다크모드 버튼 스타일',
      },
    },
  },
};
```

**주요 키**
- layout: Story의 UI 배치 방식을 설정
- backgrounds.default: Storybook 배경 테마를 설정하는데 미리 설정해둔 이름을 사용
- viewport.defaultViewport: 특정 뷰포트에서 Story를 실행 (모바일, 태블릿 등)
- docs.description.story: 스토리 상단에 설명 텍스트 붙이기

### 3. decorators
> 컴포넌트를 감싸는 Wrapper 함수로 특정 Story 또는 전체 Story에 공통적으로 적용할 Provider, 스타일, 레이아웃 등을 설정한다.

**사용 예시**
- ThemeProvider, ReactQuery 등과 같은 Context Provider가 필요한 경우
- 특정 layout, margin, container를 공통적으로 씌우고 싶은 경우
- dark mode, global state 등이 필요한 Storybook 구성

``` tsx
export const ThemedButton = {
  decorators: [
    (Story) => (
      <ThemeProvider theme={darkTheme}>
        <Story />
      </ThemeProvider>
    ),
  ],
  args: { label: '다크 테마' },
};
```
> ThemedButton은 default export에 정의된 컴포넌트를 기반으로 한 하나의 Story이다.

- decorators는 배열이고, 각각은 Story 컴포넌트를 감싸는 함수
- ThemeProvider, GlobalStyle 등을 내부에 추가해 Storybook에서 앱과 동일한 컨텍스트 제공