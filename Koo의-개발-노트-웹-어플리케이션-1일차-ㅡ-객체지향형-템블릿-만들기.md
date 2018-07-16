## Koo의 개발 노트 웹 어플리케이션 - 1일차
* html, css 기초는 건너띄고 php로 구조작성을 진행한 날부터 작업 노트를 작성..
* html, css를 이용하여 기본 페이지 구조를 만들고, php -> include 파일 인 .inc 파일에 객체지향 방식의 TempleteMethod를 작성.

***

### Class 영역
* abstracr class 지정시 상속받는 자녀 class가 하나라도 존재해야지 include 한 페이지에서 동작함.
* 메인 페이지의 골격은 수정되면 안되기 때문에 final funtion 으로 지정함.
* php 내부에 return 지시어는 php 7버전 부터 동작.. return 대신 echo로 사용 가능함.
* MainPage class를 만들고, 자녀 class인 page class에서 페이지를 구성할 수 있도록 abstract function 을 생성.

***
### MainPage 영역
*.inc 파일을 include하고, MainPage 객체를 생성, 필요한 변수들의 값을 대입한 후 페이지 출력.

***
2일차에는 db 작업에 관련된 .php 를 작성 할 예정.