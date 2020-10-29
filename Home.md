## 알림

- 일정
  - 2020년 10월 15일(목): 신규 가입 및 서비스 추가, 연장 요금 결제 제한
  - 2020년 12월 31일(목): 에이스카운터+ 서비스 종료
  - [상세 안내](https://new.acecounter.com/common/front/svcCenter/notice/detail?category=all&board_kind_cd=100&post_no=337)
- 에이스카운터로 [마이그레이션](https://github.com/nhn/acecounter.sdk.ios/wiki/%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B0%80%EC%9D%B4%EB%93%9C)을 권장합니다.

## SDK 가이드

- AceCounter Plus iOS SDK (ACE SDK, ACE iOS SDK)는 swift를 기반으로 작성된 Dynamic SDK 입니다.
- objective-c에서도 브릿지 헤더파일을 import 해서 사용이 가능합니다.
  - `#import <AceTM/AceTM-Swift.h>`
- SDK 배포시 당시 배포된 최상위 xcode, swift 버전에 한해 앱 리뷰 테스트 까지 통과한 뒤 배포 합니다.
- swift 하위 호환
  - 앱스토어 배포가 가능한 swift 버전만 대응합니다.
- SDK 설정
  - SDK 배포시 Deployment Target 8.0 으로 설정된채 빌드 됩니다.
  - SDK는 bitcode가 포함된채 배포됩니다.
    - bitcode 미포함 버전이 필요하신 고객사의 경우 고객문의를 통해 요청해주시면, 내부 검토 후 제공될 수 있습니다.
  - SDK는 universal 빌드로 fat file로 제공됩니다.
    - 앱 배포시 x86_64, i386 아키텍처를 제거하는 run script를 사용해야합니다.
    - [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#ace-ios-sdk%EB%8A%94-universal-build%EB%A1%9C-fat-file-%ED%98%95%ED%83%9C%EB%A1%9C-%EC%A0%9C%EA%B3%B5%EB%90%A9%EB%8B%88%EB%8B%A4)

## native iOS SDK 사용 가능 환경

- xcode 9.3 이상
- swift 4.1/swift 4.2/objective-c
- Internet 연결 가능한 iOS App Project
- Deployment Target 8.0 이상

## 추가 지원 환경

- CocoaPods 지원
  - [CocoaPods 설치 가이드](./cocoapods-설치-가이드) 참고하세요.

## SDK 사용을 위한 방화벽 설정

- 다음 도메인에 대해 양방향 통신이 가능해야 합니다.
  - https://policy.acecounter.com
  - https://mbr.acecounter.com:10001
  - https://dnt.acecounter.com
