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
└── studylab                     [ StudyLab 관리 폴더 ]
    │
    ├── config                   [ 프로젝트를 구성하는 핵심 파일 관리 폴더 ]
    │   ├── __init__.py          [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │
    │   ├── asgi.py              [ ASGI 서버 진입점 파일 ]
    │   │ 
    │   ├── settings.py          [ 설정 관리 파일 ]
    │   │
    │   ├── urls.py              [ 루트 url 설정 파일 ]
    │   │
    │   └── wsgi.py              [ WSGI 서버 진입점 파일 ]
    │
    ├── core                     [ Django APP 관리 폴더 ]
    │   ├── __init__.py          [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │
    │   ├── admin.py             [ 관리자 관련 파일 ]
    │   │
    │   ├── apps.py              [ 앱을 등록하는 기능 파일 ]
    │   │
    │   ├── migrations           [ 파이썬 모듈로 작동하는 폴더, 데이터 베이스 스키마 관련 역할 ]
    │   │      ...
    │   │
    │   ├── models.py            [ DB 관련 설정 파일 ]
    │   │
    │   ├── static               [ static 파일 관리 폴더 ]
    │   │   ├── assets           [ 이미지 파일 관리 폴더 ]
    │   │   │      ...
    │   │   │
    │   │   ├── css              [ css 파일 관리 폴더 ]
    │   │   │      ...
    │   │   │
    │   │   └── js               [ Js 파일 관리 폴더 ]
    │   │          ...
    │   │
    │   ├── test                 [ 테스트를 위한 파이썬 파일 관리 폴더 ]
    │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │   │
    │   │   └── test_user.py     [ 사용자 관련 Test Code 파일 ]
    │   │
    │   ├── user                 [ 사용자 관리 폴더 ]
    │   │   ├── __init__.py      [ 해당 폴더가 파이썬 모듈로 작동이 가능하도록 하는 파일 ]
    │   │   │
    │   │   ├── forms.py         [ 사용자 관련 Django form 설정 파일 ]
    │   │   │
    │   │   ├── func.py          [ 사용자 관련 함수 설정 파일 ]
    │   │   │
    │   │   ├── urls.py          [ 사용자 관련 루트 url 설정 파일 ] 
    │   │   │
    │   │   └── views.py         [ 사용자 관련 화면 구성을 위한 파일 ]
    │   │ 
    │   └── views.py             [ 메인 화면 구성을 위한 파일 ]
    │
    ├── manage.py                [ 웹 서버를 실행하고 관리하는 파일 ]
    │
    ├── requirements.txt         [ 파이썬 종속성 관리 txt 파일 ]
    │
    ├── .env                     [ 환경 변수 관리 파일 ]
    │
    └── templates                [ Django Templates 관리 폴더 ]
           ...
```