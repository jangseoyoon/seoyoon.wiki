#Chapter 04. 함수와 프로토타입 체이닝

##4.1 함수 정의
- 함수 선언문
- 함수 표현식
- Function() 생성자 함수

####4.1.1 함수 리터럴
자바스크립트에서는 함수도 일반 객체처럼 값으로 취급되기 때문에 함수 리터럴을 이용해 함수를 생성할 수 있다. 함수 선언문이나 함수 표현식 방법 모두 함수 리터럴 방식으로 함수를 생성한다.
````java
//함수리터럴을 통한 add()함수 정의
function add(x,y) {
	return x + y;
}
````

####4.1.2 함수 선언문 방식으로 함수 생성하기
함수 선언문 방식으로 정의된 함수의 경우는 반드시 함수명이 정의되어 있어야 한다.

####4.1.3 함수 표현식 방식으로 함수 생성하기
자바스크립트에서는 함수도 하나의 값처럼 취급대기 때문에 함수도 숫자나 문자열처럼 변수에 할당하는 것이 가능하다. 이런 방식으로 함수 리터럴로 하나의 함수를 만들고, 여기서 생성된 함수를 변수에 할당하여 함수를 생성하는 것을 함수 표현식이라고 한다.
````java
var add = function (x,y) {
	return x + y;
};

var plus = add;

console.log(add(3,4)); // (출력값)7
console.log(plus(5,6)); // (출력값)11
````
함수 표현식은 함수 선언문 문법과 거의 유사하지만 함수 표현식 방법에서는 함수 이름이 선택 사항이며, 보통 사용하지 않는다는 것이다.
````java
var add = function sum (x,y) {
	return x + y;
};

console.log(add(3,4)); // (출력값)7
console.log(sum(3,4)); // (출력값)Uncaught ReferenceError: Sum is not defined 에러 발생
````

####4.1.4 Function() 생성자 함수를 통한 함수 생성하기
자바스크립트의 함수도 Function()이라는 기본 내장 생성자 함수로부터 생성된 객체라고 볼 수 있다. 앞에서 설명한 함수 선언문이나 함수 표현식 방식도 결국엔 내부적으로는 Fucntion() 생성자 함수로 함수가 생성된다고 볼 수 있다.
````
new Function (arg1,arg2, ..., argN, functionBody)

* arg1, arg2, ..., argN - 함수의 매개변수
* functionBody - 함수가 호출될 때 실행될 코드를 포함한 문자열
````
````java
var add = new Function('x','y','return x+y');
console.log(add(3,4)); // (출력값)7
````

####4.1.5 함수 호이스팅
함수가 자신이 위치한 코드에 상관없이 함수 선언문 형태로 정의한 함수의 유효 범위는 코드의 맨처음부터 시작한다.
함수 호이스팅이 발생하는 원인은 자바스크립트의 변수 생성과 초기화의 작업이 분리돼서 진행되기 때문이다.
````java
add(2,3); // 5

//함수 선언문 형태로 add() 함수 정의
function add(x,y) {
	return x + y;
}

add(3,4); // 7
````

##4.2 함수 객체 : 함수도 객체다
####4.2.1 자바스크립트에서는 함수도 객체다.
자바스크립트에서는 함수도 객체다. 즉, 함수의 기본 기능인 코드 실행뿐만 아니라, 함수 자체가 일반 객체처럼 프로퍼티들을 가질 수 있다는 것이다.

##4.2 함수 객체: 함수도 객체다
###4.2.1 자바스크립트에서는 함수도 객체다
함수의 기본 기능인 코드 실행뿐만 아니라, 함수 자체가 일반 객체처럼 프로퍼티들을 가질 수 있다.
````java
//함수 선언 방식으로 add()함수 정의
function add(x,y) {
	return x+y;
}

//add() 함수 객체에 result, status프로퍼티 추가
add.result = add(3,2);
add.status = 'OK';

console.log(add.result);	//(출력값)5
console.log(add.status);	//(출력값)'OK'
````

