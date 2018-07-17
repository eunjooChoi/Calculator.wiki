## 26.1 where 절의 활용

### 사용 용도
* 패턴과 결합하여 조건 추가
	> 특정 패턴에 Bool 타입 조건을 지정하는 경우
	* 값 바인딩, 와일드 카드 패턴
	````swift
	let tupels: [(Int, Int)] = [(1,2), (1,-1), (1,0), (0,2)]
		
	for item in tupels {
	    switch item {
	    case let (x,y) where x == y: print ("x == y")
	    case let (x,y) where x > y: print ("x > y")
	    case (1, _): print("x == 1")
	    case (_, 2): print ("y == 2")
	    default: print("\(item.0), \(item.1)")
	    }
	}
	````

	* 옵셔널 패턴
	````swift
	let arrayOfOptional: [Int?] = [nil, 0, 1, nil, 3]
	
	// 여기의 case는 switch 문의 case와 다르다.
	// case 조건 패턴은 case로 시작하며, 그 뒤로 별도의 where 가드가 존재하여 추가적인 필터링을 할 수 있다.
	
	for case let number? in arrayOfOptional where number >= 1 {
	    print ("number is \(number)")
	}
	````

	* 타입캐스팅 패턴
	````swift
	let anyValue: Any = "ABC"
	
	switch anyValue {
	    case let value where value is Int: print("Int")
	    case let value where value is Double: print("Double")
	    case let value where value is String: print("String")
	    default: print ("Unknown Type")
	}
	````

* 타입에 대한 제약 추가
	> 어떤 타입의 특정 프로토콜 준수 조건을 추가하는 경우
	* 프로토콜 익스텐션의 프로토콜 준수 제약 추가 : 특정 프로토콜을 준수하는 타입에만 적용될 수 있도록 제약을 준다.
	* 익스텐션이 적용된 프로토콜을 준수하는 타입 중 where 절 뒤에 제시되는 프로토콜도 준수하는 타입만 익스텐션이 적용.
	````swift
	protocol SelfPrintable{
		func printSelf()
	}

	// SelfPrintable에서 구현하라고 하는 메소드를 구현하면서 where에 있는 BinaryInteger 프로토콜을 준수하는 extension
	extension SelfPrintable where Self: BinaryInteger {
		func printSelf(){
			// Implementation
		}
	}
	````

	* 추후 스터디 할 프로토콜과 익스텐션을 공부한 뒤 다시 확인.