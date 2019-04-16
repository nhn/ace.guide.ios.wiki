AceCounter Plus iOS SDK 릴리스 노트 입니다.

* 1.3.20
    * Xcode 10.2 이상에서 시뮬레이터 빌드시 `AceTM` 식별자를 찾을수 없다는 오류 수정
* 1.3.19
    * 안정성 강화
* 1.3.18
    * Xcode 10.2 이상에서 `binaries use incompatible of Swift` 수정
    * 버그 수정 및 안정성 강화
* 1.3.17
    * 버그 수정 및 안정성 강화
* 1.3.15
    * 안전성 강화
* 1.3.14
    * 안전성 강화
* 1.3.13
    * 안전성 강화
* 1.3.12
    * 안전성 강화
* 1.3.11
    * 로그 수집은 되면서 간헐적으로 "정책으로 인해 SDK 정지" 문구가 Xcode 콘솔에 표시되는 이슈 수정
* 1.3.10
    * 로그 수집은 되면서 간헐적으로 "정책으로 인해 SDK 정지" 문구가 Xcode 콘솔에 표시되는 이슈 수정
* 1.3.9
    * 안전성 강화
* 1.3.8
    * 안전성 강화
* 1.3.3
    * 안정성 강화
    * UIResponder 파라미터 받던 API 수정
    * 객체를 파라미터로 받던 것들을 optional/nullable로 수정
* 1.3.2
    * 안정성 강화
    * UIResponder 파라미터 받던 API 수정
    * 객체를 파라미터로 받던 것들을 optional/nullable로 수정
* 1.2.9
    * native 전송 log 포맷 json으로 변경
    * cid를 Xcode 로그 창에서 확인할수 있도록 추가
    * addCart API invalid URL 이슈 수정
* 1.2.8
    * native 전송 log 포맷 json으로 변경
    * cid를 Xcode 로그 창에서 확인할수 있도록 추가
    * addCart API invalid URL 이슈 수정
* 1.2.7
    * 웹앱 API 수정
        * 기존 웹뷰에따라 API 따로 제공하던 것을 webViewDidStartLoad, webViewDidFinishLoad로 통일
    * Cocoapods 지원
* 1.2.6
    * 웹앱 API 수정
        * 기존 웹뷰에따라 API 따로 제공하던 것을 webViewDidStartLoad, webViewDidFinishLoad로 통일
    * Cocoapods 지원
* 1.2.5
    * Xcode 10.x에서 사용을 위해 배포, swift 4.2 대응
* 1.2.4
    * Xcode 9.x에서 사용을 위해 배포, swift 4.1 대응
* 1.2.0
    * 기능추가
        * cordova plugin 추가
        * cordova plugin 가이드 추가
    * 기능수정
        * SDK 초기화 방식을 configuration class를 이용하도록 수정
* 1.1.0
    * 기능개선
        * 로그를 보다 알기 쉽게 수정
    * 기능수정
        * 하이브리드 연동시 페이지 이름이 너무 길게 표시되는것 수정
* 1.0.8
    * 기능개선
        * 하이브리드 연동 방법 변경
