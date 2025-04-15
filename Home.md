# 📁 컴포넌트 계층 구조 및 폴더 구조 설계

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



⸻

## 🗂 폴더 구조 설계
```
/src
  /components
    /MainPage
      Header.jsx
      TabView.jsx
      MonthNavigator.jsx
      TabSelector.jsx
    /FinancialRecords
      FinancialRecords.jsx
      FormBox.jsx
      RegDateBox.jsx
      AmountBox.jsx
      ContentsBox.jsx
      MethodBox.jsx
      ClassificationBox.jsx
      RegisterButtonBox.jsx
      FinancialRecordsBoard.jsx
      BoardHeaderWrapper.jsx
      RecordsListWrapper.jsx
      RecordItem.jsx
    /FinancialCalandar
      FinancialCalandar.jsx
      CalendarGrid.jsx
      DayBox.jsx
      MonthlySummaryBar.jsx
    /FinancialStatistic
      FinancialStatistic.jsx
      MonthlySummary.jsx
      CategoryList.jsx
      SpendingTrendGraph.jsx
      DetailList.jsx
    /common
      Button.jsx
      Dropdown.jsx
      Modal.jsx
      Input.jsx
  /hooks
    useModal.js
    useFinancialData.js
  /contexts
    MonthContext.js
    TabContext.js
  /utils
    formatCurrency.js
    validateInput.js
```




⸻

## 📌 참고 사항
	•	공통 UI 컴포넌트는 /common 폴더에 모아 재사용성을 높였습니다.
	•	복잡한 상태 로직은 커스텀 훅(/hooks)으로 분리하여 로직과 UI를 명확히 구분했습니다.
	•	탭 전환, 월 변경 등 글로벌 상태는 /contexts에서 관리하도록 설계했습니다.

⸻