###4.2.2 자바스크립트에서 함수는 값으로 취급된다
자바스크립트에서 함수는 객체이기 때문에 함수도 일반 객체처럼 취급될 수 있다.
````
- 리터럴에 의해 생성
- 변수나 배열의 요소, 객체의 프로퍼티 등에 할당 기능
- 함수의 인자로 전달 가능
- 함수의 리턴값으로 리턴 가능
- 동적으로 프로퍼티를 생성 및 할당 가능
````
이와 같은 특징이 있으므로 자바스크립트에서는 함수를 일급객체라고 부른다.
따라서 함수를 변수나 객체, 배열 등에 값으로도 저장할 수 있으며, 다른 함수의 인자로 전달한다거나 함수의 리턴값으로도 사용 가능하다.

####4.2.2.1 변수나 프로퍼티의 값으로 할당
````java
//변수에 함수 할당
var foo = 100;
var bar = function () { return 100; };
console.log(bar());		//(출력값)100

//프로퍼티에 함수 할당
var obj = {};
obj.baz = function () { return 200; }
console.log(obj.baz());		//(출력값)200
````

####4.2.2.2 함수 인자로 전달
````java
//함수 표현식으로 foo() 함수 생성
var foo = function(func) {
	func();		// 인자로 받은 func() 함수 호출
};

//foo() 함수 실행
foo(function() {
	console.log('Function can be used as the argument.');
});
````
````java
//출력결과
Function can be used as the argument.
````

####4.2.2.3 리턴값으로 활용
````java
//함수를 리턴하는 foo() 함수 정의
var foo = function() {
	ruturn function () {
    	console.log('this function is the return value.')
    };
};

var bar = foo();
bar();
````
````java
//출력결과
this function is the return value.
````

###4.2.3 함수 객체의 기본 프로퍼티
자바스크립트에서 함수 역시 객체라는 것은 함수 역시 일반적인 객체의 기능에 추가로 호출됐을 때 정의된 코드를 실행하는 기능을 가지고 있다.
또한, 일반 객체와는 다르게 추가로 함수 객체만의 표준 프로퍼티가 정의되어 있다.
````java
function add(x,y) {
	return x+y;
}

console.dir(add);
````
ECMA5 스크립트 명세서에는 모든 함수가 length와 prototype 프로퍼티를 가져야 한다고 기술하고 있다.
name 프로퍼티는 함수의 이름을 나타낸다. 예제에서는 함수명이 add이지만, 만약 이름이 없는 익명 함수라면 name 프로퍼티는 빈 문자열이 된다.
caller 프로퍼티는 자신을 호출한 함수를 나타낸다. 예제에서는 add() 함수를 호출하지 않았으므로, null값이 나왔다.
arguments 프로퍼티는 함수를 호출할 때 전달된 인자값을 나타낸다. add() 함수가 호출된 상태가 아니므로 null 값이 출력됐다.
_proto_프로퍼티는 [[Prototype]]의 내부 프로퍼티이다. add() 함수 역시 자바스크립트 객체이므로 [[Prototype]] 프로퍼티(_proto_프로퍼티)를 가지고 있고 이를 통해 자신의 부모 역할을 하는 프로토타입 객체를 가리킨다.
ECMA 표준에서는 add()와 같이 함수 객체의 부모 역할을 하는 프로토타입 객체를 Function.prototype 객체라고 명명하고 있으며, 이것 역시 함수 객체라고 정의하고 있다. 

####4.2.3.1 length 프로퍼티
함수 객체의 length 프로퍼티는 앞서 설명했듯이 ECMAScript에서 정한 모든 함수가 가져야 하는 표준 프로퍼티로서, 함수가 정상적으로 실행될 때 기대되는 인자의 개수를 나타낸다.
````java
function func0(){

}
function func1(x){
	return x;
}
function func2(x,y){
	return x+y;
}
function func3(x,y,z){
	return x+y+z;
}
console.log('func0.length -' + func0.length);	//(출력값) func0.length - 0
console.log('func1.length -' + func1.length);	//(출력값) func1.length - 1
console.log('func2.length -' + func2.length);	//(출력값) func2.length - 2
console.log('func3.length -' + func3.length);	//(출력값) func3.length - 3
````

