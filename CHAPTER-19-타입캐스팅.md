## 19.1 기존 언어의 타입 변환과 스위프트의 타입 변환

* 기존 언어의 타입 변환 (C 언어)
    * 암시적 데이터 타입 변환을 통해 데이터 타입을 변경한다.
````C
double value = 3.14
int convertedValue = (int)value
convertible = 5.5
````

* 스위프트의 타입 변환
    * 기존 값을 전달인자로 받는 이니셜라이저를 통해 **새로운 Int 구조체의 인스턴스를 생성**하는 것.
    > 340쪽을 보면 Int형 구조체의 이니셜라이저가 다양한 형태로 구현되어 있음을 확인할 수 있다.
````swift
var value: Double = 3.14
var convertedValue = Int(value)
convertedValue = 5.5            // Error!
````
## 19.2 스위프트 타입캐스팅

> 스위프트의 타입 변환은 이니셜라이저로 단순화 했다. 스위프트의 타입캐스팅은 두 가지 방법으로 사용할 수 있다.
### (1) 인스턴스의 타입을 확인 (is)
### (2) 자신을 다른 타입의 인스턴스인 것처럼 행세하기 (as)
* is 와 as로 값의 타입을 확인하거나 다른 타입으로 전환할 수 있다.
* 타입캐스팅을 통해 프로토콜을 준수하는지도 확인할 수 있다.

## 19.3 데이터 타입 확인 (is)

* 인스턴스가 어떤 클래스(또는 어떤 클래스의 자식클래스)의 인스턴스인지 타입을 확인해볼 수 있다.
    * 반환 값은 true / false이다.
````swift
class MediaItem {
    var name: String
    init(name: String) {
        self.name = name
    }
}

class Movie: MediaItem {
    var director: String
    init(name: String, director: String) {
        self.director = director
        super.init(name: name)
    }
}

class Song: MediaItem {
    var artist: String
    init(name: String, artist: String) {
        self.artist = artist
        super.init(name: name)
    }
}

let library = [
    Movie(name: "앤트맨과 와스프", director: "페이튼 리드"),
    Song(name: "뚜두뚜두", artist: "블랙핑크"),
    Movie(name: "마녀", director: "박훈정"),
    Song(name: "붕붕", artist: "하온"),
    Song(name: "마음셔틀금지", artist: "프롬")
]                    // library는 MediaItem 배열로 타입 추론된다.
````

* library에 Movie와 Song 인스턴스가 저장되어 있지만 타입 추론은 MediaItem으로 된다.
* 해당 배열을 반복문을 통해 접근하게 되면 Movie나 Song이 아닌 MediaItem으로 접근하기 때문에 요소의 타입을 체크하거나 다운캐스팅을 해야한다.

* is를 사용하여 접근하는 방법
````swift
var movieCount = 0
var songCount = 0

for item in library {
    if item is Movie {
        movieCount += 1
    } else if item is Song {
        songCount += 1
    }
}

print("Library에는 \(movieCount)개의 영화와 \(songCount)개의 노래가 있음.")
// Library에는 2개의 영화와 3개의 노래가 있음.
````
* is를 통한 반환값은 true/false로 나타난다. 
* if item is Movie는 item이 Movie 타입인지를 확인 한 뒤 맞으면 true, 틀리면 false를 반환한다.

## 19.4 다운캐스팅 (as)
* 자식 클래스의 인스턴스가 부모 클래스의 인스턴스인양 행세하는 것.
* Type Cast Oprator
    > 다운캐스팅은 실패의 여지가 있기 때문에 ?와 !가 붙을 수 있다. (타입 변환이 안되면 실패)
    * as?
        * 다운캐스팅이 실패했을 경우 nil을 반환한다.
    * as!
        * 다운캐스팅이 실패할 경우 런타임 에러가 난다. (다운 캐스팅을 강제하는 것이기 때문)
    * as (항상 성공하는 다운캐스팅)
        * 컴파일러가 다운캐스팅을 확신할 수 있는 경우에 사용한다.
        * 캐스팅하려는 타입이 같은 타입이거나 부모클래스 타입이라는 것을 알 때.

````swift
for item in library {
    if let movie = item as? Movie {
        print("Movie: \(movie.name)")
    } else if let song = item as? Song {
        print("Song: \(song.name)")
    }
}

// Movie: 앤트맨과 와스프
// Song: 뚜두뚜두
// Movie: 마녀
// Song: 붕붕
// Song: 마음셔틀금지
````

## 19.5 Any, AnyObject의 타입 캐스팅
* Any, AnyObject : 특정 타입을 지정하지 않고 여러 타입의 값을 할당할 수 있는 타입.
    > Any는 함수 타입을 포함한 모든 타입, AnyObject는 클래스 타입만 뜻한다.
#### Any와 AnyObject를 사용하면 예기치 못한 오류가 발생할 확률이 높아지므로 되도록이면 사용을 지양하는 것이 좋다.

````swift
import Foundation 

var things = [Any]()

things.append(0)
things.append(0.0)
things.append(42)
things.append(3.14159)
things.append("hello")
things.append((3.0, 5.0))
things.append(Movie(name: "Ghostbusters", director: "Ivan Reitman"))
things.append({ (name: String) -> String in "Hello, \(name)" })


for thing in things {
    switch thing {
    case 0 as Int:
        print("zero as an Int")
    case 0 as Double:
        print("zero as a Double")
    case let someInt as Int:
        print("an integer value of \(someInt)")
    case let someDouble as Double where someDouble > 0:
        print("a positive double value of \(someDouble)")
    case is Double:
        print("some other double value that I don't want to print")
    case let someString as String:
        print("a string value of \"\(someString)\"")
    case let (x, y) as (Double, Double):
        print("an (x, y) point at \(x), \(y)")
    case let movie as Movie:
        print("a movie called \(movie.name), dir. \(movie.director)")
    case let stringConverter as (String) -> String:
        print(stringConverter("Michael"))
    default:
        print("something else")
    }
}


// zero as an Int
// zero as a Double
// an integer value of 42
// a positive double value of 3.14159
// a string value of "hello"
// an (x, y) point at 3.0, 5.0
// a movie called Ghostbusters, dir. Ivan Reitman
// Hello, Michael
````