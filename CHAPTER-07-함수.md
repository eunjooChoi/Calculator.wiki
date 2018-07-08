#### - 메서드: 구조체, 클래스, 열거형과 같이 특정 타입에 연관된 함수
#### - 함수: 모듈 전체에서 전역적으로 사용할 수 있는 함수

(1) 함수 정의, 호출
-------------

* ### 정의
````swift
    func name (parameters) -> return type {
         function body
    }
````
* ### 코드
````swift
    func add (operandA: Int, operandB: Int) -> Int {
        return operandA + operandB
    }

    var result = add(operandA: 3, operandB: 9).   // 12
````

(2) 매개변수
-------------
* ### 가변 매개변수

	 -  매개변수로 몇 개의 값이 들어올지 모를 때 사용한다. (0개 이상의 값을 받아옴)

	 -  가변 매개변수는 함수 당 하나만 가질 수 있다.

````swift
func addManyValue (a: Int ...) -> Int {
    // 함수에 값이 하나 이상이 들어오는데 몇개가 들어오는지 모르는 경우 ...으로 작성 가능 (가변 파라미터)
    // 가변 매개변수는 배열처럼 사용할 수 있다
    var result = 0
    for item in a {
        result += item
    }
    return result
}

print("ManyValue result is \(addManyValue(a: 10,20,30))")   // 60
````

* ### 전달인자 레이블
	 -  매개변수마다 함수 외부에서 사용할 수 있는 전달인자 레이블을 사용할 수 있다.

	 -  전달인자 레이블은 함수 외부에서 매개변수가 어떤 역할인지 좀더 명확히 알 수 있는 이름을 사용한다.

	 -  함수 내부에서는 매개변수 이름을 사용하고, 함수를 호출할 때는 전달인자 레이블을 사용한다.

	 -  전달인자 레이블을 사용하고 싶지 않다면 _를 사용한다.

````swift

func addFunc(operand number: Int, _ times: Int) -> Int {
    var result = 0
    for _ in 0..<times{
        result += number
    }
}

func addFunc(operand number: Int, repeatCount times: Int) -> Int {
    // 전달인자 레이블을 다르게 써주면 함수 오버로드가 가능하다
    var result = 0
    for _ in 0..<times{
        result += number
    }
}

print(addFunc(operand: 5, 3))                   // 15
print(addFunc(operand: 5, repeatCount: 3))      // 15

````

* ### 매개변수 기본 값
	- 함수를 호출 할 때 매개변수를 전달하지 않을 경우 사용할 기본값을 지정할 수 있다.

````swift
func addDefault(a: Int, b: Int = 8) -> Int {
    // 함수 호출 시 b에 넘겨줄 값을 지정하지 않으면 디폴트 값으로 계산함
    print("Default add \(a) and \(b)")
    return a+b
}

print("Default result is \(addDefault(a: 5))")   // 13
````
* ### 입출력 매개변수 (inout)
	- 함수의 전달인자로 값을 복사하는 것이 아니라 참조를 전달하고 싶을 때 사용한다.

	- 함수 선언부의 매개변수 앞에 inout을 붙여주고, 매개변수를 전달할 때 앞에 &를 붙여 표현한다.

	- 함수형 패러다임에서는 지양하는 방식 (함수 외부의 값에 영향을 미칠 수 있기 때문)

````swift
func swap (a: inout Int, b: inout Int) -> Void {
    let temp = a
    a = b
    b = temp
}

var a = 4
var b = 9
swap(&a, &b)    // 값 복사가 아닌 주솟값을 전달하여 swap을 진행한다. a = 9, b = 4
````
(3) 반환타입
-------------
- 함수가 끝난 뒤 반환되는 값의 타입.
- 반환값이 없을 경우에는 Void로 표기하거나 반환 타입을 생략할 수 있다.
- 반환값으로 nil을 반환 할 가능성이 있는 경우에는 반환 타입을 옵셔널로 지정한다.

(4) 중첩함수
-------------
- 함수형 패러다임에서는 지양하는 방식 (함수 외부의 값에 영향을 미칠 수 있기 때문)
- 함수 안에 함수를 넣을 수 있다.
- 전역 사용이 불필요한 (항상 어떤 함수 안에서만 사용되는) 경우 사용하면 함수의 사용범위를 명확하고 깔끔하게 표현할 수 있다.

````swift
func areaOfTriangle(base: Double, height: Double) -> Double{
    // 중첩함수 : 어떤 함수 안에서만 동작하는 함수가 있다면 함수 안에 함수를 써도 된다
    // 전역으로 사용이 불필요한 함수의 사용 범위를 명확하고 깔끔하게 표현할 수 있다
    let numerator = base*height
    func divide() -> Double {
        return numerator/2
    }
    return divide()
}

print("triangleFunc result is \(areaOfTriangle(base: 3.0, height: 5.0))")
````

(5) 종료되지 않는 함수
-------------
- 정상적으로 끝나지 않는 함수 (비반환 함수, 비반환 메서드)
- 오류를 던지거나 중대한 시스템 오류를 보고하고 프로세스를 종료한다.
- 어디서나 호출할 수 있고 guard(빠른종료)의 else 블록에서도 사용할 수 있다.
- func 앞에 Never을 명시해준다.

(6) 반환 값을 무시할 수 있는 함수
-------------
- func 앞에 @discardableResult를 선언한다.

(7) 데이터 타입으로서의 함수
-------------
- 함수를 Int나 Double와 같은 데이터 타입으로 사용할 수 있다. (스위프트의 함수가 일급 객체이기 때문에 가능하다.)
```` swift
typealias CalculateTwoInts = (Int, Int) -> Int

func addTwoInts(_ a: Int, _ b: Int) -> Int {
    return a+b
}

func multiplyTwoInts(_ a: Int, _ b: Int) -> Int {
    return a*b
}

var mathFunction: CalculateTwoInts = addTwoInts
print(mathFunction(2,5))            // 2 + 5 = 7

mathFunction = multiplyTwoInts      // 함수의 타입이 (Int, Int) -> Int로 같으므로 변경할 수 있다
print(mathFunction(2,5))            // 2 * 5 = 10
````

- 함수의 전달인자로 함수를 받을 수 있다.
```` swift
func mathFunc(_ addFunc: (Int, Int) -> Int, _ a: Int, _ b: Int) ->Int {
    // 함수의 인자로 함수를 넣을 수도 있다, 이 때 함수 타입( 매개변수, 반환형)이 같은 어느 함수라도 호출 가능
    let result = addFunc(a,b) + (a*b)
    return result
}
print("mathFunc result is \(mathFunc(addTwoInts,5,7))")

````

- 반환 값으로 함수를 반환할 수 있다.
```` swift
func chooseMathFunction(_ toAdd: Bool) -> calculateTwoInts {
    return toAdd? addTwoInts : multiplyTwoInts
}
````