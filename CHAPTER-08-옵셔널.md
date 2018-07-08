(1) 옵셔널 사용
-------------
- '값이 있을수도 있고 없을 수도(nil) 있음'을 나타낸다
- 사용법
````swift
var myName: String? = "swift"
print(myName)           // Optional("swift")
````

- Optional("swift")로 출력되는 이유
````swift
public enum Optional<Wrapped> : ExpressibleByNilLiteral {
	case none
	case some(Wrapped)		// 값이 있는 경우 wrapping되어 Optional("bbb")로 출력이 된다
	...
}
````

(2) 옵셔널 추출
-------------
> Optional("swift")로 wrapping되어 출력되는 옵셔널 변수의 값을 옵셔널이 아닌 값으로 추출하는 방법들
* ### 강제 추출
	* 가장 간단하지만 __가장 위험한 방법__이다.
	* 값을 추출했을 때 nil일 경우 런타임 오류가 발생한다.
	* 옵셔널 값의 뒤에 !를 붙이면 강제로 값을 추출할 수 있다.
````swift
var myName: String? = "swift"
print(myName!)			// swift 출력
````
* ### 옵셔널 바인딩
	* 옵셔널에 값이 있는지 확인하고 사용한다.
	* if 또는 while 구문과 결합하여 사용할 수 있다.

````swift
var myName: String? = nil
if let name = myName {		// name은 임시 상수로 if 블록 안에서만 사용할 수 있다
	print(name)
} else{
	print("nil")		// nil 출력
}
````
* ### 암시적 추출 옵셔널
	- 로직상 nil 때문에 런타임 오류가 발생하지 않을 것 같을 때 사용한다.
	- ? 대신 !를 사용한다.
	- 암시적 추출 옵셔널은 일반 변수처럼 사용할 수 있다는 장점이 있다.
	- 그러나 이 또한 옵셔널이기 때문에 nil 값이 할당될 수 있고 이로 인해 런타임 오류가 발생할 수 있다.
````swift
var myName: String = nil
print(myName)			// 런타임 오류 발생!
````

### 강제 추출이나 암시적 추출보다는 바인딩을 통해 값을 추출하는 것이 안전하다