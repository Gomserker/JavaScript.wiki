JavaScript를 활용해 자신이 작성한 HTML을 반응하게 만들 수 있다.  

```html  
<button onclick="call()">button 이름, 나이</button>
```  
위의 경우, "button 이름, 나이" 라는 값을 가진 button이 HTML 페이지에 생성되는데, 여기서 onclick부분을 살펴보면, Java에서 사용하던 메소드 형태를 확인할 수 있다. JavaScript에서도 Java와 마찬가지로 메소드를 생성하고 활용할 수 있다는 소리다. 여기서  
```javascript  
function call(){
    console.log('gom')
    console.log(30)
}
```
메소드를 생성하는 명령어 function을 사용해, call()이라는 메소드를 생성할 수 있다. 위에서는 'gom'이라는 문자열과 30이라는 숫자를 콘솔에 출력하는 기능을 작성했으므로, HTML 페이지에서 [button 이름, 나이] 라는 버튼을 누르면, 콘솔에서 call 메소드에 저장한 gom과 30이라는 정보가 콘솔에 출력되는 것이다.  
다음 예시는 [input]을 통해 입력받은 정보를 활용해 콘솔에 구구단을 출력하는 프로그램이다.  
```html  
<form name="myForm" onsubmit="return printGugudan2()">
        <input name=i1>
        <button>단 출력</button>
    </form>
```
**HTML** 


```javascript  
function printGugudan2(){
    let myInput = document.myForm.i1;
    let myValue = myInput.value;
    // alert(myValue);

    for(let i=1; i<10; i++){
        console.log(`${myValue} x ${i} = ${myValue*i}`)
    }

    myInput.value=""
    myInput.focus()
    return false;
}
```  
**JavaScript**  


HTML에서는 form에서 onsubmit을 통해 printGugudan2()의 값이 반환되도록 작성했다. 그리고 JavaScript에서는  
```javascript  
let myInput = document.myForm.i1;
let myValue = myInput.value;  
```
document의 myForm(ID)에서 i1으로 네이밍된 input을 통해 입력된 값이 변수 myInput에 대입되고, 변수 myInput의 값이 myValue라는 변수에 대입되도록 작성했다. 이 myValue라는 변수를 사용해  
```javascript  
for(let i=1; i<10; i++){
        console.log(`${myValue} x ${i} = ${myValue*i}`)
    }
```
입력받은 myValue 값에 1부터 9까지의 값을 곱한뒤 그 값을 출력하는 프로그램을 작성한 것이다. 이 프로그램을 사용하면 HTML 페이지에서 i1으로 네이밍된 input에 숫자를 입력하고, myForm안에 있는 button을 눌러 submit하면(onsubmit) i1에 입력된 숫자를 value로 받아 printGugudan2() 메소드가 실행된다.  
이런 방식으로 JS 파일을 HTML 페이지에 적용해 반응성 있는 페이지를 구축할 수가 있게 된다.


