## Architecture
![structure](https://user-images.githubusercontent.com/23092226/41218195-37959524-6d95-11e8-9b7b-5023b9c7b8ac.png)<br>

<br><br>
개인 장비의 비콘은 직접 블루투스 모듈을 하나하나 세팅하였습니다. 총 9개의 모듈로 테스트를 진행하였습니다.
서버는 웹서버 호스팅센터에서 개인적으로 구매를 하여 프로젝트를 진행하였습니다. 회원가입, 회원정보 변경, 장비착용여부 변경 이벤트가 개인의 스마트폰에서 발생하면 스마트폰은 웹서버에 URL 을 통해 message를 보내고 웹서버에서는 message가 도착하면 load된 PHP 파일을 통해 해당 작업을 수행합니다. 그 후 다시 message를 스마트폰에 전송합니다. 그럼 스마트폰에서 message에 따라 view를 변경합니다.