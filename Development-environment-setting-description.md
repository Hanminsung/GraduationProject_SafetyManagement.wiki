### 1. 서버세팅
<br>
웹호스팅 맡기기. https://www.cafe24.com 접속합니다. 회원가입 후 용도에 맞는 호스팅 서버 구입합니다.
<br>
![server1](https://user-images.githubusercontent.com/23092226/41221642-ad1579a4-6d9f-11e8-9808-77205722de0d.PNG)
<br><br>
실제 모든 사용자가 같은 database를 이용 할 수 있도록 하기 위해서 구입하였습니다.<br>
서버php파일은 좌측 중단에 위치한 웹 ftp를 이용하여 서버에 업로드합니다. (php파일은 서버의 www폴더안에 넣어야 합니다)<br>
database는 MySQL 어드민을 이용하여 구조에 맞는 table 을 서버에 생성 할 수 있습니다.<br>
(공부하는 입장에서는 자신의 컴퓨터에 php를 설치 한 뒤에 localhost에 접속하는 방법으로 database를 이용할 수 있습니다)
### 2. 라이브러리 추가하기
<br>
![server2](https://user-images.githubusercontent.com/23092226/41221643-ad4b6622-6d9f-11e8-8fa2-ca65a3f8d2fd.png)
안드로이드 프로젝트를 생성 한 후 하나의 라이브러리를 추가해야 합니다. volley 라이브러리는 http 즉 네트워크통신과 관련된 라이브러리입니다. 서버 database와 연결할 때 필요하기 때문에 추가합니다. 추가 후 sync now 를 클락하여 sync를 맞춰줍니다.
### 3. 비콘모듈 세팅
![beacon1](https://user-images.githubusercontent.com/23092226/41221650-afd4887e-6d9f-11e8-80fd-c6f295a0cc6d.png)
![beacon2](https://user-images.githubusercontent.com/23092226/41221652-b00fd492-6d9f-11e8-902c-d358f8f77513.PNG)
hm-10 블루투스 칩을이용하여 간단한 비콘을 제작합니다. hm-10 모듈을 블루투스 통신이 되는 칩입니다. 칩을 주기적인 신호를 쏴주는 비콘으로 바꾸기 위해 몇가지 작업이 필요합니다. Aruduino를 이용하여 연결을 확인하고 시리얼 모니터를 이용하여 비콘으로 세팅합니다. 장비식별 ID는 비콘의 ID number 에서 특정부분을 사용합니다.