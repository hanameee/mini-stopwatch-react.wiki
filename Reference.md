# Custom hook

* 자신만의 Hook 만들기: https://ko.reactjs.org/docs/hooks-custom.html

# 랩 기능

* 리스트와 Key: https://ko.reactjs.org/docs/lists-and-keys.html#rendering-multiple-components

# 키보드 조작 기능

* 정리(clean-up)를 이용하는 Effects: https://ko.reactjs.org/docs/hooks-effect.html#effects-with-cleanup
* 함수 컴포넌트 안에 오래된 props나 state가 보이는 이유: https://ko.reactjs.org/docs/hooks-faq.html#why-am-i-seeing-stale-props-or-state-inside-my-function
* useCallback: https://ko.reactjs.org/docs/hooks-reference.html#usecallback

# 최적화

| 이름        | 역할                                                         | 링크                                                         |      |
| ----------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ---- |
| React.memo  | 메모이제이션 된 **리액트 컴포넌트**를 반환한다. (고차 컴포넌트)<br />React.memo에 전달된 컴포넌트는 prop이 변할때만 리렌더 된다. | https://ko.reactjs.org/docs/react-api.html#reactmemo         |      |
| useMemo     | 메모이제이션 된 **연산 값**(함수 실행의 결과)을 반환한다.<br />useMemo에 전달된 함수는 의존성이 변경되었을 때만 다시 실행되어 값을 리턴한다. | https://ko.reactjs.org/docs/hooks-reference.html#usememo     |      |
| useCallback | 메모이제이션 된 **함수**를 리턴한다.<br />useCallback에 전달된 함수는 의존성이 변경되었을 때만 새롭게 생성되어 참조값이 변경된다. | https://ko.reactjs.org/docs/hooks-reference.html#usecallback |      |
