## Immediately-Invoked Function Expression(IIFE)

### IIFE ?
> 즉시실행함수 표현식  
> 함수의 선언과 동시에 바로 실행되도록 작성하것

### 형태  
```javascript
 (function foo () {}) ();
```

### 왜 ?
> 글로벌 스코프(window) 를 오염시키지 않기 위해서  
> 즉 라이브러리를 만들 때 사용자 or 다른 라이브러리와  
> 이름이 충돌하는 것을 막기 위해서 입니다.

