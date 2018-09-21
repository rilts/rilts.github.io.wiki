이전에는 서버 측에서의 GraphQL 쿼리 메소드의 코드 구현과 Interactive Graphql 콘솔을 사용하여 클라이언트를 통해 데이터베이스에서 데이터를 쿼리 (가져 오기)하는 방법을 살펴 보았습니다. 이 부분에서는 GraphQL Mutation을 고려해야합니다!

[Source Code](https://github.com/andela-sjames/Bookmeapi/blob/master/bookme/bookmeapi/schema.py) / [Source Repo](https://github.com/andela-sjames/Bookmeapi)

### GraphQL Mutation

graphql의 Mutation은 RESTFUL 서비스의 PUT, DELETE, UPDATE, POST 및 PATCH HTTP 동사 / 메소드와 동일합니다. 우리는 또한 mutation이 서버 측 데이터를 수정하기 위해 graphql이 사용하는 것이라고 말할 수 있습니다.

### Django-Server-Implementation(GraphQL)

우리가 질의를 작성한 이전 파트의 책 모델에서와 마찬가지로, 그것을위한 mutation을 만들자

schema.py 파일로 돌아가서 우리 서버의 책 모델에 대한 **Create** 및 **Update** Mutation을 소개합시다.

```
# schema.py
...
import graphene
from graphene import InputObjectType
class BookCreateInput(InputObjectType):
    """
    Class defined to accept input data 
    from the interactive graphql console.
    """
    title = graphene.String(required=False)    
    isbn = graphene.String(required=False)    
    category = graphene.String(required=False)
```
클라이언트로부터 전송 된 데이터는 일반적으로이 클래스 정의를 입력 데이터로 전달합니다. 여기서 우리는 어떤 책 변이에 대해 클라이언트가 기대하는 필드를 정의합니다. 책 모델에는이 동일한 필드가 있음을 기억하십시오.

입력 클래스를 정의한 다음 할 일은 책 생성 및 업데이트 프로세스에 대한 Mutation을 정의하는 것입니다.

**schema.py**
```
class CreateBook(relay.ClientIDMutation):
  
    class Input:
        # BookCreateInput class used as argument here.
        book = graphene.Argument(BookCreateInput)

    new_book = graphene.Field(BookNode)

    @classmethod
    def mutate_and_get_payload(cls, args, context, info):

        book_data = args.get('book') # get the book input from the args
        book = Book() # get an instance of the book model here
        new_book = update_create_instance(book, book_data) # use custom function to create book

        return cls(new_book=new_book) # newly created book instance returned.


class UpdateBook(relay.ClientIDMutation):

    class Input:
        book = graphene.Argument(BookCreateInput) # get the book input from the args
        id = graphene.String(required=True) # get the book id

    errors = graphene.List(graphene.String)
    updated_book = graphene.Field(BookNode)

    @classmethod
    def mutate_and_get_payload(cls, args, context, info):

        try:
            book_instance = get_object(Book, args['id']) # get book by id
            if book_instance:
                # modify and update book model instance
                book_data = args.get('book')
                updated_book = update_create_instance(book_instance, book_data)
                return cls(updated_book=updated_book)
        except ValidationError as e:
            # return an error if something wrong happens
            return cls(updated_book=None, errors=get_errors(e))
```

```
"""Script defined to create helper functions for graphql schema."""

from graphql_relay.node.node import from_global_id

def get_object(object_name, relayId, otherwise=None):
    try:
        return object_name.objects.get(pk=from_global_id(relayId)[1])
    except:
        return otherwise

def update_create_instance(instance, args, exception=['id']):
    if instance:
        [setattr(instance, key, value) for key, value in args.items() if key not in exception]you

    
    # caution if you literally cloned this project, then be sure to have
    # elasticsearch running as every saved instance must go through 
    # elasticsearch according to the way this project is configured.
    instance.save()

    return instance

def get_errors(e):
    # transform django errors to redux errors
    # django: {"key1": [value1], {"key2": [value2]}}
    # redux: ["key1", "value1", "key2", "value2"]
    fields = e.message_dict.keys()
    messages = ['; '.join(m) for m in e.message_dict.values()]
    errors = [i for pair in zip(fields, messages) for i in pair]
    return errors
```

Mutation 클래스가 정의되면, 마지막 단계는 Mutation 클래스를 스키마 파일에 추가하는 것입니다.

```
class Mutation(ObjectType):
    create_book = CreateBook.Field()     
    update_book = UpdateBook.Field()     
schema = graphene.Schema(    
    query=Query,    
    mutation=Mutation,
)
```

### 새로운 기능 테스트…

### 재미있는 시간 !!

이제 서버 측 구현이 거의 끝났습니다. 이제는 새로운 변이 기능을 테스트해 볼 시간입니다.

평소대로 서버를 실행하고 **localhost:8000/graphql**로 이동 한 다음 서버에서 **새 책을 만들기 위한 mutation**을 만들어 봅시다

![새책만들기](https://cdn-images-1.medium.com/max/800/1*vyKBu61QHx53kde8g_ANXg.png)

Mutation

```
mutation CreateNewBook($input: CreateBookInput!){
  createBook(input: $input) {
    newBook {
      id
      title
      isbn
    }
    clientMutationId 
  }
}
```

Query Variable

```
{"input": { "book": 
  { 
    "title": "The Famous Five", 
    "isbn": "34vr34jsad", 
    "category": "Fantasy"
  }
}}
```

graphql이 동적으로 데이터를 설정하는 방식 인 쿼리 변수를 통해 전달 된 데이터로 새로운 책을 만들도록 서버에 지시합니다.

mutation 이름 "mutation CreateNewBook"은 어떤 mutation 과정이 호출되었는지를 식별하는 방법이며 "($input:CreateBookInput!)"쌍은 우리가 "입력"에 전달할 mutation을 알리는 데 사용됩니다 CreateBookInput! (NULL이 아님).

다음 줄 createBook은 정의 된 "query variable"을 통해 변수 "$input"에 전달할 책을 만드는 데 사용됩니다.

newBook ​​객체는 book 인스턴스를 만든 후에 반환 할 내용을 graphql에 알려줍니다.

서버의 기존 책을 업데이트하려면

![화면](https://cdn-images-1.medium.com/max/800/1*JmadlcqW_rSZWol_2viAyQ.png)

Mutation

```
mutation UpdateBookById($input: UpdateBookInput!) {
  updateBook(input: $input) {
    updatedBook {
      title
    }
  }
}
```

Query Variable

```
{"input": { "id": "Qm9va05vZGU6Tm9uZQ==", "book": {
  "title": "The Famous 5",
  "isbn": "599223"
}}}
```

이미 존재하는 데이터를 수정할 수 있습니다.

### 결론
여기서 우리는이 튜토리얼을 어렵게 끝내고, graphql으로 질의와 변이를 살펴보고 Python/Django를 사용하여 graphql의 서버 측 구현을 살펴 보았다. 우리는 확실히 서버 측에서 데이터를 삭제하는 방법을 보지 않았으며 아이디어를 적용하기 위해 실험 할 수 있다고 가정합니다.

이 게시물을 읽고 공유하는 데 대해 감사하고 읽고 있습니다.

---
## 원문
[원문](https://medium.com/@jamesvaresamuel/mutation-and-query-in-graphql-using-python-django-part-2-79d9852a1092)