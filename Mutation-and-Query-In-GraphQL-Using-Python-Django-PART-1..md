예전에 네크워크를 통해 컴퓨터간 정보를 교환하기 위해 XML-RPC를 통해 커뮤니케이션을 했다. 정말 쿨했지? 하지만 시간이 지나면서 REST 기술이 나타났고 아직 존재하고 있지. 하지만 여기에는 GraphQL이라는 미래가 있고 이게 앞으로 될거라고 생각한다.

### REST… Yes, No, 혹시?

그래서 너가 웹어플리케이션이 있고 페이지를 보여주기 위해 5개의 다른 REST 진입점을 호출할 필요가 있다면, 그건 괜찮다. 만일 1000클라이언트가 그페이지를 동시에 요청했다고 하자. 그럼 아마 1000 x 5 (5000)의 리퀘스트를 서버로 보낼 것이다. 좋아.

### GraphQL…

같은 웹어플리케이션이 있는데 페이지를 보여주기 위해 하나의 진입점을 호출하면 되고 이번엔 너가 무엇을 돌려줘야 할지 원하는 것을 기술해야 한다. 그럼 만일 1000클라이언트가 동시에 페이지 호출을 하게 되면 단지 1000 리퀘스트가 서버로 요청되어진다. (다른 모든 조건은 배제하고)

### 빠른 비교

REST 는 GraphQL처럼 선언적이지 않다. 알파벳 A-Z중 알파벳 A, G, H, J가 필요합니다. 잠깐! 우리는 아직 시작하지 않았다.

### 뭐를 할 거야?

GraphQL과 기존 Python / Django 프로젝트에서 사용하는 방법을 살펴 보려고합니다.

