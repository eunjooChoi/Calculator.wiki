## 0716 고찰 

1. URLSession.shared.dataTask를 사용하면 클로져 함수가 실행된 뒤 그 안에서 파싱한 데이터를 꺼내올 수 없었다. 
> Swift3 이후부터는 기본적으로 함수의 인자로 들어오는 클로저가 함수 밖에서 사용할 수 없도록 되어 있기 때문이었다. 
* 이를 해결하기 위해 escaping closure를 사용하였다.
2. ParsingData 구조체의 items 배열을 제네릭을 활용해 [T]로 선언하였다. 이제 ParsingData의 items의 형태만 blog, news, image... 등으로 활용하여 쓸 수 있다.
3. 보내야 할 쿼리 값이 여러개인 경우 urlComponents?.queryItems를 활용하면 쿼리를 한번에 보낼 수 있었다.



## 해결해야 할 것

1. 디자인 구성을 확정 지을 때 한 페이지당 데이터를 몇개씩 출력할지를 결정해야 한다.
2. generic을 활용하여 구조체를 만들었더니 completeHandler에 값을 명시할 때 어떻게 해 주어야할지 찾아봐야 한다.
