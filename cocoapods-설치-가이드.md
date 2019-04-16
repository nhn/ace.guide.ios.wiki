항상 최신 버전에 연결하려면 SDK 자체를 다운로드하는 대신 CocoaPods를 사용하여 AceCounter Plus iOS SDK(AceAnalytics)에 연결하세요.

* `중요`
    * `1.3.20` Xcode 10.2 대응 framework 입니다.
        * Xcode 10.2 이상의 환경에서 사용합니다.
    * `1.3.19` Xcode 10.1 대응 framework 입니다.
        * Xcode 10.0 <= `1.3.19` <= Xcode 10.1 의 환경에서 사용합니다.
        * `pod 'AceAnalytics', '= 1.3.19'`
        * Xcode 10.2 미만 대응은 당분간 최신 버전에서 패치버전 1 낮은 버전으로 제공합니다.
    * Xcode 10.0 미만 버전은 대응하지 않습니다.

1. 터미널 창에서 프로젝트 폴더로 이동합니다.
2. [AceAnalytics](https://cocoapods.org/pods/AceAnalytics) Pod를 설치하기 전에 시스템에 [CocoaPods](https://cocoapods.org/) 젬을 설치해야 합니다.
* 다음과 같이 하면 프로젝트의 루트 디렉터리에 `Podfile` 파일이 생성됩니다.

```bash
$ sudo gem install cocoapods
$ pod init
```
3. 다음을 Podfile에 추가합니다.

```
pod 'AceAnalytics'
```
4. 터미널 창에서 프로젝트 루트 디렉터리의 다음 명령을 실행합니다.

```bash
$ pod install
```
* 이미 설치가 되어 있는 경우 터미널 창에서 프로젝트 루트 디렉터리의 다음 명령을 실행합니다.

```bash
$ pod update
```

## framework import 하기
* [framework import 하기](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#framework-import-%ED%95%98%EA%B8%B0) 와 동일

## objective-c 개발 환경의 경우
* [objective-c 개발 환경의 경우](./native-설치-가이드#objective-c-개발-환경의-경우) 와 동일

## SDK 초기화 하기
* [SDK 초기화 하기](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sdk-%EC%B4%88%EA%B8%B0%ED%99%94-%ED%95%98%EA%B8%B0) 와 동일