####4.2.3.2 prototype 프로퍼티
모든 함수는 객체로서 prototype 프로퍼티를 가지고 있다.
함수 객체의 prototype 프로퍼티는 앞서 설명한 모든 객체의 부모를 나타내는 내부 프로퍼티인 [[Prototype]]과 혼동하면 안된다.
prototype 프로퍼티는 함수가 생성될 때 만들어지며, 단지 constructor 프로퍼티 하나만 있는 객체를 가리킨다.
즉, 자바스크립트에서는 함수를 생성할 때, 함수 자신과 연결된 프로토타입 객체를 동시에 생성하며, 이 둘은 다음 그림처럼 각각 prototype과 constructor라는 프로퍼티로 서로를 참조하게 된다.
````java
//MyFunction() 함수 정의
function myFunction() {
	ruturn true;
}

console.dir(myFunction.prototype);
console.dir(myFunction,prototype.constructor);
````

##4.3 함수의 다양한 형태
###4.3.1 콜백 함수
코드를 통해 명시적으로 호출하는 함수가 아니라, 개발자는 단지 함수를 등록하기만 하고, 어떤 이벤트가 발생했거나 특정 시점에 도달했을 때 시스템에서 호출되는 함수를 말한다. 또한, 특정 함수의 인자로 넘겨서, 코드 내부에서 호출되는 함수 또한 콜백 함수가 될 수 있다.
대표적인 콜백 함수의 사용 예가 자바스크립트에서의 이벤트 핸들러 처리이다.
````java
<!DOCTYPE html>
<html><body>
	<script>
    	//페이지 로드 시 호출될 콜백 함수
        window.onload = function() {
        	alert('This is the callback function.');
        };
    </script>
</body></html>
````

###4.3.2 즉시 실행 함수
함수를 정의함과 동시에 바로 실행하는 함수이다.
즉시 실행 함수는 같은 함수를 다시 호출할 수 없다. 따라서 즉시 실행 함수의 이러한 특징을 이용한다면 최초 한 번의 실행만을 필요로 하는 초기화 코드 부분 등에 사용할 수 있다.
jQuery 소스 코드 전체가 즉시 실행 함수로 감싸져 있다.
````java
(function(window, undefined)){
...
})(window);
````
jQuery에서 즉시 실행 함수를 사용하는 이유는 자바스크립트의 변수 유효 범위 특성 때문이다.
자바스크립트는 변수를 선언할 경우 프로그램 전체에서 접근할 수 있는 전역 유효 범위를 가지게 된다. 그러나 함수 내부에서 정의된 매개변수와 변수들은 함수 코드 내부에서만 유효할 뿐 함수 밖에서는 유효하지 않다.
즉시 실행 함수 내에 라이브러리 코드를 추가하면 전역 네임스페이스를 더럽히지 않으므로, 이후 다른 자바스크립트 라이브러리들이 동시에 로드가 되더라도 라이브러리 간 변수 이름 충돌 같은 문제를 방지할 수 있다.

###4.3.3 내부 함수
자바스크립트에서는 함수 코드 내부에서도 다시 함수 정의가 가능하다.
내부 함수는 자바스크립트의 기능을 보다 강력하게 해주는 클로저를 생성하거나 부모 함수 코드에서 외부에서의 접근을 막고 독립적인 헬퍼 함수를 구현하는 용도 등으로 사용한다.
````java
//parent() 함수 정의
function parent(){
	var a = 100;
    var b = 200;
    
    //child() 내부 함수 정의
    function child() {
    	var b = 300;
        
        console.log(a);
        console.log(b);
    }
    child();
    parent();
    chile();
}
````
````java
//출력결과
100
300
Uncaught ReferenceError: child is not defined
````
- 내부 함수에서는 자신을 둘러싼 부모 함수의 변수에 접근이 가능하다.
스코프 체이닝 : 내부 함수는 자신을 둘러싼 외부 함수의 변수에 접근 가능하다
- 내부 함수는 일반적으로 자신이 정의된 부모 함수 내부에서만 호출이 가능하다.
````java
function parent() {
	var a = 100;
    //child() 내부 함수
    var child = function () {
    	console.log(a);
    }
    // child() 함수 반환
    	return child;
}
var inner = parent();
inner(); //클로저(실행이 끝난 parent()와 같은 부모 함수 스코프의 변수를 참조)
````
````java
//출력결과
100
````

