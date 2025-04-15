# 📁 컴포넌트 계층 구조 설계

## 🧱 전체 컴포넌트 계층 시각화

```
MainPage
├── Header
│   ├── LogoButton
│   ├── MonthNavigator
│   │   ├── SwipePrevPageDate
│   │   └── SwipeNextPageDate
│   └── TabSelector
└── TabView
    ├── FinancialRecords
    │   ├── FormBox
    │   │   ├── RegDateBox
    │   │   ├── AmountBox
    │   │   ├── ContentsBox
    │   │   ├── MethodBox
    │   │   ├── ClassificationBox
    │   │   └── RegisterButtonBox
    │   └── FinancialRecordsBoard
    │       ├── BoardHeaderWrapper
    │       └── RecordsListWrapper
    ├── FinancialCalandar
    │   ├── CalendarGrid
    │   ├── DayBox[]
    │   └── MonthlySummaryBar
    └── FinancialStatistic
        ├── MonthlySummary
        ├── CategoryList
        ├── SpendingTrendGraph
        └── DetailList


```

# 📁 프로젝트 폴더 구조 및 컴포넌트 역할

Wise Wallet 프로젝트는 **UI 기반으로 폴더를 구성**하였으며, 각 탭 뷰(내역, 달력, 통계)를 중심으로 컴포넌트를 나누어 직관적인 구조와 유지보수를 목표로 하고 있습니다.

---

## 📂 /src

```bash
/src
  /pages
  /layouts
  /views
  /components
    /common
  /contexts
  /hooks
  /utils
```

---

## 📄 /pages
- 유저가 직접 들어가는 “화면 단위”

| 파일명         | 설명                                                            |
|----------------|-----------------------------------------------------------------|
| MainPage.jsx   | 전체 앱을 감싸는 상위 컴포넌트입니다. Header, TabSelector, TabView 등을 포함합니다. |

---

## 📄 /layouts
- 화면의 뼈대, 즉 공통된 UI 레이아웃 컴포넌트들이 위치

| 파일명             | 설명                                                        |
|--------------------|-------------------------------------------------------------|
| Header.jsx         | 앱 상단의 공통 헤더입니다. 로고, 연월, 탭 전환 기능을 포함합니다. |
| MonthNavigator.jsx | 이전/다음 달로 이동하는 버튼 영역입니다.                      |
| TabSelector.jsx    | '내역 / 달력 / 통계' 탭을 전환하는 UI입니다.                   |

---
##  📁 /views
- 각각의 탭 또는 페이지 안에서 보여지는 실제 콘텐츠 컴포넌트

### 📁 /views/RecordsView

| 파일명               | 설명                                                       |
|----------------------|------------------------------------------------------------|
| RecordsView.jsx      | 수입/지출 내역 전체 화면입니다. 입력 영역과 내역 리스트로 구성됩니다. |
| FormBox.jsx          | 입력 폼 전체를 감싸는 컴포넌트입니다.                        |
| RegDateBox.jsx       | 날짜 입력 필드 (기본값: 오늘).                              |
| AmountBox.jsx        | 금액 입력 필드 (3자리 쉼표 적용).                           |
| ContentsBox.jsx      | 항목 설명 필드 (최대 32자).                                 |
| MethodBox.jsx        | 결제수단 선택 드롭다운입니다.                                |
| ClassificationBox.jsx| 수입/지출 카테고리 드롭다운입니다.                           |
| RegisterButtonBox.jsx| '확인' 버튼 (유효성 검사 후 활성화).                        |
| RecordsBoard.jsx     | 입력된 내역 리스트 전체 영역입니다.                          |
| BoardHeaderWrapper.jsx | 리스트 상단의 총 수입/지출 표시 및 필터 영역입니다.        |
| RecordsListWrapper.jsx | 실제 내역이 리스트업되는 부분입니다.                      |
| RecordItem.jsx       | 하나의 수입/지출 항목 컴포넌트. 수정/삭제 기능 포함.         |

---

### 📁 /views/CalendarView

| 파일명               | 설명                                                         |
|----------------------|--------------------------------------------------------------|
| CalendarView.jsx     | 달력 뷰 전체 컴포넌트입니다.                                   |
| CalendarGrid.jsx     | 달력 격자를 렌더링하는 그리드 컴포넌트입니다.                   |
| DayBox.jsx           | 각 날짜 셀입니다. 일별 수입/지출 요약이 포함됩니다.              |
| MonthlySummaryBar.jsx| 월별 총 수입/지출/합계를 하단에 표시합니다.                     |

---

### 📁 /views/StatisticView

| 파일명               | 설명                                                           |
|----------------------|----------------------------------------------------------------|
| StatisticView.jsx    | 통계 화면 전체 컴포넌트입니다.                                    |
| MonthlySummary.jsx   | 이달의 총 지출 요약을 표시합니다.                                 |
| CategoryList.jsx     | 카테고리별 지출 비율 리스트입니다.                                 |
| SpendingTrendGraph.jsx | 최근 6개월간 지출 추이를 나타내는 그래프입니다.                 |
| DetailList.jsx       | 선택된 카테고리의 상세 지출 내역입니다.                            |

---

## 📁 /components/common
- 버튼, 드롭다운, 인풋, 모달 등 재사용 가능한 UI 컴포넌트들

| 파일명     | 설명                                             |
|------------|--------------------------------------------------|
| Button.jsx | 재사용 가능한 버튼 컴포넌트입니다.               |
| Dropdown.jsx | 커스텀 드롭다운 UI입니다.                      |
| Modal.jsx  | 모달 UI. 결제수단 추가/삭제에 사용됩니다.        |
| Input.jsx  | 공통 인풋 컴포넌트입니다.                         |

---

## 📁 /contexts
- 	React Context API를 사용해서 만든 전역 상태 관리

| 파일명         | 설명                                                     |
|----------------|----------------------------------------------------------|
| MonthContext.js| 전역적으로 현재 선택된 연/월을 관리합니다.               |
| TabContext.js  | 현재 활성화된 탭('내역', '달력', '통계') 상태를 관리합니다. |

---

## 📁 /hooks
- useModal, useFormBox, useFetchMonthData 같은 커스텀 훅

| 파일명         | 설명                                                       |
|----------------|------------------------------------------------------------|
| useModal.js    | 모달 열고 닫기 상태를 관리하는 커스텀 훅입니다.            |
| useFormBox.js  | FormBox의 입력 값과 유효성 상태를 관리합니다.             |

---

## 📁 /utils
- 포맷팅 함수, 유효성 검사, 날짜 계산 등 순수 유틸리티 함수

| 파일명             | 설명                                                    |
|--------------------|---------------------------------------------------------|
| formatCurrency.js  | 숫자에 쉼표를 추가하여 금액 형식으로 변환합니다.         |
| validateFormData.js| 입력 폼의 유효성 검사를 위한 함수입니다.                |


## 📌 참고 사항
	•	공통 UI 컴포넌트는 /common 폴더에 모아 재사용성을 높였습니다.
	•	복잡한 상태 로직은 커스텀 훅(/hooks)으로 분리하여 로직과 UI를 명확히 구분했습니다.
	•	탭 전환, 월 변경 등 글로벌 상태는 /contexts에서 관리하도록 설계했습니다.

⸻