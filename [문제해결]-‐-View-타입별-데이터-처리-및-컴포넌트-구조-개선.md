
# View 타입별 데이터 처리 및 컴포넌트 구조 개선

## 목차

1. [배경](#1-배경)
2. [초기 시도와 문제점](#2-초기-시도와-문제점)
3. [개선 방향: prop 하나로 통일](#3-개선-방향-prop-하나로-통일)
4. [더 깊이 있는 구조 고민: MediaSection의 역할](#4-더-깊이-있는-구조-고민-mediasection의-역할)
5. [구조 개선 대안](#5-구조-개선-대안)
6. [Pagination 등 공통 로직 관리](#6-pagination-등-공통-로직-관리)
7. [최종 설계 요약](#7-최종-설계-요약)
8. [도입하면서 느낀 점](#8-도입하면서-느낀-점)

---

## 1. 배경

- **Grid View**
  - 필요한 데이터: 언론사 id, 로고 이미지, 구독 여부
  - 데이터 구조가 단순함
- **List View**
  - 카테고리별로 약 90개의 언론사 정보 필요
  - 각 언론사: id, 이름, 로고, 시간, 메인 뉴스, 서브 뉴스 등 복합적인 데이터

➡️ **문제**: View 타입마다 요구되는 데이터 구조와 양이 다르다.

하나의 데이터로 처리하면 불필요한 데이터가 함께 전달되어 비효율.

---

## 2. 초기 시도와 문제점

### 시도

```jsx
return <ViewComponent listData={listData} gridData={gridData} />;
```

### 문제점

- 데이터가 불필요하게 중복 전달됨
- prop 인터페이스가 복잡하고 사용성 저하
- 컴포넌트 재사용성 떨어짐

---

## 3. 개선 방향: prop 하나로 통일

### 개선

```jsx
<MediaSection
  viewType={viewType}
  data={viewType === 'grid' ? gridData : listData}
/>
```

### 효과

- `data` prop 하나로 인터페이스 통일
- 컴포넌트 재사용성 향상
- 데이터 전달 명확화

---

## 4. 더 깊이 있는 구조 고민: MediaSection의 역할

### 발견된 문제

- MediaSection 이 모든 상태와 핸들러를 각 View 컴포넌트로 전달하는 구조
- **불필요한 prop 전달**
  - 사용하지 않는 prop 까지 전달
  - 불필요한 렌더링 발생
- View 컴포넌트가 받은 데이터를 다시 파싱해야 하는 비효율

---

## 5. 구조 개선 대안

### 방법 1: MediaSection 에서 모든 상태와 핸들러 전달 (포기)

- 중간 계층이 역할을 모아 관리
- ❌ 불필요한 prop 전달 및 복잡도 증가

### 방법 2: MediaSection 에서 컴포넌트 조건부 분기 (채택)

```jsx
{viewType === 'grid' ? (
  <GridViewContainer ...props />
) : (
  <ListViewContainer ...props />
)}
```

- ✅ 필요한 상태와 핸들러만 전달
- ✅ 불필요한 렌더링 줄임
- ✅ Container 별로 컴포넌트 역할 명확화

**결론**

→ 방법 2 채택: 컴포넌트별 책임이 분명해지고, 구조가 깔끔해졌다.

---

## 6. Pagination 등 공통 로직 관리

- 초반에는 MediaSection 에서 관리했지만, View 별 요구사항이 다름.
- **ListView**
  - 무한 캐러셀
  - 자동/수동 모두 동작
- **GridView**
  - 자동 없음
  - 4페이지가 끝
  - 처음/마지막 페이지에서 캐러셀 버튼 숨김

**결론**

- Container 컴포넌트에서 각자의 pagination 상태와 로직을 자체 관리
- 각 뷰의 동작을 명확히 분리
- Container 가 뷰의 특성을 완전히 이해하고 제어하는 구조로 정리

---

## 7. 최종 설계 요약

### 구조

```
Media (데이터 fetch + viewType 상태 관리)
 └─ MediaSection (viewType 에 따라 분기)
      ├─ ListViewContainer (상태 관리 + 데이터 가공 + pagination)
      │    └─ ListView (순수 렌더링)
      └─ GridViewContainer (상태 관리 + 데이터 가공 + pagination)
           └─ GridView (순수 렌더링)
```

### 원칙

- **Container 컴포넌트**
  - 상태 관리
  - 데이터 가공
  - pagination 등 뷰 별 로직 관리
- **View 컴포넌트**
  - 순수 렌더링 전용
- **MediaSection**
  - 컴포넌트 분기만 담당, 상태/로직은 Container 로 위임
- GridView 도 ListView 와 동일한 패턴으로 일관성 유지

### 디렉토리 구조 예시

```
/components
  /Media
    Media.jsx
    MediaSection.jsx
    /ListView
      ListViewContainer.jsx
      ListView.jsx
    /GridView
      GridViewContainer.jsx
      GridView.jsx
```

---

## 8. 도입하면서 느낀 점

- prop 하나로 통합하면서 인터페이스가 간결해졌고, 컴포넌트 사용성이 좋아졌다.
- Container 패턴으로 역할과 책임을 분리하면서 View 컴포넌트를 순수 렌더링 컴포넌트로 유지할 수 있었다.
- MediaSection 은 컴포넌트 분기 역할만 담당하도록 최소화하여, Container 가 상태와 데이터 관리를 책임지도록 개선.
- 확장성 면에서도 유리해져, 새로운 뷰 타입이나 기능이 추가되어도 Container 레벨에서만 관리하면 View 컴포넌트는 수정이 필요 없게 되었다.

### ✅ 깨달은 점 1: Middleware 한계 → Custom Hook 분리

- Pagination, 상태 관리, 프로그레스바 등의 로직이 Container 에 몰리면서 MediaSection 이 점점 무거워지는 한계가 있었다.
- 이를 해결하기 위해 **useModal**, **useCarousel** 등의 **커스텀 훅을 도입**하여 로직과 상태 관리를 분리했다.
- 미들웨어(Container) 만으로 모든 문제를 해결하려 하지 않고, 필요에 따라 **커스텀 훅으로 책임을 나누는 것이 효과적**이라는 걸 깨달았다.
- 결과적으로 **컴포넌트 → Container → Custom Hook** 구조로 유지보수성과 재사용성을 높일 수 있었다.

### ✅ 깨달은 점 2: Pagination 은 Container 가 책임져야 한다

- ListView 와 GridView 가 페이지네이션 요구사항이 달랐다.
- 초기에는 MediaSection 에서 내려줬지만, 뷰 별로 맞춤형 로직이 필요했다.
- **ListView**
  - 무한 캐러셀
  - 자동/수동 동작 모두 필요
- **GridView**
  - 자동 없음
  - 최대 4페이지
  - 첫/마지막 페이지에서 버튼 비활성화
- 결국 **Container 컴포넌트에서 각각의 pagination 상태와 로직을 자체적으로 관리**하도록 변경했다.
- Container 가 뷰의 특성을 이해하고 제어하는 구조로 완성.

### 📌 최종 교훈

- 컴포넌트는 순수하게 렌더링
- Container 는 데이터 흐름, 상태 관리, pagination 로직 담당
- 복잡한 로직은 Custom Hook 으로 분리
- MediaSection 은 컴포넌트 분기만 담당
- "Middleware 가 정답이 아니라 상황에 따라 Container / Hook 조합으로 구조를 유연하게 잡는다"
- 구조가 명확하면 협업과 코드 리뷰 시 이해도 및 생산성이 크게 향상된다

---

## 마치며

프로젝트가 점차 복잡해지면서 **책임 분리**, **유지보수성**, **확장성** 을 고려한 구조를 고민하고 개선해 왔다.

현재 설계는 앞으로 새로운 기능 추가나 요구사항 변경에도 잘 대응할 수 있으며, 팀원들이 빠르게 이해하고 함께 개선해 나갈 수 있는 기반이 되었다.

---

