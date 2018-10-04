항상 최신 버전에 연결하려면 SDK 자체를 다운로드하는 대신 CocoaPods를 사용하여 AceCounter Plus iOS SDK(AceAnalytics)에 연결하세요.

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
