## 📔 Storybook은 무엇일까?
Storybook은 디자인 시스템을 관리하고, 개발과 디자인 간 협업 및 문서화 그리고 테스트까지 도와주는 프론트엔드 UI 개발 플랫폼이다.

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

## Storybook 사용 방법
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
  component: Button, // 대상 컴포넌트
  args: { // 기본 prop 값
    label: '클릭',
  },
};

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

### addons 기능
- @storybook/addon-docs: 문서 자동화
- @storybook/addon-controls: props 시각적 제어
- @storybook/addon-actions: 이벤트 로그 추적
- @storybook/addon-a11y: 접근성 검사
- @storybook/testing-react: React Testing Library 연동
- msw-storybook-addon: API mocking 가능