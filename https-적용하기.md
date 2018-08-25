# 우리팀은 왜 https를 적용했을까?

보안의 중요성은 아무리 강조해도 지나치지 않지만 아무래도 가장 먼저 떠오르는건 회원가입과 로그인 부분입니다.

그러나 실제 서비스가 아니라서, 혹은 시간이 없어서 등의 이유로 우선순위가 밀렸지만, 24일(금)에 2차 데모를 준비하면서 한 가지 문제점을 발견하게 됩니다.

<br>

## Chrome은 https가 아니면 위치정보를 반환하지 않는다

저희팀 언니쓰는 나눔찬이라는 **_위치기반 가정식 공유 서비스_** 를 개발하고 있는데요, 공유할 반찬을 업로드하는 과정에서 사용자의 위치 정보를 기반으로 나눔위치를 지정하는 기능이 있습니다.

그러나 실제 배포 환경에서 테스트 중 `navigator.geolocation.getCurrentPosition()`으로 위치정보를 가져올 수 없는 문제가 발생했습니다.

![warning http getPosition](https://user-images.githubusercontent.com/22931598/44593108-7cf81e00-a7fd-11e8-8f7e-5a693d206332.png)

_[관련 링크](https://medium.com/witinweb/http-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C-%EC%82%AC%EC%9A%A9%EC%8B%9C-html5-geolocation-api-%EB%93%B1-%EC%9C%84%EC%B9%98%EC%A0%95%EB%B3%B4-%EC%82%AC%EC%9A%A9%EC%A0%9C%ED%95%9C%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC-e024772cc280)_

물론 사용자가 직접 주소를 입력하거나 마커를 이동해서 위치를 지정할 수도 있는데요, 조금 더 편리한 UX를 제공하기 위해 넣은 기능이다보니 디테일(은 덤이고 사실은 보안이 생명이죠!!)을 살리고자 https를 적용하게 되었습니다.

<br>

## AWS - Elastic IPs & Route 53 & Certificate Manager & Elastic Load Balancer

https를 적용하기에 앞서 GoDaddy에서 서비스 이름을 딴 도메인을 구입해서 네임 서버를 아마존으로 변경해줬습니다.

그 이유는 한 곳에서 인프라 자원을 관리하기 위함인데요, 덕분에 인증서도 Certificate Manager에서 클릭 한 번으로 발급받을 수 있게 됩니다.

네임 서버를 변경하기 위해서는 도메인을 구입한 곳에서 변경할 수 있습니다.

<br>

#### 1. 먼저 Route 53에서 Hosted Zone을 등록합니다.

![Route 53 hosted zone](https://user-images.githubusercontent.com/22931598/44595914-7a012b80-a805-11e8-9289-7e4b720da9e7.png)

<br>

#### 2. 클릭 후 Type NS에 들어있는 네임 서버 주소들을 도메인을 구입한 곳에 복사합니다.

저 같은 경우는 GoDaddy에서 도메인 구입해서 아래와 같이 AWS의 네임 서버를 등록했습니다. 단, 변경이 끝난 후 적용되기까지 시간이 걸릴 수 있습니다.

![GoDaddy name server](https://user-images.githubusercontent.com/22931598/44595742-00693d80-a805-11e8-944d-b209e741c0f5.png)

<br>

#### 3. 다시 Route 53으로 돌아와서 A 레코드를 설정해줍니다.

![a record](https://user-images.githubusercontent.com/22931598/44596278-8fc32080-a806-11e8-8a75-4ecc504a2387.png)

Name의 빈 칸은 그대로 두시고, Value 부분에 서버의 IP주소를 입력해줍니다.

그 전에 EC2 인스턴스는 재부팅을 할 경우 IP주소가 변경된다는 것을 알고 계실텐데요, 이를 막기 위해 Elastic IPs에서 제공하는 고정 IP를 할당받습니다.

그리고 EIP 주소를 A 레코드의 Value로 넣어주면 도메인 등록이 완료됩니다.

<br>

#### 4. 등록 후 Certificate Manager 서비스로 이동합니다.

인증서 요청 -> 공인 인증서 요청(~응? 그게 아닙니다~)을 누르고 이동하면 도메인 이름 추가 폼이 나옵니다.

그리고 아래와 같이 도메인을 연결해주세요. 물론 목적에 따라 일부 이름만 등록할 수도 있습니다.

![domain name add](https://user-images.githubusercontent.com/22931598/44596584-ae75e700-a807-11e8-9afa-2006e48580f1.png)

다음 단계로 넘어가면 인증 방법을 선택할 수 있는데요, DNS 검증을 선택하시면 됩니다.

여기서 Route 53을 사용하는 장점이 나오는데..!! 

![domain check](https://user-images.githubusercontent.com/22931598/44596758-660af900-a808-11e8-8ac5-9456f49c7c7c.png)

이렇게 클릭 한 번으로 신청을 완료할 수 있습니다.

신청이 완료되면 다음과 같은 화면을 볼 수 있습니다. 이제 서버에 붙이기만 하면 돼요!

![certificate complete](https://user-images.githubusercontent.com/22931598/44596759-66a38f80-a808-11e8-84cf-ff8a5b2b4f54.png)

## Forward

## Security Group

## Arichitecture
