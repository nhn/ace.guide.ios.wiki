에이스카운터 플러스 SDK 삭제 가이드

## 앱 프로젝트 파일
* SDK 설치시 드래그앤드랍 했던 파일을 삭제 합니다.

![README1](./assets/README1.png)

## Linked Frameworks and Libraries
* `Linked Frameworks and Libraries` 에 AceTM 이 포함된 framework 가 제거 됐는지 확인합니다.

![README3](./assets/README3.png)

## 코드 내부에 아래 예시 처럼 AceTM 이름이 포함된 SDK 코드를 모두 제거합니다.

```objectivec
// 예시
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    AceConfiguration *aceConfiguration = [[[[[[Builder alloc] init] setServiceIdWithServiceId:@"YOUR_ACECOUNTER_SID"]
                                            setDebugModeWithDebug:YES]
                                           setCordovaPluginModeWithCordovaPluginMode:NO] build];
    [AceTM appDidFinishLaunchingWithConfiguration:aceConfiguration];
    return YES;
}
```