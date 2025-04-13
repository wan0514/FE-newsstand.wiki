
# ⏳ Progress Bar 무한 진행 이슈 분석 및 해결 과정

## 1. 문제 상황

프로그레스 바 리팩토링 중, 예상치 못한 현상이 발생했다.

- **정상 동작:** 처음에는 progress bar 가 1 → 100까지 천천히 진행됨
- **문제:** 100 이후로 페이지가 비정상적으로 빠르게 넘어감 (폭주)

개발자 도구로 디버깅한 결과, 프로그레스 바가 100에 도달한 뒤에도 **초기화되지 않고 계속 증가**하면서 페이지 전환 함수가 반복 실행되는 문제가 발견됐다.

---

## 2. 원인 분석

### 문제 코드

```jsx
useEffect(() => {
  ref.current = false;

  const progressInterval = setInterval(() => {
    setProgress((prev) => {
      if (prev >= 100 && !ref.current) {
        goToNextPage();
        ref.current = true;
        clearInterval(progressInterval);
        return 0;
      }
      return prev + 0.5;
    });
  }, 100);

  return () => {
    clearInterval(progressInterval);
  };
}, [currentPage, totalPage, currentCategory]);
```

### 현상 요약

- progress 가 100 이상일 때 `goToNextPage()` 실행 후 **초기화가 되지 않음**
- 의도대로라면 progress 가 0 으로 초기화되어 다음 페이지에서 다시 진행돼야 하지만, 초기화 실패
- 결과적으로 progress 가 계속 증가하고, 페이지 이동 함수가 반복 호출됨

### 원인

- **setInterval 내부 클로저가 상태 업데이트를 놓침**
- setInterval 은 예약된 콜백 함수로 진행됨 → 콜백 내의 `prev` 는 *이미 예약된 값* 을 참조
- `useEffect` 의 의존성 배열은 `currentPage`, `totalPage`, `currentCategory` 인데, progress 변경은 포함되지 않음
- 따라서 progress 상태가 변경되어도 useEffect 내부는 갱신되지 않고, stale state 를 참조하게 됨

---

## 3. 흐름 시각화

```
1. progress: 0 → ... → 100
2. if (prev >= 100) 트리거
   - goToNextPage()
   - progress 초기화(return 0)
3. 페이지 전환 → currentPage 변경
4. useEffect 재실행
   - setProgress(0) 없다면?
     - progress = 이전 상태(100) 유지
     - setInterval 내 prev = 예약된 값(100+)
     - 다시 goToNextPage() 호출 → 반복
```

결국, **초기화가 누락**되어 새 useEffect 가 시작될 때 progress 가 여전히 100 상태로 유지되고 있었음.

---

## 4. 해결 방법

### 핵심: useEffect 초기에 progress 를 반드시 초기화해야 함

### 동작하는 코드

```jsx
useEffect(() => {
  setProgress(0); // ✅ 반드시 필요
  ref.current = false;

  const progressInterval = setInterval(() => {
    setProgress((prev) => {
      if (prev >= 100 && !ref.current) {
        ref.current = true;
        goToNextPage();
        return;
      }
      return prev + 50;
    });
  }, 5000);

  return () => {
    clearInterval(progressInterval);
  };
}, [currentPage, totalPage, currentCategory]);
```

### 이유

- `setProgress(0)` 으로 **초기값을 확실히 주입**해야, 새 useEffect 에서 progress 가 0으로 시작
- 그렇지 않으면 이전 상태(progress = 100)를 클로저로 기억하고 재사용하면서 무한 루프

---

## 5. 추가적인 고민

### ❓ 왜 `return prev - 100` 은 안 됐을까?

- `return prev - 100` 은 상태 업데이트 예약일 뿐
- 하지만 `goToNextPage()` 가 먼저 실행되며 currentPage 가 변경
- 새 useEffect 가 호출될 때, progress 의 상태는 아직 반영되지 않은 100 → stale state 참조
- 따라서 새 useEffect 내에서 `setProgress(0)` 으로 **초기화가 선행**되어야 한다

### ❓ useEffect 안에서 `console.log(progress)` 가 예상과 다르게 동작한 이유

- `useEffect` 안에서 console.log 로 찍는 progress 값은 렌더링된 최신 값이 아님
- 클로저에 저장된 stale state 를 참조
- 상태가 변경되더라도 useEffect 내부에서 값이 즉시 반영되지는 않음

---

## 6. 결론

| 시점 | 원인 | 해결 |
|---|---|---|
| 초기 progress = 100 | useEffect 가 progress 상태 변화를 인식하지 못함 | useEffect 시작 시 `setProgress(0)` 으로 초기화 |
| setInterval 내 prev 상태 | 예약된 값(prev)을 참조 → stale state | 상태 갱신을 위해 useEffect 내 초기화 필수 |
| `prev - 100` 시도 | 상태 업데이트가 예약이지만 선행 이벤트에 밀림 | 초기화는 반드시 effect 시작 시점에서 처리 |

---

## ✅ 최종 정리

- **useEffect 진입 시 초기화 필수**
- **setInterval 의 prev 값은 예약된 값이므로 과신하지 말 것**
- **state 업데이트는 예약이라는 점 항상 인지**
- **의존성 배열에 포함되지 않은 state 는 클로저에 갇힌 상태가 된다**

이번 이슈를 통해 useEffect, state 예약 업데이트, 클로저의 동작 방식 등 중요한 React 동작 원리를 깊이 있게 이해할 수 있었다.

---

## 🚀 추가로 리팩토링 할 것

- `useProgressBar` 같은 **커스텀 훅**으로 분리해서 상태/로직 관리 분리
- progress 상태와 페이지 상태의 의존성 분리 및 명확화
- setInterval → 재귀 setTimeout 으로 개선 (더 정확한 타이밍 관리)

---

## 📌 한 줄 요약

> ✅ useEffect 진입 시 progress 초기화 없으면 progress 가 stale state 로 유지되어 무한 루프 발생!
