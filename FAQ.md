## Q : 데이터 수집이 정상적으로 이루어지는지 확인하고 싶습니다.
데이터 수집이 정상적으로 이루어지고 있는지 확인하는 가장 간단한 방법 입니다.

### Live 대시보드 확인하기
1. [AceCounter Plus 서비스 페이지](https://new.acecounter.com/common/front)에 접속합니다.
2. 사이트에 로그인 합니다.
3. `분석통계 바로가기`를 클릭합니다.
4. `통계보기 > Live대시보드`에 진입합니다.
5. SDK가 설치된 모바일 앱을 실행합니다.
6. 약 10~30초후 페이지뷰가 표시 되는지 확인합니다.  

> 참고  
> Debug 빌드로 최초 설치 실행 시 유입 정보 확인을 위하여 최대 1분 지연시간이 발생 할 수 있습니다.

<br>

## Q : 데이터 수집이 안되는 것 같습니다.
데이터 수집이 정상적으로 되고 있지 않다면 다음의 사항을 점검해보세요.

### 1단계 : 디버깅 로그 확인하기
Xcode의 Console 창에 오류 메세지가 없는지 확인합니다.
* 만약 `error`메시지가 있다면 해당 조치를 취해줍니다.

### 2단계 : 필수 정보 확인
필수 설정 정보가 올바르게 입력 되었는지 확인합니다.
1. [AceCounter Plus 서비스 페이지](https://new.acecounter.com/common/front)에 접속합니다.
2. 사이트에 로그인 후 `서비스 관리`로 이동합니다.
3. `분석스크립트 > 분석스크립트`에 이동합니다.
4. 리스트를 활성화 하여 `AceCounter SID`를 확인 한 후 SDK에 잘못 입력되지 않았나 확인합니다.
5. `서비스 정보 > 정보 수정`에 이동합니다.
6. `앱사용환경정보`에서 앱스토어로 등록된 패키지명이 SDK가 설치된 프로젝트의 Bundle identifier와 일치하는지 확인 합니다.

### 3단계 : 페이지뷰(PageView) 수집 코드 확인
기능이 정상적으로 동작하려면 페이지뷰가 수집이 되어야 합니다.  
[설치 가이드](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-%ED%8E%98%EC%9D%B4%EC%A7%80%EB%B7%B0pageview-%EC%88%98%EC%A7%91-%EB%B0%A9%EB%B2%95)를 참조하여 누락된 사항이 있는지 점검해봅니다.

<br>

## Q : SDK를 설치하고 앱 배포 또는 validate 검사시 x86_64, i386 오류가 납니다.
* ACE iOS SDK는 앱 배포 또는 아이폰에 빌드시 추가작업이 필요합니다.
  * [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#ace-ios-sdk%EB%8A%94-universal-build%EB%A1%9C-fat-file-%ED%98%95%ED%83%9C%EB%A1%9C-%EC%A0%9C%EA%B3%B5%EB%90%A9%EB%8B%88%EB%8B%A4) 참고바랍니다.
* `run script`를 앱 타겟에 추가하지 않고 앱을 배포하거나 validate 검사를 하면 아래와 같은 오류가 발생합니다.
* `run script`를 `Build Phases` 가장 하단에 있도록 합니다.
<p align="center">
<img src="./assets/x86_64_error.png"/>
</p>

<br>

## Q : 테스트시 테스트 폰 또는 특정 단말기의 수집 여부를 확인 하고 싶습니다.
* 몇가지 추가 정보와 함께 수집 확인 요청을 고객센터를 통해서 문의를 주시면 확인해드립니다.
    1. SDK 정상 설치 후 실행시 Xcode 콘솔창에 `AceSDK Info:cid: 1540533613943671925` 와 같이 출력 됩니다.
    2. 발급 받은 sid와 함께 1번의 cid 값 그리고 실행한 날짜와 시간을 알려주시기 바랍니다.

<br>

## Q : Apple Crash organizer에 보고된 AceTM 관련 오류 제보를 하고 싶습니다.
* AceTM 관련 모든 오류를 제보 받습니다.
* 제보된 오류는 빠른 시일 내에 수정하도록 노력 하겠습니다.
* 제보 방법은 다음과 같습니다.
1. Xcode 상단메뉴 > Window > Organizer 실행
2. AceTM 관련 Crash를 선택 후 마우스 오른쪽 클릭 `Show in Finder` 선택
    <p align="center">
    <img src="./assets/apple_crash_show_in_finder.png"/>
    </p>
3. `xccrashpoint`의 파일을 [고객센터](https://new.acecounter.com/common/front/svcCenter/inquiry)의 `1:1문의` 기능을 이용해 첨부파일로 첨부하고 내용 작성 후 제보
    <p align="center">
    <img src="./assets/apple_crash_select_crashpoint_file_in_finder.png"/>
    </p>
