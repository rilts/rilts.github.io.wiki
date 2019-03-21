# [Python] Django튜토리얼 - 범용업무 Web 어플리케이션을 빠른 속도로 만들자.

## 이 문서에 대해서
Python의 Web 어플리케이션 프레임워크 "Django"에 대한 튜토리얼 문서입니다.

Django는 정의 된 데이터 모델을 바탕으로 목록 화면과 입력 화면을 동적으로 출력하는 "클래스 기반 범용 뷰 (class-based generic views)"라는 구조가 있습니다.

이를 활용하면 간단한 CRUD작업(등록·참조·갱신·삭제)을 할 Web 어플리케이션을 단시간에 작성할 수 있습니다. 또한 Django 사용자 관리 기능을 추가하여 Heroku 등의 플랫폼에 배포하면 인터넷상에서 운용 할 수 있습니다.

Django튜토리얼은 양질의 튜토리얼을 인터넷에서 읽을 수 있지만 클래스 기반 범용 뷰의 활용까지 다루고 있는 것은 적고, 문서들 중 하나의 실용적인 어플리케이션이 완성 될 정도로 요약한 것을 있었으면 해서 스스로 써 보았습니다.

이 문서에서는 소규모의 정보 공유 도구를 가정한 샘플 코드를 소개합니다.

실용적인 것을 목표로했기 때문에 많이 활용해 주시면 기쁘겠습니다.


참고：Django에서 클래스범용뷰 입문과 사용방법 샘플


**구축환경**
  * python 3.7.0
  * Django 2.1.3

## 이 문서로 만들 것들
샘플로 명부어플리케이션을 만들겠습니다.

** 화면 이미지 **