###4.3.4 함수를 리턴하는 함수
자바스크립트에서는 함수도 일급 객체이므로 일반 값처럼 함수 자체를 리턴할 수 있다.
함수를 호출함과 동시에 다른 함수로 바꾸거나, 자기 자신을 재정의하는 함수를 구현할 수 있다.
````java
//self() 함수
var self = function(){
	console.log('a');
    return function(){
    	console.log('b');
    }
}
self = self();	//a
self();			//b
````

##4.4 함수 호출과 this
###4.4.1 arguments 객체
자바스크립트에서는 함수를 호출할 때 함수 형식에 맞춰 인자를 넘기지 않더라도 에러가 발생하지 않는다.
````java
function func(arg1, arg2) {
	console.log(arg1, arg2);
}

func();			//(출력값) undefined undefined
func(1);		//(출력값) 1 undefined
func(1,2);		//(출력값) 1 2
func(1,2,3);	//(출력값) 1 2
````
함수 코드를 작성할 때, 런타임 시에 호출된 인자의 개수를 확인하고 이에 따라 동작을 다르게 해줘야 할 경우가 있다. 이를 가능케 하는 게 바로 arguments 객체다.
자바스크립트에서는 함수를 호출할 때 인수들과 함께 암묵적으로 arguments 객체가 함수 내부로 전달되게 때문이다.
arguments 객체는 함수를 호출할 때 넘긴 인자들이 배열 형태로 저장된 객체이다. (유사 배열 객체)
````java
//add() 함수
function add(a,b){
	//arguments 객체 출력
    console.dir(arguments);
    return a+b;
}

console.log(add(1));		//(출력값) NaN
console.log(add(1,2));		//(출력값) 3
console.log(add(1,2,3));	//(출력값) 3
````
arguments 객체는 매개변수 개수가 정확하게 정해지지 않은 함수를 구현하거나, 전달된 인자의 개수에 따라 서로 다른 처리를 해줘야 하는 함수를 개발하는 데 유용하게 사용할 수 있다.

###4.4.2 호출 패턴과 this 바인딩
자바스크립트에서 함수를 호출할 대 기존 매개변수로 전달되는 인자값에 더해, arguments 객체 및 this 인자가 함수 내부로 암묵적으로 전달된다.
this는 자바스크립트의 여러 가지 함수가 호출되는 방식에 따라 다른 객체를 참조하기 때문에 어렵다.

####4.4.2.1 객체의 메서드 호출할 때 this 바인딩
메서드를 호출할 때, 메서드 내부 코드에서 사용된 this 는 해당 메서드를 호출한 객체로 바인딩된다.
````java
//myObject 객체 생성
var myObject = {
	name: 'foo',
    sayName: function(){
    	console.log(this.name);
    }
};

//otherObject 객체 생성
var otherObject = {
	name: 'bar'
};

//otherObject.sayName() 메서드
otherObject.sayName = myObject.sayName;

//sayNaem() 메서드 호출
myObject.sayName();
otherObject.sayName();
````
````java
//출력결과
foo
bar
````

####4.4.2.2 함수를 호출할 때 this 바인딩
자바스크립트에서는 함수를 호출하면, 해당 함수 내부 코드에서 사용된 this는 전역 객체에 바인딩된다.
브라우저에서 자바스크립트를 실행하는 경우 전역 객체는 window 객체가 된다.
````java
var test = 'This is test';
console.log(windows.test);

//sayFoo() 함수
var sayFoo = function(){
	console.log(this.test);	//sayFoo() 함수 호출 시 this는 전역 객체에 바인딩된다.
};

