(1) 옵셔널 체이닝
-------------
* 옵셔널 체이닝은 옵셔널의 내부의 내부의 내부로 옵셔널이 연결되어 있을 때 유용하게 활용할 수 있다.
* 호출하고 싶은 옵셔널 변수나 상수 뒤에 ?를 붙여 표현한다.
* 중첩된 옵셔널 중 하나라도 값이 존재하지 않으면 nil을 반환한다.
* 매 번 nil 확인을 하지 않고 최종적으로 원하는 값이 있는지 없는지 확인할 수 있습니다.

### - 사용방법
#### json 영화검색 결과 데이터 구조 (검색어 : starwars)

````
{
	"lastBuildDate": "Wed, 11 Jul 2018 20:56:54 +0900",
	"total": 25,
	"start": 1,
	"display": 1,
	"items": [
		{
			"title": "스타워즈 에피소드 9",
			"link": "http://movie.naver.com/movie/bi/mi/basic.nhn?code=144694",
			"image": "",
			"subtitle": "<b>Star</b> <b>Wars</b>: Episode IX",
			"pubDate": "2019",
			"director": "J.J. 에이브럼스|",
			"actor": "존 보예가|데이지 리들리|아담 드라이버|오스카 아이삭|",
			"userRating": "8.28"

		}
	]
}
````
#### json 영화 데이터 구조

````swift
struct ParsingMovie: Decodable{
    let lastBuildDate: String
    let total: Int
    let start: Int
    let display: Int
    let items: [Movie]?
}

struct Movie: Decodable{
    let title: String?
    let link: String?
    let image: String?
    let subtitle: String?
    let pubDate: String?
    let director: String?
    let actor: String?
    let userRating: String?
}
````
#### 옵셔널 체이닝을 통해 값 출력
````swift

// 만약 파싱한 데이터가 하나도 없다면 items?에서 nil을 반환한다.
if let result = parsingMovie.items?[0].title{
      print(result)
}
````
### - !를 사용하여 옵셔널 체이닝을 진행하는 경우
	* 옵셔널에서 강제 추출을 진행했던 것처럼 옵셔널 체이닝에서도 값을 강제로 추출할 수 있다.
	* 그러나 만약 위의 예제에서 parsingMovie.items![0].title로 구현했을 때 items가 nil이라면 런타임 오류가 발생한다.
	* **옵셔널 강제추출은 여기서도 하지 않는 것이 좋다.**

### - 실제로 사용해 본 뒤 느낀점
	* 데이터를 잘 받아왔는지 확인하기 위해 출력용으로 코드를 구현했다. 
	* 확인할 옵셔널이 하나뿐이라 뭐가 다른지 잘 모를 수도 있지만 연결된 옵셔널이 두개 이상이라면 코드의 가독성에서 확연히 차이날 것 같다.
	* if let roomNumber: Int = yagom.address?.building?.room?.number{ print(roomNumber) }
		* 책 예제 262 ~ 263쪽 참고
	
(2) 빠른종료
-------------
* ### 핵심 키워드 'guard'
	* if 구문과 유사하며 Bool 타입 값으로 동작하는 기능이다.
	* guard 뒤에 오는 코드의 결과가 false 라면 else 구문 안의 코드를 실행한다.
	* else 구문 안에는 자신보다 상위의 코드 블록을 종료하는 코드가 들어가게 된다. 
	* (return, break, continue... 또는 비반환 함수나 메서드를 호출할 수 있다)

````swift
		// 옵셔널 바인딩과 guard를 함께 사용하면 옵셔널 값이 있을 때 result를 guard 밖에서
		// 지역 변수처럼 활용할 수 있다.
                guard let result: [Movie] = parsingMovie.items else {
                    print("empty result")
                    return
                }
		print(result[0].title)	// 스타워즈 에피소드 9
````
* ###  실제로 사용해 본 뒤 느낀점
	* if - else 구문을 사용할 경우 조건이 true일 때 if 블록 안에 코드가 들어가서 if 구문이 여러번 중첩되면 코드를 읽기 어려웠는데, guard를 사용하니 코드를 읽기에 수월했다. 
	* 조건이 false인 경우만 필요할 때(예외처리) if-else 대신 guard를 사용하는 것이 훨씬 간단할 것 같다.