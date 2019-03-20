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