sayFoo();
````
````java
//출력결과
This is test
This is test
````
함수 호출에서의 this 바인딩 특성은 내부 함수를 호출했을 경우에도 그대로 적용되므로, 내부 함수에서 this를 이용할 때는 주의해야 한다.
````java
// 전역 변수 value 정의
var value = 100;

// myObject 객체 생성
var myObject = {
    value: 1,
    func1: function () {
        this.value += 1;
        console.log('func1() called. this.value : ' + this.value);

        // func2() 내부 함수
        func2 = function () {
            this.value += 1;
            console.log('func2() called. this.value : ' + this.value);

            // func3() 내부 함수
            func3 = function () {
                this.value += 1;
                console.log('func3() called. this.value : ' + this.value);
            }

            func3();// func3() 내부 함수 호출
        }
        func2(); // func2() 내부 함수 호출
    }
};
myObject.func1(); // func1() 메서드 호출
````
````java
//출력결과
func1() called - this.value : 2
func2() called - this.value : 101
func3() called - this.value : 102
````
내부 함수도 결국 함수이므로 이를 호출할 때는 함수 호출로 취급된다. 따라서 함수 호출 패턴 규칙에 따라 내부 함수의 this는 전역 객체 (windows)에 바인딩된다.

내부 함수가 this를 참조하는 자바스크립트의 함계를 극복하려면 부모함수의 this를 내부 함수가 접근 가능한 다른 변수에 저장하는 방법이 사용된다. this 값을 저장하는 변수의 이름을 that이라고 짓는다. 이렇게 되면 내부 함수에서는 that 변수로 부모 함수의 this가 가리키는 객체에 접근할 수 있다.
````java
// 내부 함수 this 바인딩
var value = 100;

var myObject = {
    value: 1,
    func1: function () {
        var that = this;

        this.value += 1;
        console.log('func1() called. this.value : ' + this.value);

        func2 = function () {
            that.value += 1;
            console.log('func2() called. this.value : ' + that.value);

            func3 = function () {
                that.value += 1;
                console.log('func3() called. this.value : ' + that.value);
            }
            func3();
        }
        func2();
    }
};

myObject.func1(); // func1 메서드 호출
````
자바스크립트에서는 이와 같은 this 바인딩의 한계를 극복하려고, this 바인딩을 명시적으로 할 수 있도록 call과 apply 메서드를 제공한다.
````java
//출력결과
func1() called - this.value : 2
func2() called - this.value : 3
func3() called - this.value : 4
````

####4.4.2.3 생성자 함수를 호출할 때 this 바인딩
기존 함수에 new 연산자를 붙여서 호출하면 해당 함수는 생성자 함수로 동작한다.
특정 함수가 생성자 함수로 정의되어 있음을 알리려고 함수 이름의 첫 문자를 대문자로 쓰기를 권한다.
생성자 함수를 호출할 때, 생성자 함수 코드 내부에서 this는 앞서 알아본 메서드와 함수 호출 방식에서의 this 바인딩과는 다르게 동작한다.

#####생성자 함수가 동작하는 방식
- 빈 객체 생성 및 this 바인딩
- this를 통한 프로퍼티 생성
- 생성된 객체 리턴
````java
//Person() 생성자 함수
var Person = function (name) {
	//함수 코드 실행 전
    this.name = name;
    //함수 리턴
};
//foo 객체 생성
var foo = new Person('foo');
console.log(foo.name);	//(출력값)foo
````

#####객체 리터럴 방식과 생성자 함수를 통한 객체 생성 방식의 차이
객체 리터럴 방식과 생성자 함수를 이용해서 객체를 생성하는 방식의 차이점은?
객체 리터럴 방식으로 생성된 객체는 같은 형태의 객체를 재생성할 수 없다.
반대로 생성자 함수를 사용한 객체 생성은 생성자 함수를 호출할 때 다른 인자를 넘김으로써 같은 형태의 서로 다른 객체를 생성할 수 있다.
````java
//객체 리터럴 방식으로 foo 객체 생성
var foo = {
    name: 'foo',
    age: 35,
    gender: 'man'
};
console.dir(foo);

