# 우리팀은 왜 https를 적용했을까?

보안의 중요성은 아무리 강조해도 지나치지 않지만 아무래도 가장 먼저 떠오르는건 회원가입과 로그인 부분입니다.

그러나 실제 서비스가 아니라서, 혹은 시간이 없어서 등의 이유로 우선순위가 밀렸지만, 24일(금)에 2차 데모를 준비하면서 한 가지 문제점을 발견하게 됩니다.

<br>

## Chrome은 https가 아니면 위치정보를 반환하지 않는다

저희팀 언니쓰는 나눔찬이라는 **_위치기반 가정식 공유 서비스_** 를 개발하고 있는데요, 공유할 반찬을 업로드하는 과정에서 사용자의 위치 정보를 기반으로 나눔위치를 지정하는 기능이 있습니다.

그러나 실제 배포 환경에서 테스트 중 `navigator.geolocation.getCurrentPosition()`으로 위치정보를 가져올 수 없는 문제가 발생했습니다.

![warning_http_getPosition](https://user-images.githubusercontent.com/22931598/44593108-7cf81e00-a7fd-11e8-8f7e-5a693d206332.png)

_[관련 링크](https://medium.com/witinweb/http-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C-%EC%82%AC%EC%9A%A9%EC%8B%9C-html5-geolocation-api-%EB%93%B1-%EC%9C%84%EC%B9%98%EC%A0%95%EB%B3%B4-%EC%82%AC%EC%9A%A9%EC%A0%9C%ED%95%9C%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC-e024772cc280)_

물론 사용자가 직접 주소를 입력하거나 마커를 이동해서 위치를 지정할 수도 있는데요, 조금 더 편리한 UX를 제공하기 위해 넣은 기능이다보니 디테일(은 덤이고 사실은 보안이 생명이죠!!)을 살리고자 https를 적용하게 되었습니다.

## Domain 구입

## Route 53

## AWS Certificate Manager

## Elastic Load Balancer

## Forward

## Security Group

## Arichitecture
