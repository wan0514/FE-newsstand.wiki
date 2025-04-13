# 📖 프로젝트 개발 Wiki

개발 경험과 고민을 기록한 Wiki입니다.  
디자인 시스템, 컴포넌트 설계, 코드 품질, 기능별 구현 전략까지 한 번에 확인하세요.

---

## 🧭 프로젝트 설계 개요

본 프로젝트는 React 기반 뉴스 스탠드 구현을 목표로 하며,  
기술 스택 선택, Task 분리 전략, 디렉토리 구조 설계까지 모든 결정에 있어 '이유 있는 선택'을 최우선 기준으로 삼았습니다.

> “좋은 선택”은 정답이 아니며, 스스로 내린 선택을 명확히 이해하고 활용하는 것이 가장 중요합니다.

### 🎯 목표
- React 기반 개발 환경 구성
- 도구 선택 시 비교보다는 활용에 집중
- 학습한 도구를 적극적으로 적용

### 🧩 Task 분리 전략
- ✅ 컴포넌트 기반 Task 분리 선택
- 컴포넌트 목록 → 역할 정의 → Task 분리 → 우선순위 설정 → Trello 관리
- Jira 고려했으나 초기 학습 비용과 프로젝트 규모를 감안하여 Trello 선택

> [newsstand trello](https://trello.com/b/COOR7jVN/newsstand)

<img width="1430" alt="스크린샷 2025-04-13 오후 9 50 33" src="https://github.com/user-attachments/assets/8067581b-64e7-4a9d-92fa-5fb002c50b7b" />


### ⚙️ 기술 스택 선택
- 초기: **React + TypeScript + Emotion**
- 최종: **React + JavaScript + Emotion**
- TS 는 대규모 프로젝트에서 효과가 크지만, 현재 프로젝트에서는 학습 분산 방지 차원에서 JS 선택
- Emotion: CSS-in-JS 방식, 커리어 목표와도 부합

### 🗂 디렉토리 구조
- 컴포넌트 기반 구조
- 관심사 분리 (CSoC) 강조
- 디자인 토큰, 글로벌 스타일 분리

```
FE-NEWSSTAND
├── public
├── src
│   ├── assets
│   │   └── icons
│   ├── components
│   │   ├── common
│   │   ├── Header
│   │   ├── Media
│   │   ├── NewsRolling
│   │   ├── Theme
│   │   └── styles
│   ├── App.jsx
│   ├── main.jsx
│   ├── vite-env.d.js
├── index.html
```

---

## 📂 Wiki 목차

### 1. 디자인 시스템
- [Emotion 기반 디자인 시스템 구축 가이드](https://github.com/wan0514/FE-newsstand/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%E2%80%90-%EB%94%94%EC%9E%90%EC%9D%B8-%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%9D%84-%EC%96%B4%EB%96%BB%EA%B2%8C-%EA%B5%AC%EC%B6%95%ED%95%A0%EA%B9%8C%3F)
- [컴포넌트 간 간격 관리 전략](https://github.com/wan0514/FE-newsstand/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%E2%80%90-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EA%B0%84-%EA%B0%84%EA%B2%A9%EC%9D%84-%EC%96%B4%EB%96%BB%EA%B2%8C-%EA%B4%80%EB%A6%AC%ED%95%A0%EA%B9%8C%3F)

### 2. 컴포넌트 설계
- [Badge 컴포넌트 설계 가이드](https://github.com/wan0514/FE-newsstand/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%E2%80%90-TabItem-%EB%82%B4-Badge-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84-%EA%B3%A0%EB%AF%BC%EA%B3%BC-%EA%B2%B0%EC%A0%95)
- [View 타입별 데이터 처리 및 구조 개선](https://github.com/wan0514/FE-newsstand/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%E2%80%90-View-%ED%83%80%EC%9E%85%EB%B3%84-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B2%98%EB%A6%AC-%EB%B0%8F-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0)

### 3. 개발 생산성 / 코드 품질
- [import 경로 관리 및 정렬 가이드](https://github.com/wan0514/FE-newsstand/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%E2%80%90-%EA%B8%B8%EC%96%B4%EC%A7%80%EB%8A%94-import-%EA%B2%BD%EB%A1%9C%EC%99%80-%EC%88%9C%EC%84%9C-%EC%BB%A8%EB%B0%B4%EC%85%98-%EC%96%B4%EB%96%BB%EA%B2%8C-%EA%B4%80%EB%A6%AC%ED%95%A0%EA%B9%8C%3F)

### 4. 기능별 구현 전략
- [롤링 슬라이드 타이밍 문제 해결](https://github.com/wan0514/FE-newsstand/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%E2%80%90-%EB%A1%A4%EB%A7%81-%EC%8A%AC%EB%9D%BC%EC%9D%B4%EB%93%9C-%ED%83%80%EC%9D%B4%EB%B0%8D-%EB%AC%B8%EC%A0%9C-%EB%B0%8F-%ED%95%B4%EA%B2%B0)
- [캐러셀 기능 구현 및 컴포넌트 설계 흐름](https://github.com/wan0514/FE-newsstand/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%EC%BA%90%EB%9F%AC%EC%85%80-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84-%EB%B0%8F-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84)
- [Progress Bar 무한 진행 이슈 분석 및 해결](https://github.com/wan0514/FE-newsstand/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%E2%80%90-Progress-Bar-%EB%AC%B4%ED%95%9C-%EC%A7%84%ED%96%89-%EC%9D%B4%EC%8A%88-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0-%EA%B3%BC%EC%A0%95)