//생성자 함수
function Person(name, age, gender, position) {
    this.name = name;
    this.age = age;
    this.gender = gender;
}

// Person 생성자 함수를 이용해 bar 객체, baz 객체 생성
var bar = new Person('bar', 33, 'woman');
console.dir(bar);

var baz = new Person('baz', 25, 'woman');
console.dir(baz);
````
객체 리터럴 방식과 생성자 함수 방식의 차이가 프로토타입 객체(_proto_프로퍼티)에 있다.
객체 리터럴 방식의 경우는 자신의 프로토타입 객체가 Object로, 생성자 함수 방식의 경우는 Person으로 서로 다르다.
자바스크립트 객체는 자신을 생성한 생성자 함수의 prototype 프로퍼티가 가리키는 객체를 자신의 프로토타입 객체로 설정한다. 객체 리터럴 방식에서는 객체 생성자 함수는 Object()이며, 생성자 함수 방식의 경우는 생성자 함수 자체이므로 두 가지 방식이 다른 프로토타입 객체가 있는 것이다.

#####생성자 함수를 new를 붙이지 않고 호출할 경우
객체 생성을 목적으로 작성한 생성자 함수를 new 없이 호출하거나 일반 함수를 new를 붙여서 호출할 경우 코드에서 오류가 발생할 수 있다.
일반 함수 호출과 생성자 함수를 호출할 때 this 바인딩 방식이 다르기 때문이다.
일반 함수 호출의 경우는 this가 window 전역 객체에 바인딩되는 반면, 생성자 함수 호출의 경우 this는 새로 생성되는 빈 객체에 바인딩되기 때문이다.

````java
//생성자 함수
function Person(name, age, gender, position) {
    this.name = name;
    this.age = age;
    this.gender = gender;
}

var qux = Person('qux', 20, 'man');
console.log(qux);  // undefined

console.log(window.name); // qux
console.log(window.age); // 20
console.log(window.gender); // man
````

####4.4.2.4 call과 apply 메서드를 이요한 명시적인 this 바인딩
자바스크립트는 이러한 내부적인 this 바인딩 이외에도 this를 특정 객체에 명시적으로 바인딩시키는 방법도 제공한다.
apply(), call()메서드를 이용하여...
이 메서드들은 모든 함수의 부모 객체인 Fucntion.prototype 객체의 메서드이므로, 모든 함수는 apply() 메서드를 호출하는 것이 가능하다.
apply() 메서드를 호출하는 주체가 함수고, apply() 메서드도 this를 특정 객체에 바인딩할 뿐 결국 본질적인 기능은 함수 호출이다.
````java
// 생성자 함수
function Person(name, age, gender) {
    this.name = name;
    this.age = age;
    this.gender = gender;
}

// foo 빈 객체 생성
var foo = {};

// apply() 메서드 호출
Person.apply(foo, ['foo', 30, 'man']);
console.dir(foo);
````
apply()메서드의 첫 번째 인자 : this로 명시적으로 바인딩
apply()메서드의 두 번째 인자 : 함수를 호출할 때 넘길 인자들의 배열
call() 메서드의 경우는 apply()와 기능은 같지만, apply()의 두 번째 인자에서 배열 형태로 넘긴 것을 각각 하나의 인자로 넘긴다.
장점은 apply()나 call() 메서드는 this를 원하는 값으로 명시적으로 매핑해서 특정 함수나 메서드를 호출할 수 있다.

###4.4.3 함수 리턴
자바스크립트 함수는 항상 리턴값을 반환한다.
####4.4.3.1 규칙1) 일반 함수나 메서드는 리턴값을 지정하지 않을 경우, undefined 값이 리턴된다.
````java
// noReturnFunc() 함수
var noReturnFunc = function () {
    console.log('This function has no return statement.');
};

var result = noReturnFunc();
console.log(result);
````
````java
//출력결과
This function has no return statement.
undefined
````

