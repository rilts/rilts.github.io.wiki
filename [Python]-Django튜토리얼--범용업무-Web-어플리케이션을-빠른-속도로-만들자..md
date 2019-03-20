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