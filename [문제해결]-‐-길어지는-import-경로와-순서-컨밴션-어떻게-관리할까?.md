
# 길어지는 import 경로와 정렬 문제 해결 과정 (Vite + React + ESLint)

## 1. 배경

컴포넌트를 세분화하면서 import 경로가 점점 길어졌고, import 순서도 파일마다 달라져 가독성이 크게 떨어지는 문제가 있었다.

목표는 명확했다.

- `@/components/...` 형태로 alias 경로 사용
- alias 사용 시에도 자동으로 import 정렬
- 외부 패키지(`@emotion/styled` 등)를 명확히 분리
- 코드 저장 시 자동 정리

## 2. 고려한 방식

### 2.1 Alias 설정

- `vite.config.js`에서 `@`, `@components` 등의 경로 설정
- ES Module 환경에서의 `__dirname` 문제는 `fileURLToPath` + `path.dirname` 조합으로 해결

```jsx
import path from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
      '@components': path.resolve(__dirname, 'src/components'),
    },
  },
});
```

### 2.2 ESLint import 정렬

- `eslint-plugin-import`, `eslint-import-resolver-alias` 사용
- import 그룹: `builtin > external > internal > parent/sibling/index`
- 그룹 간 줄바꿈: `newlines-between` 옵션으로 관리
- `@emotion/**` 는 external 그룹으로 분리 지정

```jsx
'import/order': [
  'error',
  {
    groups: ['builtin', 'external', 'internal', ['parent', 'sibling', 'index']],
    pathGroups: [
      {
        pattern: '@emotion/**',
        group: 'external',
        position: 'before',
      },
      {
        pattern: '@/**',
        group: 'internal',
        position: 'after',
      },
    ],
    newlines-between: 'never',
    alphabetize: {
      order: 'asc',
      caseInsensitive: true,
    },
  },
],
```

## 3. 초기 문제

- `@emotion/styled` 와 `react` 가 같은 external 모듈인데도 서로 다른 그룹으로 분리되어 줄바꿈이 발생.
- 디버깅 시도: `DEBUG=eslint-plugin-import:*` 명령어로 그룹 인식 과정 확인
- 원인: `pathGroups` 설정이 오히려 `@emotion/**` 를 별도 그룹으로 취급하게 만듦.

## 4. 해결 과정

### 실패한 시도

- `position: 'before'` 또는 `after` 변경 → 순서만 바뀌고 줄바꿈 문제 해결 안 됨
- `newlines-between: 'never'` → 줄바꿈은 사라지지만 그룹 간 줄바꿈까지 사라져 가독성 저하

### 최종 해결

- `@emotion/**` 관련 pathGroups **삭제**
- 삭제 후 `@emotion/styled` 가 원래대로 external 그룹으로 자연스럽게 분류되어, `react` 와 함께 그룹화

최종 ESLint 설정:

```jsx
'import/order': [
  'error',
  {
    groups: ['builtin', 'external', 'internal', ['parent', 'sibling', 'index']],
    pathGroups: [
      {
        pattern: '@/**',
        group: 'internal',
        position: 'after',
      },
    ],
    newlines-between: 'always',
    alphabetize: {
      order: 'asc',
      caseInsensitive: true,
    },
  },
],
```

결과적으로 원하는 import 정렬이 완성됨:

1. builtin
2. external (React, Emotion 등)
3. internal (@/components 등)
4. parent/sibling/index (상대 경로)

## 5. 장단점 정리

| 항목 | 장점 | 단점 |
| --- | --- | --- |
| Alias 사용 (`@/components`) | - 경로 간결<br>- 컴포넌트 이동 시 import 수정 최소화 | - 초반 환경 설정 필요<br>- 일부 툴 호환성 검토 필요 |
| ESLint + import/order | - 코드 일관성 자동화<br>- 저장 시 import 자동 정리 | - 그룹 분류 문제 발생 가능 (emotion처럼) |
| 그룹 줄바꿈 옵션 | - 가독성 향상 | - 설정이 복잡하고 디버깅 필요 |
| 최종 해결법 (emotion pathGroup 삭제) | - 원래 의도한 그룹 정렬 유지<br>- 자연스러운 코드 포맷팅 | - 설정이 명확하지 않으면 다른 패턴 추가 시 혼동 가능 |

## 6. 최종 요약

| 항목 | 결과 |
| --- | --- |
| Alias 적용 | ✅ vite.config.js, eslint.config.js 모두 적용 |
| __dirname 문제 | ✅ `fileURLToPath(import.meta.url)` 로 해결 |
| import 정렬 | ✅ `builtin > external > internal > parent/sibling/index` 유지 |
| Emotion 분리 문제 | ✅ pathGroups 설정 삭제로 해결 |
| 자동 정리 | ✅ VSCode 저장 시 eslint fix 적용 |

## 7. 도입하면서 느낀 생산성 변화

- 새 파일 생성 시, 상대 경로 고민 없이 바로 alias 사용 가능.
- 저장할 때마다 자동으로 정리되어 일관성을 유지하면서 작업 흐름이 끊기지 않음.
- 현재는 작은 프로젝트이며, 폴더 구조가 깊지 않아 큰 생산성 변화를 느끼진 못했지만, 대규모 리팩토링이나 컴포넌트 이동 시 import 수정 부담이 거의 없어질 거라 판단됨.
- 초기 설정이 다소 번거롭지만, 프로젝트가 커질수록 투자 대비 효과가 크다는 것을 실감.

---