####4.4.3.2 규칙2) 생성자 함수에서 리턴값을 지정하지 않을 경우 생성된 객체가 리턴된다.
````java
// Person() 생성자 함수
function Person(name, age, gender) {
    this.name = name;
    this.age = age;
    this.gender = gender;

    // 명시적으로 다른 객체 반환
    return {name:'bar', age:20, gender:'woman'};
}

var foo = new Person('foo', 30, 'man');
console.dir(foo);
````
````java
function Person(name, age, gender) {
    this.name = name;
    this.age = age;
    this.gender = gender;

    return 100;
}

var foo = new Person('foo', 30, 'man');
console.log(foo);
````
````java
//출력결과
Person {name: "foo", age: 30, gender: "man"}
````

##4.5 프로포타입 체이닝
###4.5.1 프로토타입의 두 가지 의미
자바와 같은 객체지향 프로그래밍에서는 클래스를 정의하고 이를 통해 객체를 생성하지만, 자바스크립트에서는 이러한 클래스 개념이 없다.
대신에 객체 리터럴이나 앞서 설명했던 생성자 함수로 객체를 생성한다.
이렇게 생성된 객체의 부모 객체가 바로 '프로토타입' 객체다.
즉, 상속 개념과 마찬가지로 자식 객체는 부모 객체가 가진 프로퍼티 접근이나 메서드를 상속받아 호출하는 것이 가능하다.

자바스크립트에서 모든 객체는 자신을 생성한 생성자 함수의 prototype 프로퍼티가 가리키는 프로토타입 객체를 자신의 부모 객체로 설정하는 [[Prototype]]링크로 연결한다.
````java
// Person 생성자 함수
function Person(name) {
    this.name = name;
}

// foo 객체 생성
var foo = new Person('foo');

console.dir(Person);
console.dir(foo);
````

###4.5.2 객체 리터럴 방식으로 생성된 객체의 프로토타입 체이닝
자바스크립트에서 객체는 자기 자신의 프로퍼티뿐만이 아니라, 자신의 부모 역할을 하는 프로토타입 객체의 프로퍼티 또한 마치 자신의 것처럼 접근하는 게 가능하다.
````java
var myObject = {
    name: 'foo',
    sayName: function () {
        console.log('My Name is ' + this.name);
    }
};

myObject.sayName();
console.log(myObject.hasOwnProperty('name'));
console.log(myObject.hasOwnProperty('nickName'));
myObject.sayNickName();
````
````java
//출력결과
My Name is foo
true
false
Uncaught TypeError: Object #<Object> has no method 'sayNickName'
````

###4.5.3 생성자 함수로 생성된 객체의 프로토타입 체이닝
생성자 함수로 객체를 생성하는 경우는 객체 리터럴 방식과 약간 다른 프로토타입 체이닝이 이뤄지지만 두 가지 방식 모두 다음과 같은 기본 원칙을 잘 지키고 있다.
"자바스크립트에서 모든 객체는 자신을 생성한 생성자 함수의 prototype 프로퍼티가 가리키는 객체를 자신의 프로토타입 객체(부모 객체)로 취급한다."

````java
// Person 생성자 함수
function Person(name, age, hobby) {
    this.name = name;
    this.age = age;
    this.hobby = hobby;
}

// foo 객체 생성
var foo = new Person('foo', 30, 'tennis');

// 프로토타입 체이닝
console.log(foo.hasOwnProperty('name')); // true

// Person.prototype 객체 출력
console.dir(Person.prototype);
````

###4.5.4 프로포타입 체이닝의 종점
자바스크립트에서 Object.prototype 객체는 프로토타입 체이닝의 종점이다.
객체 리터럴 방식이나 생성자 함수 방식에 상관없이 모든 자바스크립트 객체는 프로토타입 체이닝으로 Object.prototype 객체가 가진 프로퍼티와 메서드에 접근하고, 서로 공유가 가능하다.

###4.5.5 기본 데이터 타입 확장
자바스크립트의 숫자, 문자열, 배열 등에서 사용되는 표준 메서드들의 경우, 이들의 프로토타입인 Number.prototype, String.prototype, Array.prototype 등에 정의되어 있다.
자바스크립트는 Object.prototype, String.prototype 등과 같이 표준 빌트인 프로토타입 객체에도 사용자가 직접 정의한 메서드들을 추가하는 것을 허용한다.
````java
String.prototype.testMethod = function () {
    console.log('This is the String.prototype.testMethod()');
};

