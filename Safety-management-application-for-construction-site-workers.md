# Safety management application for construction site workers
## Instruction

건설 현장에는 수많은 위험 요소가 있습니다. 안전 장비는 이런 수많은 위험 요인으로부터 근로자를 보호 합니다.
그러나 근로자들은 시공비용과 시공시간에 쫓기다 보니 때때로 안전 장비를 제대로 착용하지 않고 근무를 합니다.
그래서 어느정도 규모 이상의 건설현장에서는 근로자들의 근로 환경을 감시하는 안전 관리자를 두게 됩니다.
안전관리자는 모든 근로자의 안전을 확인해야합니다. 그래서 우리는 두 가지 목적으로 프로젝트를 시작했습니다. <br> <br> **1. 안전관리자의 작업량 감소 <br> 2. 위험으로부터 근로자 보호** <br> <br> 이를 위해 근로자의 안전 장비 착용 여부를 자동적으로 확인하려고 합니다. 

장비 착용여부는 비콘을 통해서 알 수 있습니다. (비콘이란, 저전력 블루투스 즉 BLE 기술을 이용한 봉화나 등대와 같이 위치 정보를 전달하기 위해 어떤 신호를 주기적으로 전송하는 기기를 말한다) 개인이 지급받은 안전모, 안전벨트, 안전화 각각의 ID를 회원가입 당시 입력합니다. (ID = 비콘 식별 ID) <br><br>장비가 해제되어 비콘의 전원이 off 되는 이벤트가 발생하면, 비콘은 더이상 신호를 보내지 못합니다. <br>그렇게 되면 서버의 Database 에 변동이 생기고 작업자와 관리자는 알람을 통해 변동 사항을 알 수 있게됩니다. <br>마찬가지로 작업자가 다시 장비를 착용하여 비콘이 신호를 보내게 된다면 변동 사항을 알 수 있습니다. <br><br>비콘과 작업자의 스마트폰의 베터리 사용량과 작업자가 작비착용여부를 빠르게 알아야하는 것 사이의 trade off를 고려하여 장비가 10~15초동안 해제된 상태가 유지되면 Database 에 변동이 일어나게 설정되어있습니다. (단 네트워크 상황에 따라서 달라질 수 있습니다)
<br><br>다음은 관리자 계정과 근로자 계정의 메인뷰입니다. 근로자는 개인장비의 착용여부만을 확인 할 수 있고, 관리자는 그룹별로 전체인원에 대한 장비 착용여부를 확인 할 수 있습니다.
<br>![keyfeature](https://user-images.githubusercontent.com/23092226/41218201-3a497f74-6d95-11e8-8c00-505f4229bc40.png)

## Architecture
![structure](https://user-images.githubusercontent.com/23092226/41218195-37959524-6d95-11e8-9b7b-5023b9c7b8ac.png)<br>
개인 장비의 비콘은 직접 블루투스 모듈을 하나하나 세팅하였습니다. 총 9개의 모듈로 테스트를 진행하였습니다.
서버는 웹서버 호스팅센터에서 개인적으로 구매를 하여 프로젝트를 진행하였습니다. 회원가입, 회원정보 변경, 장비착용여부 변경 이벤트가 개인의 스마트폰에서 발생하면 스마트폰은 웹서버에 URL 을 통해 message를 보내고 웹서버에서는 message가 도착하면 load된 PHP 파일을 통해 해당 작업을 수행합니다. 그 후 다시 message를 스마트폰에 전송합니다. 그럼 스마트폰에서 message에 따라 view를 변경합니다.

## Database
![dbst](https://user-images.githubusercontent.com/23092226/41218170-22770cae-6d95-11e8-8e26-eb45362ca939.png)<br>

## Demo
<embed src="http://www.youtube.com/v/bxC-WeiHo0E?version=3&hl=ko_KR" type="application/x-shockwave-flash" width="640" height="360" x-allowscriptaccess="always" allowfullscreen="true">
[![Video Label](https://www.youtube.com/watch?v=bxC-WeiHo0E&feature=youtu.be/0.jpg)](https://youtu.be/bxC-WeiHo0E?t=0s)