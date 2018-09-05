# RESTful API란 무엇인가?

 - RESTful API란
   - REST의 원칙에 따라 구축된 Web 시스템의 HTTP에서의 호출 인터페이스

[그림]

# REST란
 - REpresentational State Transfer의 약어로 분산형시스템에 있어 복수의 소프트웨어를 연계시키는데 적합한 설계원칙의 집합, 사고방식을 일컬음 Roy Fielding가 2000년에 제창했다.
또한 REST를 말하는 이상 피할수 없는 "리소스(리소스지향 아키텍쳐(ROA))"라는 개념이 있지만, 이것은 "[리소스지향 아키텍쳐는 무엇인가?](http://qiita.com/NagaokaKenichi/items/0f3a55e422d5cc9f1b9c)"로 투고하였기 때문에 그 기사를 참고해 주면 좋겠다.

# REST의 원칙
주로 아래의 4가지 원칙이 있다.
 - 아드레스가능성 (Addressability)
   - 제공하는 정보가 URI를 통해 표현할 수 있는 것. 모든 정보는 URI로 표현되는 고유한 주소를 가지고 있는 것
 - 스테이트리스성 (Stateless)
   - HTTP를 기반으로한 스테이트리스 클라이언트/서버 프로토콜이다. 세션 등의 상태관리는 하지 않고 주고 받는 정보는 그 자체로 완결하고 해석 할 수 있는 것.
 - 연결성 (Connectability)
   - 정보의 내부에 다른 정보나 (그 정보의 다른) 상태로의 링크를 포함할 수 있다.
 - 통일 인터페이스 (Uniform Interface)
   - 정보의 조작 (취득, 생성, 갱신, 삭제)은 모두 HTTP 메소드 (GET, POST, PUT, DELETE)를 이용하는 것.
자세한 내용은 [리소스 지향 아키텍처란 무엇인가](http://qiita.com/NagaokaKenichi/items/0f3a55e422d5cc9f1b9c)를 참고할 것

# RESTful API를 사용할 때의 이점
 1. URI에 규칙이 만들어지는 것으로, API를 이용하는 서비스 개발자가 편해진다.
 2. URI에 규칙이 만들어지는 것으로, API개발자도 URI에서 소스의 어느 부분인지 쉽게 알수 있다.
 3. 브라우저의 주소 표시 줄에 URI를 입력하면 자원을 볼 수 있다.
 4. 서버 클라이언트간에 아무것도 공유하지 않음으로써 부하에 따른 확장성이 향상된다. 스테이트리스만으로 가장 큰 장점이다.
 5. GET, POST, PUT 및 DELETE 등의 HTTP표준 메소드를 사용하면 간단하고 일관성 있는 리퀘스트 표준화를 원활하게 할 수 있다. 통일 인터페이스에 해당한다.

# RESTful API와 REST API의 차이
 - RESTful API, REST API라 불리지만, 넓은 의미로는 거의 같다고 생각해도 무방하다.


# 참고
 - [RESTful Web서비스](https://www.amazon.co.jp/RESTful-Web%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9-Leonard-Richardson/dp/4873113539)
 - [WEB+DB PRESS Vol.82](http://gihyo.jp/magazine/wdpress/archive/2014/vol82)
 - [REST 에 대한 조사 요약](http://d.hatena.ne.jp/LukeSilvia/20091025/p1)
 - [Web API란 무엇인가](http://qiita.com/NagaokaKenichi/items/df4c8455ab527aeacf02)
 - [REST에 대한 7가지 오해](http://www.sakimura.org/2011/11/1289/)

# 원문
https://qiita.com/NagaokaKenichi/items/0647c30ef596cedf4bf2