var str = "this is test";
str.testMethod();

console.dir(String.prototype);
````

###4.5.6 프로토타입도 자바스크립트 객체다
함수가 생성될 때, 자신의 prototype 프로퍼티에 연결되는 프로토타입 객체는 디폴트로 constructor 프로퍼티만을 가진 객체다.
프로토타입 객체 역시 자바스크립트 객체이므로 일반 객체처럼 동적으로 프로퍼티를 추가/삭제하는 것이 가능하다. 이렇게 변경된 프로퍼티는 실시간으로 프로토타입 체이닝에 반영된다.
````java
// Person() 생성자 함수
function Person(name) {
    this.name = name;
}

// foo 객체 생성
var foo = new Person('foo');

//foo.sayHello();

// 프로토타입 객체에 sayHello() 메서드 정의
Person.prototype.sayHello = function () {
    console.log('Hello');
}

foo.sayHello(); // Hello
````

###4.5.7 프로토타입 메서드와 this 바인딩
프로토타입 객체는 메서드를 가질 수 있다.
메서드 호출 패턴에서의 this는 그 메서드를 호출한 객체에 바인딩된다.
````java
// Person() 생성자 함수
function Person(name) {
    this.name = name;
}

// getName() 프로토타입 메서드
Person.prototype.getName = function () {
    return this.name;
};

// foo 객체 생성
var foo = new Person('foo');

console.log(foo.getName()); // foo

//Person.prototype 객체에 name 프로퍼티 동적 추가
Person.prototype.name = 'person';

console.log(Person.prototype.getName()); // person
````

###4.5.8 디폴트 프로토타입은 다른 객체로 변경이 가능하다
디폴트 프로토타입 객체는 함수가 생성될 때 같이 생성되며, 함수의 prototype 프로퍼티에 연결된다.
자바스크립트에서는 이렇게 함수를 생성할 때 해당 함수와 연결되는 디폴트 프로토타입 객체를 다른 일반 객체로 변경하는 것이 가능하다.
이러한 특징을 이용해서 객체지향의 상속을 구현하다.
````java
// Person() 생성자 함수
function Person(name) {
    this.name = name;
}
console.log(Person.prototype.constructor);

// foo 객체 생성
var foo = new Person('foo');
console.log(foo.country);

// 디폴트 프로토타입 객체 변경
Person.prototype = {
    country: 'korea'
};
console.log(Person.prototype.constructor);

// bar 객체 생성
var bar = new Person('bar');
console.log(foo.country);
console.log(bar.country);
console.log(foo.constructor);
console.log(bar.constructor);

// 출력 결과
/*
function Person(name) {
    this.name = name;
}
undefined
function Object() { [native code] }
undefined
korea
function Person(name) {
    this.name = name;
}
function Object() { [native code] }
*/
````

###4.5.9 객체의 프로퍼티 읽기나 메서드를 실행할 때만 프로토타입 체이닝이 동작한다
객체의 특정 프로퍼티를 읽으려고 할 때, 프로퍼티가 해당 객체에 없는 경우 프로토타입 체이닝이 발생한다.
반대로 객체에 있는 특정 프로퍼티에 값을 쓰려고 한다면 이때는 프로토타입 체이닝이 일어나지 않는다.
자바스크립트는 객체에 없는 프로퍼티에 값을 쓰려고 할 경우 동적으로 객체에 프로퍼티를 추가하기 때문이다.
````java
// Person() 생성자 함수
function Person(name) {
    this.name = name;
}

Person.prototype.country = 'Korea';

var foo = new Person('foo');
var bar = new Person('bar');
console.log(foo.country);
console.log(bar.country);
foo.country = 'USA';

console.log(foo.country);
console.log(bar.country);
````
````java
//출력결과
Korea
Korea
USA
Korea
````