## 우리가 달성해야 할 것들
1. 기존 Django App 가지기 (REST 되어 있든 안되어 있든 상관없음)
2. 시작하기 위해 GraphQL의 기초를 충분히 이해할 것.
3. 기존 앱에 GraphQL설정하거나 GraphQL을 추가한다고 말할 것
4. REST의 GET과 같은 GraphQL 쿼리를 작성
5. REST의 PUT, POST 그리고 DELETE와 같은 GraphQL mutation을 작성
6. 새로 만든 것을 테스트
따라서 기존 Django 앱이 없다면이 [빠른 자습서](https://docs.djangoproject.com/en/1.11/intro/tutorial01/)를 통해 장고 앱을 얻을 수 있습니다. 즉, 시작하자.

### GraphQL 설정
GraphQL을 사용하기 위해 우리는 라이브러리를 인스톨해야 한다. 프로젝트 디렉토리에서 이 명령어를 실행한다. **pip install graphene-django>=1.0**

프로젝트의 **settings.py**을 열어서 아래 내용을 추가한다.
```
INSTALLED_APPS = [
    ... 
    'graphene_django',
]

GRAPHENE = {
    'SCHEMA': 'bookmeapi.schema.schema', # Graphene schema가 있는 곳
    'MIDDLEWARE': (
        'graphene_django.debug.DjangoDebugMiddleware',
    )
}
```
다음으로 Django app의 url을 설정한다. 이것이 모든 GraphQl 요청을 GraphQl 엔드포인트로 라우팅한다. 여기 내가 **settings.py**파일 옆에 있는 **urls.py** 설정한 내용을 기술했다.
```
from graphene_django.views import GraphQLView

urlpatterns = [
    ...
    url(r'^graphql', GraphQLView.as_view(graphiql=True)),

]
```
위 내용에서 **graphiql=True** 로 설정한 부분이 장고에게 GraphQL 툴 화면을 설정하는 부분이다. 서버가 돌아갈 때 __http://localhost:8000/graphql__로 접속하면 화면을 볼수 있다.
![GraphQL화면](https://cdn-images-1.medium.com/max/800/1*JmadlcqW_rSZWol_2viAyQ.png)

### Django-Server-Implementation(GraphQL)

Schema 파일 작성

**Schema 파일**이 뭐야? Schema 파일은 우리가 서버에게 우리 데이타베이스를 살펴보고 데이타가 필요한 클라이언트에게 데이타를 돌려주기 전 데이타를 json형식으로 작성 할때 사용한다. 이게 요약이지.

schema파일을 작성하기 전 돗서관의 책을 표현한 장고 모델을 살펴보자.
```
class Book(TimeStamp):

    """Book model defined here"""

    title = models.CharField(max_length=100)
    isbn = models.CharField(max_length=100)
    category = models.CharField(max_length=100)

    def __unicode__(self):
        return "Book Title: {}" .format(self.title)
```
이걸 json 형식으로 표현하기 위해 만일 모든 필드가 다 필요하지 않고 우리가 필요한 것을 서버에게 전달하기 위해 **schema.py**파일을 **models.py**이 있는 같은 디렉토리에 만들고 **Book** 모델의 스키마를 작성한다.
```
# schema.py
import graphene

from graphene import relay, ObjectType

from graphene_django import DjangoObjectType
from graphene_django.filter import DjangoFilterConnectionField

from bookmeapi.models import Book

class BookNode(DjangoObjectType):
    
    class Meta:
        model = Book
        filter_fields = {
            'title': ['exact','istartswith'],
            'isbn':['exact'],
            'category':['exact', 'icontains','istartswith'],
            }
        interfaces = (relay.Node, )

class Query(ObjectType):
    books = relay.Node.Field(BookNode)
    all_books = DjangoFilterConnectionField(BookNode)
    def resolve_books(self):
        return Book.objects.all()
schema = graphene.Schema(query=Query,)
```
**DjangoObjectType**은 Book모델의 노드 작성을 다루는 클래스이다. GraphQL을 가지고 모델을 표현한 가장 단순한 폼으로 노드들을 호출할 수 있다. nodes는 일반적으로 edges를 통해 연결되어 있고 GraphQL에서 **edges**는 Nodes 사이의 관계로 보여진다.
각 모델 표현이 상호 연결되거나 관련되는지 **edges**에 대해 생각해보자.
[여기](https://dev-blog.apollodata.com/explaining-graphql-connections-c48b7c3d6976)에 GraphQL 연결에 대해 좋은 설명이 있다. 주저하지 말고 가서 보자.

**DjangoFilterConnectionField**는 데이터베이스 내의 모든 모델 인스턴스의 표현을 보여주는 데 사용됩니다.

여기서 **ObjectType**은 스키마 **Query** 작성에 사용됩니다. 이는 Book 모델을 쿼리 할 때 사용할 스키마와 호출 클라이언트에 보내기 전에 데이터베이스에서 반환 할 데이터를 준비하는 방법을 graphene에 알려주기 때문입니다.

```
schema = graphene.Schema(query=Query,)
```

이것은 **settings.py** 파일에있는 **graphene** 스키마 설정으로 정보를 보냅니다.

### GraphQL Query

이제 우리는 GraphQL에 대한 간단한 쿼리 구현을 생성하여 쿼리가 시작되도록했습니다.

당신은 Django 관리자를 사용하여 모델을 간단히 채워서 자신이 가지고있는 것을 쿼리 할 수 ​​있습니다. 이 예제에서는 책 모델을 쿼리합니다.

셸에서 **python manage.py runserver** 이 명령을 실행하고 http://localhost:8000/graphql을 입력하여 브라우저에 화면을 표시합니다.
![GraphQL화면](https://cdn-images-1.medium.com/max/1600/1*lKRIyuaBSkhN-7fvL-CY5g.png)

모든 Book을 서버에 쿼리하기 위해 대화형 콘솔에서 아래를 실행합니다.
```
query {
  allBooks {
    edges {
      node {
        id
        title
        isbn
        
      }
    }
  }
}
```
콘솔에서 다음과 같이 보입니다.
![GraphQL화면](https://cdn-images-1.medium.com/max/1600/1*YMsWjeON1Erqkp-uFOdMnQ.png)
여기서는 서버에서 반환 할 내용을 지정합니다.

id로 책을 쿼리 해 봅시다. 다음은 콘솔에서의 모습입니다.
![GraphQL화면](https://cdn-images-1.medium.com/max/1600/1*H-eV2JTJ32hhkRiDgksMnA.png)

### 빠른 설명

```
query BookById($bookId: ID!){
  books(id:$bookId) {
    title
    category
  }
}
```

query 키워드 다음에 "BookById"라는 이름을 지정할 수 있습니다. 이것을 쿼리를 식별하는 방법으로 생각하십시오. "($bookId:ID!)"키 : 값 쌍은 우리가 ID 유형의 bookId에서 전달할 쿼리를 말하기 위해 사용합니다! (NULL이 아님).

두 번째 줄에서는 **query** 클래스에 정의 된 books **query** 메서드를 호출하고 변수 **$bookId**에 정의 된 ID를 전달합니다.이 메서드는 콘솔 오른쪽의 문서에서도 찾을 수 있습니다.

```
# Query variable
{"bookId": "Qm9va05vZGU6MQ=="}
```

그런 다음 GraphQL이 완료시 **title**과 **category**를 반환하도록 지시합니다.

결과는 매우 멋진 json으로 돌아온 것입니다.
```
{
  "data": {
    "books": {
      "title": "The Helper",
      "category": "Fiction"
    }
  }
}
```
아직 끝난거야? 아니? 글쎄요, 당장은 어쩌면 우리는 여전히 Python / Django를 사용하여 GraphQL에서 Mutation을 살펴 보겠습니다.

이 정보가 도움이된다고 생각하면 좋아하고 공유하는 것을 잊지 마십시오.

[원문](https://medium.com/@jamesvaresamuel/mutation-and-query-in-graphql-using-python-django-part-1-5bd4bce2b2a3)