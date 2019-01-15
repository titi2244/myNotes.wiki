#### module  
  - 선언 : export  
  - 사용 : import  

#### let  
- {}등의 해당 변수가 선언된 scope내에서만 유효합니다.  
- hoisting 되지 않습니다.

#### const  
- 선언과 동시에 초기화 되어야 합니다.  

#### template literal  
  ```javascript
  var name = "sunny";
  var message = "hi!!${name}."; // hi!!sunny.
  ```
#### default parameter  
  ```javascript
  var volume = (l, w=3, h=4) => (l*w*h);
  volumn(2); //24
  ```
#### spread operator  
- apply 대신하여 전개 연산자를 사용 할 수 있습니다.  
  * function myFunction(x,y,z){}  
  * var array = [0,1,2];  
  * myFunction(...array);  
- 배열 복사에 사용 할 수 있습니다.  
  * var orginalArray = [1,2,3];  
  * var copiedArray = [...originalArray]; //[1,2,3,4]  
- 배열의 결합에 사용 할 수 있습니다.  
  * var orginalArray = [1,2,3];  
  * var copiedArray = [0,...originalArray,4]; //[0,1,2,3,4]  
- 객체 결합에 사용 할 수 있습니다.
  * const Person = {name:'sunny', gender:'femail'};
  * const Tools = {computer:'Mac', editor:'Code'};
  * const Summary = {...Persion, ...Tools}; //  {computer:'Mac', editor:'Code', gender:'femail',name:'sunny'}  

#### Arrow function  
- function 키워드 대신 사용 할 수 있습니다.  
- 한줄 구문으로 이루어졌을경우 {}생략 가능하며 암묵적으로 return을 수행 합니다.  
- 익명 함수이므로 메소드 함수가 아닌 곳에 적합합니다. 또한 생성자로 사용 할 수 없습니다.  
  * const inputs = [1,2,3];  
  * console.log(inputs.map(x=>x*x)); // Array[1,4,9]  

  


  
