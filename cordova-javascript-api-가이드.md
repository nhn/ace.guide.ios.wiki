cordova ACE SDK plugin의 javascript API 목록을 제공합니다.
* 예제코드는 [Sample](./cordova-plugin-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sample) 참고

## AceSDK.init(serviceID, isDebugMode, successCallback, failureCallback);
* AceSDK 초기화
* Ace로부터 할당받은 ServiceID를 native SDK에 설정
### 매개변수
* serviceID: string, Ace로부터 할당받은 ServiceID
* isDebugMode: boolean, Ace log 출력 여부
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.getServiceId(successCallback, failureCallback);
* AceSDK 초기시 입력한 ServiceID를 가져오기
### 매개변수
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.getPVParameter(url, successCallback, failureCallback);
* native SDK로부터 pv 파라미터를 가져오기
### 매개변수
* url: string, url 로 전달해주는 문자열을 결과로 받을 parameter의 url 키값에 넣어줌
    * ex) url로 '/cordova-test' 를 보낼 경우
        * 첫번째 문자열 `/`들은 모두 제거 되며 번들ID/url 조합으로 돌려받음
        * `&url=com%2Eexample%2Ecom%2Fcordova%2Dtest`
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.getAceHybridApp(successCallback, failureCallback);
* native SDK로부터 aceHybridApp 플래그 값을 가져오기
* native SDK에 isCordovaPluginMode가 true or YES로 설정되이 있으면 `4`를 돌려받음
* 그렇지 않을 경우 `none`을 돌려받음
### 매개변수
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.getGsck(successCallback, failureCallback);
* native SDK로부터 Gsck 값을 가져오기
* native SDK에 설정된 Gsck를 문자열로 돌려받음
* 설정된 값이 없을 경우 failureCallback으로 `empty`를 받게됨
### 매개변수
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.setGsck(gsck, successCallback, failureCallback);
* native SDK에 Gsck 값 설정하기
### 매개변수
* gsck: string, 딥링크를 받아서 Ace 서버에 log를 보내려면 딥링크의 URL 파라미터로 전달 받은 gsck 값을 http 헤더에 추가 시켜 보내야함
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.pv(parameters, successCallback, failureCallback);
* native SDK를 이용해 log 전송하기
### 매개변수
* parameters: string, Ace 서버에 전송할 log 파라미터
    * native SDK가 valid 검사 후 전송
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.pvDummy(message, successCallback, failureCallback);
* 현재 native SDK의 값들로 dummy로 pv log를 전송하기
* 테스트 용도
### 매개변수
* message: string, echo로 돌려 받을 문자열
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.getBundleID(successCallback, failureCallback);
* native SDK로부터 현재 프로젝트의 Bundle ID 값을 가져오기
* 설정된 값이 없을 경우 failureCallback으로 `failed get bundleId`를 받게됨
### 매개변수
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져

## AceSDK.getBundlePath(successCallback, failureCallback);
* native SDK로부터 현재 프로젝트의 Bundle Path 값을 가져오기
* 설정된 값이 없을 경우 failureCallback으로 `failed get bundlePath`를 받게됨
### 매개변수
* successCallback: 성공시 호출될 callback 클로져
* failureCallback: 실패시 호출될 callback 클로져
