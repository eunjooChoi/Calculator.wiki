## 제네릭의 필요성

* 어떤 타입에도 유연하게 대응할 수 있다.
* 재사용하기도 쉽고, 코드의 중복을 줄일 수 있다.
	* ex) 덧셈 함수를 Double, Int 두 가지 버전으로 만드는 것 보다 제네릭 함수로 구현하는 것
	* Array는 제네릭으로 되어있기 때문에 Int, String 등 여러 타입을 요소로 갖는 배열을 가질 수 있다.

## Any가 아닌 제네릭이어야 하는 이유

* Any 코드
````swift
func swapTwoValues(_ a: inout Any, _ b: inout Any) {
    let tempA = a
    a = b
    b = tempA
}

/*
var stringOne: String = "A"
var stringTwo: String = "B"

Cannot pass immutable value as inout argument: implicit conversion from 'String' to 'Any' requires a temporary
Any가 아닌 String 타입이기 때문에 함수의 매개변수로 넘겨줄 수 없다.
*/
swapTwoValues(&stringOne, &stringTwo)

var anyOne: Any = 1
var anyTwo: Any = "Two"

swapTwoValues(&anyOne, &anyTwo)
print("\(anyOne), \(anyTwo)")   // "Two", 1
````
* Any의 문제점
	1. Any 타입의 매개변수를 가졌을 때는 함수 호출 시 Any로 전달 되어야 한다.
	2. 함수의 인자로 Int, Int 또는 Double, Double와 같이 같은 타입만 전달하고 싶은데 Any는 이런 제한을 둘 수 없다.

* 제네릭 함수
	* 실제 타입 대신 플레이스홀더(T)를 사용한다.
		* 제네릭으로 구현하기위한 함수 뒤에. <T>를 명시한 뒤 필요한 매개변수에 T로 명시한다.
		* 매개변수로 플레이스홀더 타입이 T인 두 매개변수가 있다면 두 변수는 같은 타입을 취급한다.
		* 여러개의 타입 매개변수를 갖고 싶다면 <T, U, V>처럼 지정하면 사용할 수 있다.
	* T의 타입은 함수가 호출되는 순간 결정된다.
````swift
func swapTwoValues<T>(_ a: inout T, _ b: inout T) {
    let tempA: T = a
    a = b
    b = tempA
}

var stringOne: String = "A"
var stringTwo: String = "B"

swapTwoValues(&stringOne, &stringTwo)
print("\(stringOne), \(stringTwo)") // B, A

var anyOne: Any = 1
var anyTwo: Any = "Two"

swapTwoValues(&anyOne, &anyTwo)
print("\(anyOne), \(anyTwo)")   // 같은 Any 타입이므로 Two, 1 출력

swapTwoValues(&anyOne, &stringTwo)
print("\(anyOne), \(stringTwo)")   // 다른 타입이므로 에러
````
## 22.2 제네릭 타입
* 제네릭은 타입에도 사용할 수 있다.

````swift
struct ParsingData<T: Decodable>: Decodable{
    let lastBuildDate: String
    let total: Int
    let start: Int
    let display: Int
    var items: [T]?
}
````
* ParsingData는 items 배열에 Blog, News, Shop, Image, Movie형 구조체 타입으로 데이터를 받기 위해 제네릭을 사용하였다.

## 22.3 제네릭 타입 확장
* 익스텐션을 통해 제네릭을 사용하는 타입에 기능을 추가할 때는 익스텐션 정의에 타입 매개변수를 명시하지 않는다.
````swift
// 타입 매개변수를 명시하지 않는다.
extension ParsingData {
    // 여기서 사용하는 T는 ParsingData 구조체에서 명시했던 T이다.
    func printData(_ data: [T]?) {
        print("printData")
        if let data = data {
            for item in data {
                print(item)
            }
        }
    }
}
````
![image](https://user-images.githubusercontent.com/22000470/42888238-c783ac7e-8ae2-11e8-955e-4bafafcfc5ef.png)
## 22.4 타입 제약
* 제네릭 함수가 처리해야 할 기능이 특정 타입에 한정되어야만 사용할 수 있을 때 
    * 뺄셈 함수를 만들려면 매개변수로 뺄셈이 가능한 타입이 와야한다.
* 타입 매개변수 자리에 사용할 실제 타입이 특정한 클래스를 상속 받은 타입이어야 할 때
* 제네릭 타입을 특정 프로토콜을 따르는 타입만 사용할 수 있도록 제약을 두어야 할 때
````swift
// Decodable은 프로토콜이다.
struct ParsingData<T: Decodable>: Decodable{
    let lastBuildDate: String
    let total: Int
    let start: Int
    let display: Int
    var items: [T]?
}
````
* ParsingData의 타입 매개변수 T는 Decodable 프로토콜을 준수하는 타입만 가능하게 제약을 둘 수 있다.
* **단, 타입 제약에 올 수 있는 타입은 클래스 타입 또는 프로토콜만 가능**

## 22.5 프로토콜의 연관타입
* 연관타입(Associated Type): 프로토콜에서 사용할 수 있는 플레이스홀더 이름
* 프로토콜에서 연관 타입을 정의하면 프로토콜 정의 내부에서 사용할 타입이 뭔지는 모르지만 하나의 타입임을 알 수 있다.
````swift
protocol Container {
    associated type ItemType        // 연관 타입을 하나 지정해두었다.
    var count: Int { get }
    mutating func append (_ item: ItemType)
    subscript(i: Int) -> ItemType { get }
````
* 해당 프로토콜을 준수하기 위해서는 위 세 가지 조건을 충족해야하지만, 구현시 반환타입이나 매개변수의 타입이 어떤것이던 한가지이기만 하면 된다.

## 22.6 제네릭 서브스크립트
````swift
// extension으로 제네릭 서브스크립트 작성
extension ParsingData {
    subscript<T: Decodable>(_ index: Int) -> T? {
        if let data = self.items {
            let count = data.count
            guard index >= 0, index < count else{
                return nil
            }
            return data[index] as? T
        }
        
        return nil
    }
}
````

````swift
// JSON 디코딩 후 서브스크립트로 item 배열의 0번째 아이템 출력
if let data: ParsingBlog = parsingResult[0] {         // parsingResult.items[0]과 같은 동작
          print("generic extension result")
          print(data)
}
````