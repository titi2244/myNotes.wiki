* Java 와 전혀 다른 언어 입니다. Java 기준으로 해석 하지 마세요.  
 
* JIT-compiler형 언어로 first-class functions를 지원 합니다.  
  - Just-In-Time compilation : Interpreter 방식과 정적컴파일 방식의 혼합으로, 실행 시점에 인터프리터 방식으로 기계어를 생성하면서 그 코드를 캐싱하여 같은 함수가 여러 번 불릴 때 매번 기계어 코드 생성을 방지 합니다. 
  - first-class function : 함수를 변수처럼 취급 하는것을 말합니다.  
```javascript
     const foo = function() {
        console.log("foobar");
     }
     // Invoke it using the variable
     foo();
```
  * 
* 프로토타입 기반의 다중 패러다임 스크립팅 언어 입니다.
* 현재(2019.1) 브라우져 버젼은 ECMAScript5.1 기준 입니다.  

