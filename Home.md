# StudyLab wiki에 오신 것을 환영합니다.

## 1. StudyLab

```sh
StudyLab 은 자신이 가진 기술을 소개하고 필요한 내용을 얻을 수 있는 개발 관련 커뮤니티입니다.
```

## 2. 프로젝트 구성

```sh
# 화면 구현
Django-Template + Vue.js 를 활용하여 화면 구현

# 회원 관련 기능 구현
Django 기본 기능을 활용하여 구현

# 메모 및 키워드 관련 기능 구현
Django + Django Rest Framework 를 활용하여 구현

# 다양한 API 및 비동기 기능 구현
Django Ninja 를 활용하여 구현
```

## 3. 프로젝트 폴더 구조

```
StudyLab                         [ 프로젝트의 루트 폴더 ]
│
├── README.md                    [ Git Readme 파일 ]
│
├── .gitignore                   [ Git push 제한 설정 파일 ]
│
├── .env                         [ docker-compose 환경 변수 관리 파일 ]
│
├── docker-compose.yml           [ Docker 실행 옵션 작성 파일 ]
│
├── drf_api_server               [ DRF 관리 폴더 ]
│   │
│   ├── Dockerfile               [ 컨테이너 내부 환경 정의 파일 ]
│   │
│   ├── .env                     [ DRF 환경 변수 관리 파일 ]
│   │
│   ├── config                   [ 프로젝트를 구성하는 핵심 파일 관리 폴더 ]
│   │   │
│   │   ├── __init__.py          [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
│   │   │
│   │   ├── asgi.py              [ ASGI 서버 진입점 파일 ]
│   │   │
│   │   ├── settings.py          [ 설정 관리 파일 ]
│   │   │
│   │   ├── urls.py              [ 루트 url 설정 파일 ]
│   │   │
│   │   └── wsgi.py              [ WSGI 서버 진입점 파일 ]
│   │
│   ├── core                     [ Django APP 관리 폴더 ]
│   │   ├── __init__.py          [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
│   │   │
│   │   ├── admin.py             [ 관리자 관련 파일 ]
│   │   │
│   │   ├── apps.py              [ 앱을 등록하는 기능 파일 ]
│   │   │
│   │   ├── keyword              [ 키워드 관리 폴더 ]
│   │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
│   │   │   │
│   │   │   ├── apis.py          [ 키워드 관련 여러 가지 API의 기능을 통합해서 하나의 API Set으로 제공하는 파일 ]
│   │   │   │
│   │   │   └── serializers.py   [ 키워드 관련 장고 내부의 복잡한 데이터들을 json/xml 등의 형태로 데이터를 변환 파일 ]
│   │   │
│   │   ├── memo                 [ 메모 관리 폴더 ]
│   │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
│   │   │   │
│   │   │   ├── apis.py          [ 메모 관련 여러 가지 API의 기능을 통합해서 하나의 API Set으로 제공하는 파일 ]
│   │   │   │
│   │   │   └── serializers.py   [ 메모 관련 장고 내부의 복잡한 데이터들을 json/xml 등의 형태로 데이터를 변환 파일 ]
│   │   │
│   │   ├── migrations           [ 파이썬 모듈로 작동하는 폴더, 데이터 베이스 스키마 관련 역할 ]
│   │   │      ...
│   │   │
│   │   ├── models.py            [ DB 관련 설정 파일 ]
│   │   │
│   │   ├── test                 [ 테스트를 위한 파이썬 파일 관리 폴더 ]
│   │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
│   │   │   │
│   │   │   ├── test_keyword.py  [ 키워드 관련 Test 파일 ]
│   │   │   │
│   │   │   └── test_memo.py     [ 메모 관련 Test 파일 ]
│   │   │
│   │   └── views.py             [ 메인 화면 구성을 위한 파일 ]
│   │
│   ├── docker_settings          [ docker shell script 관리 폴더 ]
│   │   └── studylab.sh          [ docker shell script 파일 ]
│   │
│   ├── manage.py                [ 웹 서버를 실행하고 관리하는 파일 ]
│   │
│   └── requirements.txt         [ 파이썬 종속성 관리 txt 파일 ]
│
├── nginx_settings               [ Nginx 설정 관리 폴더 ]
│   └── default.conf             [ Nginx default 파일 ]
│
├── ninja_api_server             [ Django Ninja 관리 폴더 ]
│   │
│   ├── Dockerfile               [ 컨테이너 내부 환경 정의 파일 ]
│   │
│   ├── .env                     [ DRF 환경 변수 관리 파일 ]
│   │
│   ├── config                   [ 프로젝트를 구성하는 핵심 파일 관리 폴더 ]
│   │   ├── __init__.py          [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
│   │   │
│   │   ├── asgi.py              [ ASGI 서버 진입점 파일 ]
│   │   │ 
│   │   ├── settings.py          [ 설정 관리 파일 ]
│   │   │
│   │   ├── urls.py              [ 루트 url 설정 파일 ]
│   │   │
│   │   └── wsgi.py              [ WSGI 서버 진입점 파일 ]
│   │
│   ├── core                     [ Django APP 관리 폴더 ]
│   │   ├── __init__.py          [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
│   │   │
│   │   ├── admin.py             [ 관리자 관련 파일 ]
│   │   │
│   │   ├── search.              [ Ninja Search API 관리 폴더]
│   │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
│   │   │   │
│   │   │   ├── book_func.py     [ 책 검색 API 실행을 위한 함수 모음 ]
│   │   │   │
│   │   │   ├── schemas.py       [ search의 스키마 모음 파일 ]
│   │   │   │
│   │   │   └── apis.py          [ Ninja API 설정 파일 ]
│   │   │
│   │   ├── apps.py              [ 앱을 등록하는 기능 파일 ]
│   │   │
│   │   ├── migrations           [ 파이썬 모듈로 작동하는 폴더, 데이터 베이스 스키마 관련 역할 ]
│   │   │      ...
│   │   │
│   │   ├── models.py            [ DB 관련 설정 파일 ]
│   │   │
│   │   ├── producer.py          [ RabbitMQ 메세지 전달 파일 ]
│   │   │
│   │   ├── tests.py             [ Test 관리 파일 ]
│   │   │
│   │   └── views.py             [ 메인 화면 구성을 위한 파일 ]
│   │
│   ├── docker_settings          [ docker shell script 관리 폴더 ]
│   │   └── studylab.sh          [ docker shell script 파일 ]
│   │
│   ├── manage.py                [ 웹 서버를 실행하고 관리하는 파일 ]
│   │
│   └── requirements.txt         [ 파이썬 종속성 관리 txt 파일 ]
│
└── StudyLab                     [ StudyLab 메인 관리 폴더 ]
    │
    ├── Dockerfile               [ 컨테이너 내부 환경 정의 파일 ]
    │
    ├── .env                     [ DRF 환경 변수 관리 파일 ]
    │
    ├── config                   [ 프로젝트를 구성하는 핵심 파일 관리 폴더 ]
    │   ├── __init__.py          [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │
    │   ├── asgi.py              [ ASGI 서버 진입점 파일 ]
    │   │ 
    │   ├── settings.py          [ 설정 관리 파일 ]
    │   │
    │   ├── urls.py              [ 루트 url 설정 파일 ]
    │   │
    │   └── wsgi.py              [ WSGI 서버 진입점 파일 ]
    │
    ├── core                     [ Django APP 관리 폴더 ]
    │   ├── __init__.py          [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │
    │   ├── admin.py             [ 관리자 관련 파일 ]
    │   │
    │   ├── apps.py              [ 앱을 등록하는 기능 파일 ]
    │   │
    │   ├── keyword              [ 키워드 관리 폴더 ]
    │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │   │
    │   │   ├── forms.py         [ 키워드 관련 Django form 설정 파일 ]
    │   │   │
    │   │   ├── urls.py          [ 키워드 관련 루트 url 설정 파일 ]
    │   │   │
    │   │   └── views.py         [ 키워드 관련 화면 구성을 위한 파일 ]
    │   │
    │   ├── memo                 [ 메모 관리 폴더 ]
    │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │   │
    │   │   ├── forms.py         [ 메모 관련 Django form 설정 파일 ]
    │   │   │
    │   │   ├── urls.py          [ 메모 관련 루트 url 설정 파일 ]
    │   │   │
    │   │   └── views.py         [ 메모 관련 화면 구성을 위한 파일 ]
    │   │
    │   ├── migrations           [ 파이썬 모듈로 작동하는 폴더, 데이터 베이스 스키마 관련 역할 ]
    │   │      ...
    │   │
    │   ├── models.py            [ DB 관련 설정 파일 ]
    │   │
    │   ├── scheduler            [ 스케줄러 관리 폴더 ]
    │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │   │
    │   │   ├── cron.py          [ cron 설정 파일 ]
    │   │   │
    │   │   └── func.py          [ cron 설정에 필요한 함수 파일 ]
    │   │
    │   ├── static               [ static 파일 관리 폴더 ]
    │   │   ├── assets           [ 이미지 파일 관리 폴더 ]
    │   │   │      ...
    │   │   │
    │   │   ├── css              [ css 파일 관리 폴더 ]
    │   │   │      ...
    │   │   │
    │   │   └── js               [ Js 파일 관리 폴더 ]
    │   │          ...
    │   │
    │   ├── test                 [ 테스트를 위한 파이썬 파일 관리 폴더 ]
    │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │   │
    │   │   └── test_user.py     [ 사용자 관련 Test Code 파일 ]
    │   │
    │   ├── user                 [ 사용자 관리 폴더 ]
    │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │   │
    │   │   ├── forms.py         [ 사용자 관련 Django form 설정 파일 ]
    │   │   │
    │   │   ├── func.py          [ 사용자 관련 함수 설정 파일 ]
    │   │   │
    │   │   ├── urls.py          [ 사용자 관련 루트 url 설정 파일 ] 
    │   │   │
    │   │   └── views.py         [ 사용자 관련 화면 구성을 위한 파일 ]
    │   │
    │   ├── utils.py             [ 토큰 관리 파일 ]
    │   │ 
    │   └── views.py             [ 메인 화면 구성을 위한 파일 ]
    │
    ├── docker_settings          [ docker shell script 관리 폴더 ]
    │   └── studylab.sh          [ docker shell script 파일 ]
    │
    ├── manage.py                [ 웹 서버를 실행하고 관리하는 파일 ]
    │
    ├── broker.py                [ RabbitMQ 브로커 파일 ]
    │
    ├── requirements.txt         [ 파이썬 종속성 관리 txt 파일 ]
    │
    └── templates                [ Django Templates 관리 폴더 ]
           ...
```