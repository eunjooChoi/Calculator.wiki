(1) 옵셔널 체이닝
-------------
* 옵셔널 체이닝은 옵셔널의 내부의 내부의 내부로 옵셔널이 연결되어 있을 때 유용하게 활용할 수 있다.
* 호출하고 싶은 옵셔널 변수나 상수 뒤에 ?를 붙여 표현한다.
* 중첩된 옵셔널 중 하나라도 값이 존재하지 않으면 nil을 반환한다.
* 매 번 nil 확인을 하지 않고 최종적으로 원하는 값이 있는지 없는지 확인할 수 있다.

(2) 빠른종료
-------------
* ### 핵심 키워드 'guard'
	* if 구문과 유사하며 Bool 타입 값으로 동작하는 기능이다.
	* guard 뒤에 오는 코드의 결과가 false 라면 else 구문 안의 코드를 실행한다.
	* else 구문 안에는 자신보다 상위의 코드 블록을 종료하는 코드가 들어가게 된다. 
	* (return, break, continue... 또는 비반환 함수나 메서드를 호출할 수 있다)
	* 자신을 감싸는 코드블록에서 return등의 종료 코드가 들어가야하므로 함수나 메서드, 반복문 같은 특정 블록 내부에 위치하지 않으면 사용할 수 없다.

(3) 예제
-------------

#### 도시 - 대학 - 강의, 학생 데이터 모델

```` swift
class City{
    
    var cityName: String?
    var college: College?
    
}

class College{
    
    var discplines: Discpline?
    
}

class Discpline{
    var discplineName: String?
    var student : Student?
}

class Student{
    var name: String?
    var discpline : Discpline
    init(currentDiscpline: Discpline) {
        self.discpline = currentDiscpline
    }
    
    func printDetails() ->String  {
        return "Student Details:\n Name:\(name ?? "Na") \n Discpline: \(discpline.discplineName ?? "NA")"
    }
}
````
#### 인스턴스 생성

````swift
// City 인스턴스 생성
var myCity = City()
myCity.cityName = "Seoul"

// College 인스턴스 생성, Disscpline 인스턴스 생성
var myCollege = College()

var csDiscpline = Discpline()
csDiscpline.discplineName = "Swift Language"

// myCollege에서 강의 중인 수업으로 csDiscpline 설정
myCollege.discplines = csDiscpline

// Student 인스턴스 생성, 수강중인 강좌 csDiscpline로 초기화
var myStudent = Student(currentDiscpline: csDiscpline)
myStudent.name = "eunjoo"

myCity.college = myCollege
myCollege.discplines?.student = myStudent
````

#### if - let을 통해 값 출력

````swift
// myCity의 college의 discplines의 강의를 듣는 student를 알고 싶을 때

if let uCollege = myCity.college {
    
    if let uDiscpline = uCollege.discplines {
        if let uStudent = uDiscpline.student {
            print("if-let")
            print(uStudent.printDetails())
        }
    }
}

//출력결과
// if-let
//Student Details:
// Name:eunjoo 
// Discpline: Swift Language
````

#### guard를 통해 값 출력
````swift
func usingGuard() {

    guard let uCollege = myCity.college else{
        print("College is nil")
        return
    }
    
    // 위의 guard에서 옵셔널 바인딩을 위해 사용했던 상수를 지역 상수처럼 사용할 수 있다.
    guard let uDiscpline = uCollege.discplines else{
        print("Discpline is nil")
        return
    }
    
    guard let uStudent = uDiscpline.student else{
        print("Student is nil")
        return
    }
    
    print("guard")
    print(uStudent.printDetails())

//출력결과
// guard
// Student Details:
// Name:eunjoo 
// Discpline: Swift Language

}
````
#### 옵셔널 체이닝을 통해 값 출력
````swift

// 옵셔널 체이닝을 통해 변수를 출력할 수 있다.
print(myCity.college?.discplines?.student?.name) //Optional("eunjoo")

// 옵셔널 체이닝을 통해 변수 뿐만 아니라 메서드도 호출할 수 있다.
let finalStudentFunction = myCity.college?.discplines?.student?.printDetails()
print(finalStudentFunction)

if let finalStudent = myCity.college?.discplines?.student {
    print("optional chaining: \(finalStudent.printDetails())")
}

//출력결과
//optional chaining Student Details:
// Name:eunjoo 
// Discpline: Swift Language
````

* ### !를 사용하여 옵셔널 체이닝을 진행하는 경우
	* 옵셔널에서 강제 추출을 진행했던 것처럼 옵셔널 체이닝에서도 값을 강제로 추출할 수 있다.
	* let finalStudentFunction = myCity.college!.discplines!.student!.name에서 앞의 옵셔널 변수 어느 하나라도 nil이라면 런타임 오류가 발생한다.
	* **옵셔널 강제추출은 여기서도 하지 않는 것이 좋다.**

* ###  실제로 사용해 본 뒤 느낀점 (guard)
	* if - else 구문을 사용할 경우 조건이 true일 때 if 블록 안에 코드가 들어가서 if 구문이 여러번 중첩되면 코드를 읽기 어려웠는데, guard를 사용하니 코드를 읽기에 수월했다. 
	* 조건이 false인 경우만 필요할 때(예외처리) if-else 대신 guard를 사용하는 것이 훨씬 간단할 것 같다.

* ### 실제로 사용해 본 뒤 느낀점 (옵셔널 체이닝)
	* if let 구문을 사용하는 것 보다 훨씬 더 간단하게 값에 접근할 수 있다는 점이 좋았다.

	