![테스트](https://cdn-images-1.medium.com/max/800/1*vyKBu61QHx53kde8g_ANXg.png)

모델에서 관리하는 것은 인물정보입니다.
이 모델에 대해 아래 기능을 붙입니다.
* 등록, 조회, 갱신, 삭제
* 검색, 정렬, 페이지처리
* 로그인, 유저관리 (Django 기본기능을 이용)

나중에 기술하겠지만, 클래스베이스범용 뷰 는 모델 변경에 따라서 화면 출력항목도 변경되기 때문에 이것을 태스크 관리 툴이나 장부관리 툴로 쉽게 변경할 수 있습니다. 자유롭게 변경하세요.

### 샘플코드

Github에 프로젝트 샘플 코드를 올렸습니다.

어플리케이션의 실행에는 사전에 python 설치가 필요합니다.

다운로드후 터미널에서 프로젝트 폴더로 이동하여 아래 명령을 차례로 실행하면 어플르케이션이 시작됩니다. 브라우저에서 http://localhost:8000 으로 접근하여 createsuperuser로 입력한 ID, PASS를 사용해 로그인하세요.

* Windows
```
python -m venv env
env\Scripts\activate
pip install -r requirements.txt
manage.py migrate
manage.py createsuperuser 
manage.py runserver
```
* MacOS/Linux
```
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser 
```

### 인터넷에 게시하는 방법

이 샘플은 인터넷에 공개하고 PC 나 스마트 폰에서 실제로 사용할 수 있습니다.

인터넷에 게시하려면 뭔가의 방법으로 인터넷에 연결된 서버를 준비하고 설정 작업을 할 필요가 있습니다 (이를 배포라고 합니다). PaaS라는 유형의 클라우드 서비스라면 아주 쉽게 배치 작업이 완료됩니다.

튜토리얼 [Django Girls Tutorial](https://tutorial.djangogirls.org/ko/)의 현재 버전에서는 [PythonAnywhere](https://www.pythonanywhere.com/)라는 PaaS서비스에 배포하는 방법을 설명하고 있습니다.

* [Django Girls Tutorial - 배포!](https://tutorial.djangogirls.org/ko/deploy/)

하지만 PythonAnywhere는 한국어 정보가 없기 때문에 운영면에서 어려운 점이 있습니다. 그 때문에 Django Girls Tutorial의 이전 버전에서 소개하고 있던 Heroku를 이용하는 것을 추천합니다.

* [Django Girls Tutorial - 배포! Heroku편]()

기본적으로는 본문의 순서대로 괜찮습니다만 아래의 두가지가 다르기 때문에 적절히 수정해 주세요.
* Procfile에 있는 프로젝트명 mysite는 자신이 붙인 프로젝트명으로 변경한다. 샘플 그대로라면 project가 된다.
```
Procfile

web: gunicorn project.wsgi
```
* 튜토리얼내의 psycopg2의 버전은 2.5.4를 자정하고 있지만 이대로는 heroku 에서 너무 오래되었기 때문에 사용할 수 없다는 에러가 나온다.(2018/03/12 현재) 최신판 2.7.4로 바꾸어서 해결하였다.
```
requirements.txt

psycopg2==2.7.4
```

## 사전 필요 지식 (참고자료)
### 튜토리얼 일람
이 문서에서는 문서내에서 어플리케이션을 완성하는 것을 목표로 Django의 세세한 조작의 설명은 생략하는 부분이 있습니다. 그 대신 Django의 공식 튜토리얼과 마찬가지인 [Django Girls Tutorial](https://tutorial.djangogirls.org/ko/)에서 각 항목에 해당하는 페이지를 참고하는 문서로 링크를 걸었습니다.

그래도 설명이 부족한 점이 있을 수 있기 때문에 필요할 때 다른 튜토리얼 문서를 참고해 주세요. Qiita라면 아래 기사를 추천합니다.
* [Python Django입문 (1)]()
<!--- https://qiita.com/kaki_k/items/511611cadac1d0c69c54 --->
* [Python Django 튜토리얼 정리]()
<!--- https://qiita.com/maisuto/items/17653f344d1f64afa019 --->
* [Django에서의 개발 요약]()
<!--- https://qiita.com/zaburo/items/0e15f6c150caa13ca34c --->
* [Django REST Framework을 사용하여 빠르게 API 구현하기]()
<!--- https://qiita.com/kimihiro_n/items/86e0a9e619720e57ecd8 --->
  ※WebAPI 문서이지만 Web어플리케이션에서도 구조는 거의 같음

### 서적 정보
없음

## 어플리케이션 작성

### 작업 개요
#### 객체명에 대해서
샘플 코드에서는 범용 어플리케이션으로서 사용하기때문에 아래와 같이 이름을 붙입니다.
커스터마이징할 경우 구체적인 이름으로 바꿔 주세요.

| | |
|----|----|
| 프로젝트 | project |
| 어플리케이션 | app |
| 모델 | Item |

### 작업 순서
이 문서에서는 아래의 순서대로 작업을 진행합니다.

| 순서 | 작업내용 | 작업파일 |
|-----|--------|--------|
|1| 프로젝트 작성 | |
|2| 설정 파일 편집 | project/settings.py |
|3| 모델 작성 | app/models.py |
|4| 데이타베이스작성 | |
|5| 관리사이트 작성 | app/admin.py, app/apps.py |
|6| ★폼 작성 | app/forms.py |
|7| ★필터 작성 | app/filters.py |
|8| 뷰 작성 | app/urls.py, app/views.py, project/urls.py |
|9| 템플레트 작성 | app/templates/* 등 |

★항목에서 만드는 것은 클래스기반범용 뷰에서 지정하는 보조 클래스입니다.

지정하지 않으면 기본 설정이 사용되기 때문에 작업을 하지않아도 동작하는데에는 문제 없습니다. 일단 완성시키고 나중에 만들어도 괜찮습니다.

### Django의 MVC 패턴
Django에서는 일반적인 Web프레임워크와 마찬가지로 MVC패턴을 사용합니다.

참고 : [MVC모델에 대해서]()
<!--- https://qiita.com/s_emoto/items/975cc38a3e0de462966a --->

단 각 요소의 호칭이 달라서 MTV(Model, View, Template)이라고 부릅니다.

|일반 MVC|Django MVT|
|---|---|
|Modle|Model|
|View|Template|
|Controller|View|

번잡하지만 **Django의 View**는 일반적인 **MVC의 Controller**에 해당한다는 점에 주의 합시다.

### 순서 1. 프로젝트 작성
[Django Girls Tutorial 해당 페이지]
* [Django를 설치하자](https://tutorial.djangogirls.org/ko/django_installation/)
* [프로젝트를 작성하자](https://tutorial.djangogirls.org/ko/django_start_project/)
* [Django모델](https://tutorial.djangogirls.org/ko/django_models/)의 Creating an application

우선 기본대로 다음 명령으로 프로젝트 및 어플리케이션을 만듭니다.

※ 본 문서의 터미널 명령은 Windows 환경을 전제로하고 있습니다. Mac에서 사용하는 경우 적절히 바꾸어 주세요.
```
mkdir project
cd project
python -m venv env
env\Scripts\activate
pip install django django-crispy-forms django-filter
django-admin startproject project .
manage.py startapp app
```

실행후 디렉토리는 아래와 같은 상태가 됩니다.
```
project
│  manage.py
├─app
│  │  __init__.py
│  │  admin.py
│  │  apps.py 
│  │  models.py
│  │  tests.py
│  │  views.py
│  ├─migrations
│  │  __init__.py
└─project
      __init__.py
      settings.py
      urls.py
      wsgi.py
```

이 상태에 대해 향후 작업에 사용할 폴더와 빈 파일을 작성하십시오.

아래의 그림에서 ★표시가 된 부분입니다.

이것이 최종 형태이므로 이후의 작업에서 파일을 만들지 않습니다. (자동 생성 제외)

**responsive-paginate.js**는 REST 대응을 위한 Javascript 라이브러리입니다. 화면 폭에서 넘친 페이징을 자동으로 생략합니다. 샘플 코드의파일은 Bootstrap4에 맞춰 수정한 것으로, 샘플 코드 파일을 그대로 복사하여 사용하십시오.

* 공식페이지 : [rPage: Highly responsive pagination for Bootstrap 3](https://github.com/auxiliary/rpage)

```
project
│  manage.py
│  
├─app
│  │  admin.py
│  │  apps.py 
│  │  ★filters.py 
│  │  ★forms.py 
│  │  models.py
│  │  tests.py
│  │  ★urls.py 
│  │  views.py
│  │  __init__.py
│  ├─★static 
│  │  └─★app
│  │      ├─★css 
│  │      │      ★app.css 
│  │      └─★js 
│  │          │  ★app.js 
│  │          └─ ★plugins 
│  │              └─ ★responsive-paginate.js
│  │             
│  ├─migrations
│  │      __init__.py
│  ├─★templates  
│  │  └─★app  
│  │          ★item_card.html 
│  │          ★item_confirm_delete.html 
│  │          ★item_detail.html 
│  │          ★item_filter.html 
│  │          ★item_form.html 
│  │          ★_base.html 
│  │          ★_pagination.html 
│  └─★templatetags 
│          ★item_extras.py 
└─project
        settings.py
        urls.py
        wsgi.py
        __init__.py
```

### 추가 패키지 설명

pip install 명령으로 django 이외의 추가 패키지를 인스톨 합니다. 각 패키지 내용은 아래와 같습니다.

|패키지명|설명|
|---|---|
|django-crispy-forms|입력폼의 HTML을 Bootstrap에 맞춤|
|django-filter| 검색 기능 추가|

### 순서2. 설정 파일 편집

[Django Girls Tutorial 해당 페이지]
* [프로젝트를 작성하자](https://tutorial.djangogirls.org/ko/django_start_project/)의 Changing settings

메인 설정 파일을 편집합니다.
먼저 INSTALLED_APPS에 추가 한 패키지와 이번에 만들 app을 추가합니다.

* project/settings.py
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'crispy_forms',  #추가
    'app', #추가
]
```

다음은 로케일 설정을 변경합니다.
"Internationalization"절을 찾아 LANGUAGE_CODE과 TIME_ZONE을 변경합니다. 이제 관리사이트나 오류 메시지가 한국어로 나옵니다.

```
# Internationalization
# https://docs.djangoproject.com/en/2.1/topics/i18n/

LANGUAGE_CODE = 'ko-KR'

TIME_ZONE = 'Asia/Seoul'
```

마지막 추가분입니다. 파일의 마지막에 다음 내용을 추가합니다.

```
# 관리사이트의 로그인 기능을 통상의 로그인기능으로 사용
LOGIN_URL='admin:login'
LOGOUT_REDIRECT_URL='/'

# django-crispy-forms 설정
CRISPY_TEMPLATE_PACK = 'bootstrap4'
```

### 순서3. 모델 작성
[Django Girls Tutorial 해당 페이지]
* [Django 모델](https://tutorial.djangogirls.org/ko/django_models/)

`app/models.py`를 편집하여 모델을 정의합니다.

명부어플리케이션이기 때문에 이름·연령·성별·비고·등록일을 정의했습니다.

```
app/models.py


from django.db import models
from django.core import validators


class Item(models.Model):

    SEX_CHOICES = (
        (1, '남성'),
        (2, '여성'),
    )

    name = models.CharField(
        verbose_name='이름',
        max_length=200,
    )
    age = models.IntegerField(
        verbose_name='연령',
        validators=[validators.MinValueValidator(1)],
        blank=True,
        null=True,
    )
    sex = models.IntegerField(
        verbose_name='성별',
        choices=SEX_CHOICES,
        default=1
    )
    memo = models.TextField(
        verbose_name='비고',
        max_length=300,
        blank=True,
        null=True,
    )
    created_at = models.DateTimeField(
        verbose_name='등록일',
        auto_now_add=True
    )

    # 이하는 관리사이트상의 표시설정
    def __str__(self):
        return self.name

    class Meta:
        verbose_name = '아이템'
        verbose_name_plural = '아이템'

```

필드의 종류는 바로 알수 있도록 하고 여기에서 사용한 각 옵션에 대한 설명은 다음과 같습니다.

|옵션|설명|
|-|-|
|auto_now_add|추가시에 현재시간을 설정|
|blank|입력필수(디폴트 True 임을 주의)|
|choices|선택지의 자동생성|
|default|디폴트값|
|max_length|문자길이|
|validators|밸리데이션추가|
|verbose_name|폼 자동생성시 표시명|

그 외에도 많은 필드와 옵션을 사용할 수 있습니다. 자세한 내용은 공식 사이트를 참조하십시오.

[공식사이트 모델 필드 일람](https://docs.djangoproject.com/ko/2.1/ref/models/fields/#field-types)

### 순서4. 데이터베이스작성
[Django Girls Tutorial 해당 페이지]
* [Django 모델](https://tutorial.djangogirls.org/ko/django_models/)의 데이터베이스에 모델을 위한 테이블 만들기

모델 정의후에 데이타베이스 작성을 실행합니다.

마이그레이션 커멘드를 실행해 주세요.

[마이그레이션 설명문서]()
<!--- https://qiita.com/okoppe8/items/c9f8372d5ac9a9679396 --->

커맨드
```
manage.py makemigrations
manage.py migrate
```

디폴트로 sqlite3 파일이 프로젝트 아래에 생성됩니다.

Django는 sqlite3 이외에 PostgreSQL·MySQL·Oracle에 대응하고 있습니다.

데이터베이스 서버를 사용하고 싶은 경우 project/settings.py의 "DATABASES"을 변경합니다. 각 데이터베이스의 설정 방법은 공식 사이트에 있습니다.

[공식 사이트 데이타베이스 설정](https://docs.djangoproject.com/ko/2.1/ref/databases/)

### 순서5. 관리사이트용 설정
[Django Girls Tutorial 해당 페이지]
* [로그인 페이지 만들기](https://tutorial.djangogirls.org/ko/django_admin/)

아래에서 Django 관리 사이트도 설정합니다.
`app/admin.py`와 `app/apps.py`을 편집하십시오.
admin.py에서 관리 모델의 등록, app/apps.py에서 app 이름의 표시를 변경합니다.

```
app/admin.py


from django.contrib import admin
from .models import Item

@admin.register(Item)
class ItemAdmin(admin.ModelAdmin):
    pass
```
```
app/apps.py


from django.apps import AppConfig

class SampleAppConfig(AppConfig):
    name = 'app'
    verbose_name = '어플리케이션'
```

데이터베이스에 관리자유저를 만듭니다. 다음 명령을 실행하여 ID와 PASS를 설정합니다.

커맨드
```
manage.py createsuperuser
```

완료후 개발서버를 기동합니다.
커맨드
```
manage.py runserver
```

브라우저에서 http://localhost:8000/admin/ 에 액세스하십시오.

로그인 화면에서 방금 전에 설정한 ID와 PASS를 사용합니다.

설정이 잘못되지 않으면 다음과 같이 메뉴가 나타납니다 "아이템"링크에서 신규 아이템을 만들 수 있습니다.

![신규아이템](https://drive.google.com/file/d/13IhlaO8J7lTRRqVyUE2e895crXJfscPy/view?usp=sharing)

덧붙여서 관리 사이트는 매우 유용하고, 이 문서에서 만드는 내용 정도라면 어플리케이션은 만들지 않고도 운용할 수 있는 정도입니다.

## 순서6. 폼 작성
[Django Girls Tutorial 해당 페이지]
* [폼 만들기](https://tutorial.djangogirls.org/ko/django_forms/)
* [여기도 참고로]()
<!--- https://qiita.com/okoppe8/items/b8b110803a89b09b00bd --->

입력 폼을 생성하는 설정 클래스를 정의합니다. 여기에서 설정한 내용은 Item 모델의 원래 설정에 추가하여 그대로 위의 이미지의 빨간색 부분에 반영됩니다.

여기에서는 HTML 태그에 속성 추가, 성별의 선택을 셀렉트박스에서 라디오 버튼으로 변경합니다.

`app/forms.py`

```
from django import forms
from .models import Item


class ItemForm(forms.ModelForm):

    class Meta:
        model = Item
        fields = ('name','age','sex','memo')
        widgets = {
                    'name': forms.TextInput(attrs={'placeholder':'記入例：山田　太郎'}),
                    'age': forms.NumberInput(attrs={'min':1}),
                    'sex': forms.RadioSelect(),
                    'memo': forms.Textarea(attrs={'rows':4}),
                  }
```

이번에는 등록화면과 갱신화면에서 동일한 폼을 사용하지만, 다른 폼을 사용하고자 할 때는 여기에서 따로따로 정의하고 뷰 정의에서 각각의 폼을 참조합니다.

## 순서7. 필터 작성

검색 폼을 생성하는 설정 클래스를 정의합니다.

이 클래스는 추가 패키지 "django-filter"의 설정입니다. 여기에 정의된 내용은 검색 목록 화면의 검색 폼에 반영됩니다.

django-filter에서는 디폴트 검색 조건은 완전일치 입니다. 이대로는 사용하기 어렵기 때문에 다음 샘플에서는 부분 일치로 변경합니다. 필터 때와 달리 모델의 필드와 같은 이름의 필드를 정의하고 설정을 재정의하는 방법을 취하고 있습니다.

order_by라는 필드를 정의하면 검색 이외에 순서를 지정할 수 있습니다.

django-filter에 대한 다음 문서를 참조하십시오.

[Django REST framework에서 django-filter를 사용하기]()
<!--- https://qiita.com/okoppe8/items/77f7f91f6878e3f324cc#フィルタの定義 --->

`app/filters.py`
```
from django_filters import filters
from django_filters import FilterSet
from .models import Item


class MyOrderingFilter(filters.OrderingFilter):
    descending_fmt = '%s （내림차순）'


class ItemFilter(FilterSet):

    name = filters.CharFilter(label='이름', lookup_expr='contains')
    memo = filters.CharFilter(label='비고', lookup_expr='contains')

    order_by = MyOrderingFilter(
        # tuple-mapping retains order
        fields=(
            ('name', 'name'),
            ('age', 'age'),
        ),
        field_labels={
            'name': '이름',
            'age': '연령',
        },
        label='정렬순서'
    )

    class Meta:

        model = Item
        fields = ('name', 'sex', 'memo',)
```


## 순서8. 뷰 작성
[Django Girls Tutorial 해당 페이지]
* [Django 뷰란 무엇인가?](https://tutorial.djangogirls.org/ko/django_views/)

여기에서 클래스 기반 범용 뷰를 사용하고 있습니다.

클래스 기반 범용 뷰는 내장된 것으로 상당한 수가 있습니다만, 이번에는 다음의 다섯 가지를 사용합니다. FilterView는 추가 패키지 django-filter 것입니다.

참고 : [클래스기반 범용 뷰의 일람](https://docs.djangoproject.com/ko/2.1/ref/class-based-views/)

|역할|클래스명|요구하는URL|HTTP메소드|
|-|-|-|-|
|검색목록화면|FilterView|/page/|GET|
|상세화면|DetailView|/page/id|GET|
|등록화면|CreateView|/page/|GET,POST|
|갱신화면|UpdateView|/page/id|GET,POST|
|삭제화면|DeleteView|/page/id|GET,POST|

### app/views.py 작성

views.py에 뷰를 정의합니다.

앞서 언급한 5개의 클래스 기반 범용 뷰를 상속한 클래스를 만듦니다.

각 뷰에서 `LoginRequiredMixin`라는 클래스를 상속하고 있습니다 만, 이것은 로그인하지 않은 사용자가 액세스할 때 로그인 화면으로 전환시키는 설정을 추가하는 것입니다.

FilterView에 로직이 있지만, 상세 페이지에서 목록 페이지로 돌아올 때 검색 조건을 유지하고 다시 표시하기위한 처리입니다.

`app/views.py`
```
from django.contrib.auth.mixins import LoginRequiredMixin
from django.urls import reverse_lazy
from django.views.generic import ListView, DetailView
from django.views.generic.edit import CreateView, UpdateView, DeleteView
from django_filters.views import FilterView

from .models import Item
from .filters import ItemFilter
from .forms import ItemForm


# Create your views here.
# 검색목록화면
class ItemFilterView(LoginRequiredMixin, FilterView):
    model = Item
    filterset_class = ItemFilter
    # 디폴트 정렬순서를 새로운 순으로 한다
    queryset = Item.objects.all().order_by('-created_at')

    # 쿼리 미지정시에는 전건 검색을 하기위해 아래 옵션을 지정（django-filter2.0이후）
    strict = False

    # 1페이지당의 표시건수
    paginate_by = 10

    # 검색조건을 세션에 저장 or 꺼내기
    def get(self, request, **kwargs):
        if request.GET:
            request.session['query'] = request.GET
        else:
            request.GET = request.GET.copy()
            if 'query' in request.session.keys():
                for key in request.session['query'].keys():
                    request.GET[key] = request.session['query'][key]

        return super().get(request, **kwargs)


# 상세화면
class ItemDetailView(LoginRequiredMixin, DetailView):
    model = Item


# 등록화면
class ItemCreateView(LoginRequiredMixin, CreateView):
    model = Item
    form_class = ItemForm
    success_url = reverse_lazy('index')


# 갱신화면
class ItemUpdateView(LoginRequiredMixin, UpdateView):
    model = Item
    form_class = ItemForm
    success_url = reverse_lazy('index')


# 삭제화면
class ItemDeleteView(LoginRequiredMixin, DeleteView):
    model = Item
    success_url = reverse_lazy('index')
```

### app/urls.py 작성
[Django Girls Tutorial 해당 페이지]
* [Django urls란 무엇인가?](https://tutorial.djangogirls.org/ko/django_urls/)

View 정의 후에 클래스 기반 범용 뷰로 라우팅을 설정합니다.

`app/urls.py`
```
from django.urls import path
from .views import ItemFilterView, ItemDetailView, ItemCreateView, ItemUpdateView, ItemDeleteView


urlpatterns = [
    # 목록화면
    path('',  ItemFilterView.as_view(), name='index'),
    # 상세화면
    path('detail/<int:pk>/', ItemDetailView.as_view(), name='detail'),
    # 등록화면
    path('create/', ItemCreateView.as_view(), name='create'),
    # 갱신화면
    path('update/<int:pk>/', ItemUpdateView.as_view(), name='update'),
    # 삭제화면
    path('delete/<int:pk>/', ItemDeleteView.as_view(), name='delete'),
]
```

### project/urls.py 편집
라우팅 설정을 합니다. 관리기능(admin)은 그대로 두고 사이트로 접근을 어플리케이션으로 라우팅합니다.
```
project/urls.py


from django.contrib import admin
from django.urls import path, include 

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('app.urls')),
]
```

이것으로 사이트로의 접근이 각 클래스 기반 범용 뷰에 라우팅되도록 되었습니다.

## 순서9. 템플릿 작성
[Django Girls Tutorial 해당 페이지]
* [템플릿에 표시하기](https://tutorial.djangogirls.org/ko/django_templates/)
* [CSS로 이쁘게 하기](https://tutorial.djangogirls.org/ko/css/)
* [템플릿 확장하기](https://tutorial.djangogirls.org/ko/template_extending/)
* [어플리케이션 확장하기](https://tutorial.djangogirls.org/ko/extend_your_application/)

### 템플릿 작성 기본방침
Django의 표준 템플릿은 확장자 ".html"파일에서 `{{}}`또는 `{%%}`을 사용하여 처리를 포함 형식입니다. 템플릿을 부품화하여 하나의 페이지에서 여러 템플릿을 호출 할 수 있습니다.

일반적인 기본 방침으로는 html 파일의 내용을 body 태그의 바깥 쪽과 안쪽에 나누어 바깥쪽(HEAD 태그와 공통으로 읽는 Javascript 라이브러리 기술)을 "_base.html"라는 이름의 공통 템플릿으로, 안쪽 부분을 개별로 만들어가는 것입니다.

### 템플릿 태그
템플릿에서 모델의 값을 이용할 때 bool 값을 "참 : 거짓" 으로 표시를 변환하거나 로그인 유저의 이름을 표시하거나 다양한 기능을 제공하는 것이 템플릿 태그입니다.

내장 템플릿 태그도 꽤 많은 수가 있습니다. 또한 스스로 만들 수도 있습니다.

표시상의 문제는 템플릿 태그를 공부하면 해결하는 경우가 많기 때문에 우선 공식 사이트의 설명을 읽어 보자.

공식사이트 : [내장 템플릿 목록](https://docs.djangoproject.com/ko/2.1/ref/templates/builtins/)

이번 샘플에서는 아래 템플릿태크를 사용하고 있습니다.

|템플릿명|설명|
|-|-|
|date|날짜형 표시 포맷을 지정|
|linebreaksbr|개행을 `<br>`로 변경|
|get_FOO_display|choices표시값을 사용(태그아님)|

### 클래스기반 범용 뷰의 디폴트 템플릿명
클래스 기반 범용 뷰에서 `template`을 정의하지 않는 경우, Model에서 지정한 모델명에 붙은 파일 명의 템플릿이 호출됩니다. 그 명명 규칙에 따라 템플릿을 app/templates/app/ 아래에 배치합니다.

|기능|클래스명|템플릿명|
|-|-|-|
|검색목록화면|FilterView|item_filter.html|
|상세화면|DetailView|item_detail.html|
|등록화면|CreateView|item_form.html|
|갱신화면|UpdateView|item_form.html|
|삭제화면|DeleteView|item_confirm_delete.html|

※ [item]는 Model 필드에서 지정한 클래스명. 다른 모델명의 경우 대체합니다.

### 페이징기능에 대해서
페이징 기능은 여기의 사이트를 참고했습니다.

[ganbaruyo.net 페이징 기능 추가 [Django]]()
<!--- https://ganbaruyo.net/details/add-pagination-to-django-class-base-view/ --->

그러나 이대로는 사전에 검색을 했을 경우, 페이지 이동시에 검색 변수를 받을 수 없는 문제가 있습니다.

이것에 대해서도 해결책이 있었습니다. 이 사이트의 내용을 그대로 사용하겠습니다.

[AWS/PHP/Python 미니메모 Django의 paginate에 GET 변수 전달 기능 추가]()
<!--- http://hideharaaws.hatenablog.com/entry/2015/01/16/002813 --->

이 내용에 근거 해 작성한 것이 다음의 코드입니다.

`·app/templatetags/item_extras.py`
```
from django import template

register = template.Library()

@register.simple_tag
def url_replace(request, field, value):
    dict_ = request.GET.copy()
    dict_[field] = value
    return dict_.urlencode()
```
여기에 정의 된 'url_replace'을 '_pagination.html'에서 사용하고 있습니다.

### 샘플코드

`・app/templates/app/_base.html`

공통템플릿
```
{% load static %}
<!DOCTYPE html>
<html lang="ko">

<head>
    <!-- Required meta tags always come first -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <meta http-equiv="x-ua-compatible" content="ie=edge">
    <title>어플리케이션명</title>
    <!-- Bootstrap CSS -->
    <link href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm"
        crossorigin="anonymous">
    <link href="{% static "app/css/app.css" %}" rel="stylesheet">
</head>

<body>
    <nav class="navbar navbar-expand-lg navbar-light bg-light">
        <a class="navbar-brand" href="#">어플리케이션명</a>
        <button type="button" class="navbar-toggler" data-toggle="collapse" data-target="#Navber" aria-controls="Navber" aria-expanded="false"
            aria-label="내비게이션의 전환">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="Navber">
            <ul class="navbar-nav mr-auto">
                <li class="nav-item">
                    <a class="nav-link" href="{% url 'admin:index'%}">관리사이트</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="{% url 'admin:logout'%}">로그아웃</a>
                </li>
            </ul>
        </div>
        <!-- /.navbar-collapse -->
    </nav>
    {% block content %} 
    {% endblock %}

    <!-- jQuery first, then Tether, then Bootstrap JS. -->
    <script src="https://code.jquery.com/jquery-3.3.1.min.js" integrity="sha256-FgpCb/KJQlLNfOu91ta32o/NMZxltwRo8QtmkMRdAu8="
        crossorigin="anonymous"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js"></script>
    <script src="{% static "app/js/plugins/responsive-paginate.js" %}"></script>
    <script src="{% static "app/js/app.js" %}"></script>
</body>

</html>
```

`・app/templates/app/_pagination.html`
페이징 기능 부분
```
{% load item_extras %}
<ul class="pagination">
    {% if page_obj.has_previous %}
        <li class="page-item pagination-prev">
            <a class="page-link" href="?{% url_replace request 'page' page_obj.previous_page_number %}">&laquo;</a>
        </li>
    {% else %}
        <li class="disabled page-item pagination-next">
            <span class="page-link">&laquo;</span>
        </li>
    {% endif %}
    {% for page in page_obj.paginator.page_range %}
        {% if page %}
            {% ifequal page page_obj.number %}
                <li class="active page-item">
                    <span class="page-link">{{ page }}
                        <span class="page-link sr-only">(current)</span>
                    </span>
                </li>
            {% else %}
                <li class="page-item">
                    <a class="page-link" href="?{% url_replace request 'page' page %}">{{ page }}</a>
                </li>
            {% endifequal %}
        {% endif %}
    {% endfor %}
    {% if page_obj.has_next %}
        <li class="page-item pagination-next">
            <a class="page-link" href="?{% url_replace request 'page' page_obj.next_page_number %}">&raquo;</a>
        </li>
    {% else %}
        <li class="disabled page-item pagination-next">
            <span class="page-link ">&raquo;</span>
        </li>
    {% endif %}
</ul>
```

`・app/templates/app/item_card.html`
데이터 상세를 표시 상세화면과 삭제화면에서 공통으로 이용
```
<div class="row">
    <div class="col-3">
        <p>이름</p>
    </div>
    <div class="col-9">
        <p>{{ item.name }}</p>
    </div>
</div>
<div class="row">
    <div class="col-3">
        <p>연령</p>
    </div>
    <div class="col-9">
        <p>{{ item.age }}</p>
    </div>
</div>
<div class="row">
    <div class="col-3">
        <p>성별</p>
    </div>
    <div class="col-9">
        <p>{{ item.get_sex_display }}</p>
    </div>
</div>
<div class="row">
    <div class="col-3">
        <p>비고</p>
    </div>
    <div class="col-9">
        <p>{{ item.memo|linebreaksbr }}</p>
    </div>
</div>
<div class="row">
    <div class="col-3">
        <p>등록일</p>
    </div>
    <div class="col-9">
        <p>{{ item.created_at|date:"Y/m/d G:i:s" }}</p>
    </div>
</div>
```

`・app/templates/app/item_confirm_delete.html`
삭제화면
```
{% extends "./_base.html" %}
<!--  -->
{% block content %}
<div class="container">
    <h2 class="text-center">데이타삭제</h2>
    <p>이 데이터를 삭제합니다. 계속 하시겠습니까?</p>

    <form action="" method="post">
        {% csrf_token %}
        <div class="row">
            <div class="col-12">
                <div class="float-right">
                    <a class="btn btn-outline-secondary" href="{% url 'index' %}">돌아가기</a>
                    <input type="submit" class="btn btn-outline-secondary" value="삭제" />
                </div>
            </div>
        </div>
        {% include "./item_card.html" %}
        <div class="row">
            <div class="col-12">
                <div class="float-right">
                    <a class="btn btn-outline-secondary" href="{% url 'index' %}">돌아가기</a>
                    <input type="submit" class="btn btn-outline-secondary" value="삭제" />
                </div>
            </div>
        </div>
    </form>
</div>
{% endblock %}
```

`・app/templates/app/item_detail.html`
상세화면
```
{% extends "./_base.html" %}
{% block content %}
<div class="container">
    <h2 class="text-center">상세표시</h2>
    <div class="row">
        <div class="col-12">
            <a class="btn btn-outline-secondary float-right" href="{% url 'index' %}">돌아가기</a>
        </div>
    </div>
    <!--  -->
    {% include "./item_card.html" %}
    <div class="row">
        <div class="col-12">
            <a class="btn btn-outline-secondary float-right" href="{% url 'index' %}">돌아가기</a>
        </div>
    </div>
</div>
{% endblock %}
```

`・app/templates/app/item_filter.html`
검색 목록 화면
```
{% extends "./_base.html" %}
{% block content %} 
{% load crispy_forms_tags %}
<div class="container">
    <div id="myModal" class="modal fade" tabindex="-1" role="dialog">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">검색조건</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="닫기">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <form id="filter" method="get">
                    <div class="modal-body">
                        {{filter.form|crispy}}
                    </div>
                </form>
                <div class="modal-footer">
                    <a class="btn btn-outline-secondary" data-dismiss="modal">돌아가기</a>
                    <button type="submit" class="btn btn-outline-secondary" form="filter">검색</button>
                </div>
            </div>
        </div>
    </div>
    <div class="row">
        <div class="col-12">
            <a class="btn btn-secondary filtered" style="visibility:hidden" href="/?page=1">검색 해제</a>
            <div class="float-right">
                <a class="btn btn-outline-secondary" href="{% url 'create' %}">신규</a>
                <a class="btn btn-outline-secondary" data-toggle="modal" data-target="#myModal" href="#">검색</a>
            </div>
        </div>
    </div>

    <div class="row" >
        <div class="col-12">
            {% include "./_pagination.html" %}
        </div>
    </div>

    <div class="row">
        <div class="col-12">
            <ul class="list-group">
                {% for item in item_list %}
                <li class="list-group-item">
                    <div class="row">
                        <div class="col-3">
                            <p>이름</p>
                        </div>
                        <div class="col-9">
                            <p>{{ item.name }}</p>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-3">
                            <p>등록일</p>
                        </div>
                        <div class="col-9">
                            <p>{{item.created_at|date:"Y/m/d G:i:s"}}</p>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-12">
                            <div class="float-right">
                                <a class="btn btn-outline-secondary " href="{% url 'detail' item.pk %}">상세</a>
                                <a class="btn btn-outline-secondary " href="{% url 'update' item.pk %}">편집</a>
                                <a class="btn btn-outline-secondary " href="{% url 'delete' item.pk %}">삭제</a>
                            </div>
                        </div>
                    </div>
                </li>
                {% empty %}
                <li class="list-group-item">
                    대상 데이터가 없습니다.
                </li>
                {% endfor %}
            </ul>
        </div>
    </div>
    <div class="row" >
        <div class="col-12">
            <div class="float-right">
                <a class="btn btn-outline-secondary" href="{% url 'create' %}">신규</a>
                <a class="btn btn-outline-secondary" data-toggle="modal" data-target="#myModal" href="#">검색</a>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

`・app/templates/app/item_form.html`
등록화면, 갱신화면 (공통)

```
{% extends "./_base.html" %}
{% load crispy_forms_tags %}
{% block content %}
{{ form.certifications.errors }}
<div class="container">
    <div class="row">
        <div class="col-12">
            <h2 class="text-center">데이타입력</h2>
        </div>
    </div>
    <div class="row">
        <div class="col-12">
            <div class="float-right">
                <a class="btn btn-outline-secondary" href="{% url 'index' %}">돌아가기</a>
                <a class="btn btn-outline-secondary save" href="#">저장</a>
            </div>
        </div>
    </div>
    <div class="row">
        <div class="col-12">
            <form method="post" id="myform">
                {%crispy form%}
            </form>
        </div>
    </div>
    <div class="row">
        <div class="col-12">
            <div class="float-right">
                <a class="btn btn-outline-secondary" href="{% url 'index' %}">돌아가기</a>
                <a class="btn btn-outline-secondary save" href="#">저장</a>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

공통 css/js

`・app/static/app/css/app.css`
```
.row{
    margin-top:3px;
    margin-bottom:3px;
}
```

### rPage에 대해

페이지 네이션 (특정 페이지로 링크)이 많을 때 화면 폭에서 넘치는 분을 자동으로 생략 플러그인입니다.

`app/static/app/js/app.js`

```
// 입력폼에서 리턴키 입력시에 송신시키지 않음
$('#myform').on('sumbit', function (e) {
    e.preventDefault();
})

// 연속 송신 방지
$('.save').on('click', function (e) {
    $('.save').addClass('disabled');
    $('#myform').submit();
})

// 검색 해제 의 표시제어
conditions = $('#filter').serializeArray();
$.each(conditions, function(){
    if(this.value){
        $('.filtered').css('visibility','visible')
    }
})

// 페이징의 REST 대응
// https://auxiliary.github.io/rpage/
$(".pagination").rPage();
```

이상으로 어플리케이션 작성이 완료됩니다.

## 샘플 어플리케이션 사용 방법
이 어플리케이션의 운영방법에 대해서 간단히 설명합니다.

### 유저 작성
우선 createsuperuser로 작성한 유저로 로그인합니다. 어플리케이션이 표시되면 상단 메뉴의 관리사이트를 클릭합니다.

그 후, 관리사이트의 유저 추가를 클릭하고 이용할 사람만큼의 유저를 작성합시다.

유저정보의 설정에서는 반드시 "스태프 권한"에 체크해 주세요. 샘플어플리케이션에서는 관리사이트어플리케이션 로그인화면을 통상의 로그인 기능으로서 사용하기 때문에 이 설정이 필요합니다.

각자가 로그인 화면을 구현한다면 "직원 권한"은 필요하지 않습니다. 구현할 로그인 화면을 만드는 방법은 다음 기사를 참고해 주세요.
[Django2에서 사용자 인증 (로그인 인증)를 구현하는 튜토리얼 -2- 가입 및 로그인 로그 아웃]()
<!--- https://it-engineer-lab.com/archives/544 --->
[Django에서 로그인 처리 만들기]()
<!--- https://qiita.com/maueki/items/d28fd2a170d42e745376 --->
[narito 블로그 Django 로그인 화면을 직접 만들기]()
<!--- https://torina.top/detail/222/ --->

### 패스워드 변경
사용자 생성 후 각 사용자로 로그인하도록 요청합니다.

스태프유저는 아무런 권한도 없는 경우에도 암호 변경만은 가능합니다. 아래 링크를 변경할 수 있습니다.
