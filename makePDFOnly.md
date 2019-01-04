# AceCounter Plus iOS SDK 가이드
## SDK 가이드
* AceCounter Plus iOS SDK (ACE SDK, ACE iOS SDK)는 swift를 기반으로 작성된 Dynamic SDK 입니다.
* objective-c에서도 브릿지 헤더파일을 import 해서 사용이 가능합니다.
  * `#import <AceTM/AceTM-Swift.h>`
* SDK 배포시 당시 배포된 최상위 xcode, swift 버전에 한해 앱 리뷰 테스트 까지 통과한 뒤 배포 합니다.
* swift 하위 호환
  * 앱스토어 배포가 가능한 swift 버전만 대응합니다.
* SDK 설정
  * SDK 배포시 Deployment Target 8.0 으로 설정된채 빌드 됩니다.
  * SDK는 bitcode가 포함된채 배포됩니다.
    * bitcode 미포함 버전이 필요하신 고객사의 경우 고객문의를 통해 요청해주시면, 내부 검토 후 제공될 수 있습니다.
  * SDK는 universal 빌드로 fat file로 제공됩니다.
    * 앱 배포시 x86_64, i386 아키텍처를 제거하는 run script를 사용해야합니다.
    * [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.]()

## native iOS SDK 사용 가능 환경
* xcode 9.3 이상
* swift 4.1/swift 4.2/objective-c
* Internet 연결 가능한 iOS App Project
* Deployment Target 8.0 이상

## 추가 지원 환경
* CocoaPods 지원
    * [CocoaPods 설치 가이드](./cocoapods-설치-가이드) 참고하세요.

## SDK 사용을 위한 방화벽 설정
* 다음 도메인에 대해 양방향 통신이 가능해야 합니다.
    * https://policy.acecounter.com
    * https://mbr.acecounter.com:10001
    * https://dnt.acecounter.com

# 소개
AceCounter Plus iOS SDK는 모바일 앱(App) 이용자들의 행동 패턴과 환경에 대해 실시간으로 분석하고
빠르게 변화하는 모바일 비즈니스와 마케팅 전략 수립을 위한 다양한 데이터를 제공합니다.

## 서비스 구조  
AceCounter Plus의 서비스 구조입니다. 웹브라우저 환경을 넘어서 모바일 앱 환경의 데이터 수집/분석을 제공합니다.

![introduce_struct](./assets/introduce_struct.png)

## 모바일 앱 분석이란?
모바일 앱이란 모바일 단말기 (스마트폰, 모바일기기)를 통해 이용할 수 있는 각각의 프로그램 혹은 콘텐츠를 말합니다.
모바일 앱 환경과 이용자 활동에 대한 데이터를 수집 및 분석하여 의미있는 데이터로 가공 후 상세리포트로 보여드리기 때문에
모바일 앱에 대한 브랜드 가치 향상 및 다양한 마케팅 방안으로 활용하실 수 있습니다.

![introduce_what_analytics](./assets/introduce_what_analytics.gif)

* 접속수 분석 : 모바일앱 사용자 활동에 대한 행동 이력을 분석합니다.
* 검색광고 효과 분석 : 모바일앱에서 사용자가 어떤 경로를 통해 이용하는지를 파악할 수 있습니다.
* 회원/방문자 분석 : 일반 웹과 모바일앱의 사용자의 특성을 비교하여 마케팅에 활용할 수 있습니다.
* 구매/제품 분석 : 모바일 시장과 환경에 맞는 콘텐츠 제공을 위한 자료로 활용이 가능합니다.

## 서비스 신청
지금 바로 AceCounter Plus iOS SDK를 사용해보세요.
* [서비스 신청 바로가기](https://new-admin.acecounter.com/common/front/signUp)

## 분석에 대한 기초 지식
AceCounter Plus 기초 지식부터 데이터 활용사례까지 다양한 교육 콘텐츠를 단계별로 만나보세요.
* [AceCounter+ 온라인 교육 센터](https://new-admin.acecounter.com/common/front/learningCenter/online)

# Native iOS SDK 설치 가이드

AceCounter Plus native iOS SDK 설치 가이드 입니다.

## SDK 다운로드
ACECounter Plus 관리자 페이지에서 서비스 관리 > 분석 스크립트 선택 > 다운로드

![download_sdk](./assets/download_sdk.png)

## Project에 SDK 추가하는 방법

1. Framework 추가하기 (Xcode>프로젝트파일> AceTM-x.y.z.framework Drag&Drop)

![README1](./assets/README1.png)

2. Framwoke 설정하기 (프로젝트>Embedded Binaries> AceTM-x.y.z.framework 추가)

<p>
<img src="./assets/README2.png" with="40%" height="40%">
</p>

3. 중복 확인
  * Framwork 링크 제거(경우에 따라 Linked Frameworks and Libraries가 두개 추가 될 수 있음)
  * 프로젝트>프로젝트>Embedded Binaries>AceTM-x.y.z.framework 추가>AceTM-x.y.z.framework 가 1개만 있을 수 있도록 다른 하나 삭제

  ![README3](./assets/README3.png)

## Info.plist 설정
* 인터넷 퍼미션 추가

![README5](./assets/README5.png)

## AceCounter Plus SID 설정
* AppDelegate에서 초기화시 ACECOUNTER_SID 주입
  * [SDK 초기화 하기](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sdk-%EC%B4%88%EA%B8%B0%ED%99%94-%ED%95%98%EA%B8%B0)를 참고하세요.

## objective-c 개발 환경의 경우
* Build Settings > Always Embed Swift Standard Libraries 를 YES로 변경
![always_embed_swift_standard_lib](./assets/always_embed_swift_standard_lib.png)

* 브릿지 헤더파일을 import 해서 사용이 가능합니다.
  * `#import <AceTM/AceTM-Swift.h>`

## ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.
* Universal Build로 아래와 같이 모든 아키텍쳐가 포함된 파일이므로 앱 스트어 배포시에는 x86_64, i386 아키텍처를 제거해서 배포해야합니다.

![architectures](./assets/architectures.png)

* Build Phases > + 버튼 눌러서 run script 추가

![add_run_script](./assets/add_run_script.png)

* 아래 코드를 복사해서 script에 붙여넣기

```
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

# This script loops through the frameworks embedded in the application and
# removes unused architectures.
find "$APP_PATH" -name '*.framework' -type d | while read -r FRAMEWORK
do
FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

EXTRACTED_ARCHS=()

for ARCH in $ARCHS
do
echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
done

echo "Merging extracted architectures: ${ARCHS}"
lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
rm "${EXTRACTED_ARCHS[@]}"

echo "Replacing original executable with thinned version"
rm "$FRAMEWORK_EXECUTABLE_PATH"
mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```
* `중요`
  * 위 `run script`는 Embed frameworks가 선행된 뒤에 실행되야하기 때문에 아래 그림과 같이 순서를 지켜주시기 바랍니다.
  * 만약, 다른 `run script`가 있을 경우 가장 하단에 추가해주시기 바랍니다.

  ![embed_frameworks_first](./assets/embed_frameworks_first.png)

## framework import 하기
```swift
// in swift
import AceTM
```

```objectivec
// in objc
#import <AceTM/AceTM-Swift.h>
```

## SDK 초기화 하기
AceCounter Plus iOS SDK를 실행하기 위해서는 아래와 같은 초기화가 필요합니다.  

1. AppDelegate (반드시 didFinishLaunching 함수에 삽입)

```swift
// in swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    let aceConfiguration: AceConfiguration = AceConfiguration.Builder()
            .setServiceId(serviceId: "YOUR_ACECOUNTER_SID")
            .setDebugMode(debug: true)
            .setCordovaPluginMode(cordovaPluginMode: false)
            .build()
    AceTM.appDidFinishLaunching(configuration: aceConfiguration)
    return true
}
```

```objectivec
// in objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    AceConfiguration *aceConfiguration = [[[[[[Builder alloc] init] setServiceIdWithServiceId:@"YOUR_ACECOUNTER_SID"]
                                            setDebugModeWithDebug:YES]
                                           setCordovaPluginModeWithCordovaPluginMode:NO] build];
    [AceTM appDidFinishLaunchingWithConfiguration:aceConfiguration];
    return YES;
}
```

## 기본적인 페이지뷰(PageView) 수집 방법
* didFinishLaunching에서 SDK 초기화가 꼭 선행되어야 합니다.
> 페이지뷰 란?  
> 방문자가 페이지를 열어본 횟수를 말합니다. 네이티브 앱의 경우 각 UIViewController의 viewDidLoad가 호출된 횟수 입니다.  

각 UIViewController의 viewDidLoad() 함수에 아래 코드 삽입

```swift
// in swift
override func viewDidLoad() {
    super.viewDidLoad()
    AceTM.viewDidLoad()
}
```

```objectivec
// in objc
- (void)viewDidLoad {
    [super viewDidLoad];
    [AceTM viewDidLoadWithAutoPv:YES];
}
```

## Hybrid/Web App에 ACE SDK 적용 하기
* [UIWebView](https://developer.apple.com/documentation/uikit/uiwebview)는 iOS 12에서 deprecated 됐습니다.
* [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview)를 권장합니다.
#### UIWebView

```swift
// in swift
class HybridViewController: UIViewController, UIWebViewDelegate {
    @IBOutlet weak var mWebView: UIWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        AceTM.viewDidLoad(autoPv: false)
        let request = URLRequest(url: URL(string: "YOUR_DOMAIN_ADDRESS")!)
        mWebView.loadRequest(request)
        mWebView.delegate = self
    }

    func webViewDidFinishLoad(_ webView: UIWebView) {
        AceTM.webViewDidFinishLoad(webView: webView)
    }

    func webViewDidStartLoad(_ webView: UIWebView) {
        AceTM.webViewDidStartLoad(webView: webView)
    }

    public func webView(_ webView: UIWebView, shouldStartLoadWith request: URLRequest, navigationType: UIWebViewNavigationType) -> Bool {
        AceTM.uiWebView(webView: webView, shouldStartLoadWith: request, navigationType: navigationType)
        return true
    }
}
```

```objectivec
// in objc
@interface HybridViewController : UIViewController <UIWebViewDelegate>

@property (nonatomic, retain) IBOutlet UIWebView *mWebView;

@end

@implementation HybridViewController
@synthesize mWebView;

- (void)viewDidLoad {
    [super viewDidLoad];
    [AceTM viewDidLoadWithAutoPv:NO];
    NSURLRequest *request = [NSURLRequest requestWithURL:[NSURL URLWithString:@"YOUR_DOMAIN_ADDRESS"]];
    [mWebView loadRequest:request];
    [mWebView setDelegate:self];
}

- (BOOL)webView:(UIWebView *)webView shouldStartLoadWithRequest:(NSURLRequest *)request navigationType:(UIWebViewNavigationType)navigationType {
    [AceTM uiWebViewWithWebView:webView shouldStartLoadWith:request navigationType:navigationType];
    return true;
}

- (void)webViewDidStartLoad:(UIWebView *)webView {
    [AceTM webViewDidStartLoadWithWebView:webView];
}

- (void)webViewDidFinishLoad:(UIWebView *)webView {
    [AceTM webViewDidFinishLoadWithWebView:webView];
}
@end
```

#### WKWebView

```swift
// in swift
import WebKit

class HybridWKWebViewViewController: UIViewController, WKNavigationDelegate, WKUIDelegate, WKScriptMessageHandler {
    @IBOutlet var wkwebView: WKWebView!

    var config: WKWebViewConfiguration = WKWebViewConfiguration()
    var jsctrl: WKUserContentController = WKUserContentController()

    override func loadView() {
        super.loadView()

        config.userContentController = jsctrl

        wkwebView = WKWebView(frame:CGRect(...), configuration:config)
        wkwebView.navigationDelegate = self
        wkwebView.uiDelegate = self
        AceTM.loadView(self, wkUserContentController:jsctrl)
        self.view.addSubview(wkwebView)
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        AceTM.viewDidLoad(autoPv: false)

        classNameLabel.text = String(describing: HybridWKWebViewViewController.self)
        guard let myURL = URL(string: "YOUR_DOMAIN_ADDRESS") else { return }
        let myRequest = URLRequest(url: myURL)
        wkwebView.load(myRequest)
    }

    func webView(_ webView: WKWebView, didFinish navigation: WKNavigation!) {
        AceTM.webViewDidFinishLoad(webView: webView)
    }

    func webView(_ webView: WKWebView, didStartProvisionalNavigation navigation: WKNavigation!) {
        AceTM.webViewDidStartLoad(webView: webView)
    }

    func userContentController(_ userContentController: WKUserContentController, didReceive message: WKScriptMessage) {
        AceTM.userContentController(userContentController, didReceive: message)
    }
}
```

```objectivec
// in objc
#import <WebKit/WebKit.h>
#import <AceTM/AceTM-Swift.h>

@interface HybridWKWebviewViewController () <WKUIDelegate, WKNavigationDelegate, WKScriptMessageHandler>

@end

@implementation HybridWKWebviewViewController
@synthesize wkWebView;

- (void)viewDidLoad {
    [super viewDidLoad];
    [AceTM viewDidLoadWithAutoPv:NO];

    WKWebViewConfiguration *config = [[WKWebViewConfiguration alloc] init];
    WKUserContentController *jsctrl = [[WKUserContentController alloc] init];

    [config setUserContentController:jsctrl];

    CGRect webViewFrame = CGRectMake(...);
    NSURL *url = [NSURL URLWithString:@"YOUR_DOMAIN_ADDRESS"];
    NSURLRequest *request = [NSURLRequest requestWithURL:url];
    wkWebView = [[WKWebView alloc] initWithFrame:webViewFrame configuration:config];
    [wkWebView setUIDelegate:self];
    [wkWebView setNavigationDelegate:self];
    [wkWebView loadRequest:request];
    [self.view addSubview:wkWebView];
}

- (void)webView:(WKWebView *)webView didStartProvisionalNavigation:(null_unspecified WKNavigation *)navigation {
    [AceTM webViewDidStartLoadWithWebView:webView];
}

- (void)webView:(WKWebView *)webView didFinishNavigation:(null_unspecified WKNavigation *)navigation {
    [AceTM webViewDidFinishLoadWithWebView:webView];
}

- (void)userContentController:(WKUserContentController *)userContentController
      didReceiveScriptMessage:(WKScriptMessage *)message {
    [AceTM userContentController:userContentController didReceive:message];
}
@end
```

## 기타
* js에서 출력되는 모든 console.log를 xcode 콘솔에서 확인하기
    * native iOS Ace SDK가 정상적으로 설치된 경우, 다음 코드를 삽입하면 Xcode 콘솔창에 javascript console.log가 표시 됩니다.

#### swift

```swift
// AceScriptMessageHandler 파일 생성
import Foundation
import WebKit

class AceScriptMessageHandler: NSObject, WKScriptMessageHandler {
    func userContentController(_ userContentController: WKUserContentController, didReceive message: WKScriptMessage) {
        print(">> JS Console log: \(message.body)")
    }
}
```
```swift
@IBOutlet var wkwebView: WKWebView!

var config: WKWebViewConfiguration = WKWebViewConfiguration()
var jsctrl: WKUserContentController = WKUserContentController()

override func viewDidLoad() {
    super.viewDidLoad()
    AceTM.viewDidLoad(autoPv: false)

    classNameLabel.text = String(describing: HybridWKWebViewViewController.self)
    guard let myURL = URL(string: "YOUR_DOMAIN_ADDRESS") else { return }
    let myRequest = URLRequest(url: myURL)
    let aceScriptMessageHandler: AceScriptMessageHandler = AceScriptMessageHandler()
    AceTM.showJSLog(webView: wkwebView, scriptMessageHandler: aceScriptMessageHandler, wkUserContentController: jsctrl)
    wkwebView.load(myRequest)
}
```

#### objective-c

```objectivec
#import <WebKit/WebKit.h>
#import <AceTM/AceTM-Swift.h>

@interface AceScriptMessageHandler : NSObject <WKScriptMessageHandler>

@end

@implementation AceScriptMessageHandler

- (void)userContentController:(WKUserContentController *)userContentController didReceiveScriptMessage:(WKScriptMessage *)message {
    NSLog(@">> JS Console log: %@<<", message.body);
}

@end

@interface HybridWKWebviewViewController () <WKUIDelegate, WKNavigationDelegate, WKScriptMessageHandler>

@end
@synthesize wkWebView;

- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view from its nib.
    [AceTM viewDidLoadWithAutoPv:NO];

    WKWebViewConfiguration *config = [[WKWebViewConfiguration alloc] init];
    WKUserContentController *jsctrl = [[WKUserContentController alloc] init];

    [config setUserContentController:jsctrl];

    CGRect mainFrame = [[UIScreen mainScreen] bounds];
    CGRect webViewFrame = CGRectMake(mainFrame.origin.x,
                                     mainFrame.origin.y,
                                     mainFrame.size.width, mainFrame.size.height);
    NSURL *url = [NSURL URLWithString:@"http://m.acecounter.com/"];
    NSURLRequest *request = [NSURLRequest requestWithURL:url];
    wkWebView = [[WKWebView alloc] initWithFrame:webViewFrame configuration:config];
    [wkWebView setUIDelegate:self];
    [wkWebView setNavigationDelegate:self];
    [wkWebView loadRequest:request];
    [AceTM loadView:self wkUserContentController:jsctrl];
    WKUserContentController *userContentController = wkWebView.configuration.userContentController;
    AceScriptMessageHandler *scriptHandler = [[AceScriptMessageHandler alloc] init];
    [AceTM showJSLogWithWebView:wkWebView scriptMessageHandler:scriptHandler wkUserContentController:userContentController];
}

- (void)webView:(WKWebView *)webView didStartProvisionalNavigation:(null_unspecified WKNavigation *)navigation {
    NSLog(@"%s called", __FUNCTION__);
    [AceTM webViewDidStartLoadWithWebView:webView];
}

- (void)webView:(WKWebView *)webView didFinishNavigation:(null_unspecified WKNavigation *)navigation {
    NSLog(@"%s called", __FUNCTION__);
    [AceTM webViewDidFinishLoadWithWebView:webView];
}

- (void)webView:(WKWebView *)webView didFailNavigation:(null_unspecified WKNavigation *)navigation withError:(NSError *)error {
    NSLog(@"%s called", __FUNCTION__);
}

- (void)userContentController:(WKUserContentController *)userContentController didReceiveScriptMessage:(WKScriptMessage *)message {
    NSLog(@"%s called", __FUNCTION__);
    [AceTM userContentController:userContentController didReceive:message];
}
```

#### swift, objective-c 공통 적용
* 수집할 웹 페이지

```html
<script type="text/javascript">
    window.onerror = function(message, source, lineno, colno, error) {
        var errorMessage = message + "\t(" + source + ":" + lineno + ")";
        console.error(errorMessage);
    };
</script>
```

## DeepLink

#### CPA 측정용 Deep-link 설정
* 프로젝트 > Info 선택합니다.
* URL Schemes는 “ACE” + SID 구성으로 입력합니다. (중요: 반드시 대문자로 입력할것)
* identifier는 앱 프로젝트의 번들 id 입력합니다.

![deep_link](./assets/deep_link.png)

AppDelegate 에 deeplink 수신시 호출되는 delegate 메서드에 코드 추가

```swift
// in swift
func application(_ app: UIApplication, open url: URL, options: [UIApplicationOpenURLOptionsKey : Any] = [:]) -> Bool {
    AceTM.appOpenUrl(responder: self, url: url)
    return true
}

func application(_ application: UIApplication, handleOpen url: URL) -> Bool {
    AceTM.appOpenUrl(responder: self, url: url)
    return true
}
```

```objectivec
// in objc
-(BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation{
    [AceTM appOpenUrlWithResponder:self url:url];
    return YES;
}
```

### Push 서비스
#### APNS
1. APNS 적용법
    * [공식 문서](https://developer.apple.com/documentation/usernotifications/registering_your_app_with_apns)
2. AppDelegate 에 APNS 수신시 호출되는 delegate 메서드에 코드 추가

```swift
// in swift
import UserNotifications

func userNotificationCenter(_ center: UNUserNotificationCenter,
    didReceive response: UNNotificationResponse,
    withCompletionHandler completionHandler: @escaping () -> Void) {
    AceTM.push(data: response.notification.request.content.userInfo)

    completionHandler()
}
```

```objectivec
// in objc
#import <UserNotifications/UserNotifications.h>

- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
    [AceTM pushWithData:userInfo];
}
```

AceCounter Plus 분석 서비스를 사용하기 위한 API 목록을 제공합니다.

## AceTM.appDidFinishLaunching(responder:) (deprecated 1.3.0)
* 앱 실행시 SDK를 초기화 합니다.
* AppDelegate의 didFinishLaunchingWithOptions delegate에서만 1회 호출합니다.
### overloading
* AceTM.appDidFinishLaunching(configuration:)
### 매개변수
* responder: UIResponder?
### 예제코드

```swift
// in swift
AceTM.appDidFinishLaunching(responder: self)
```

```objectivec
// in objc
[AceTM appDidFinishLaunchingWithResponder:self];
```

## AceTM.appDidFinishLaunching(configuration:)
* 앱 실행시 SDK를 초기화 합니다.
* AppDelegate의 didFinishLaunchingWithOptions delegate에서만 1회 호출합니다.
### overloading
* AceTM.appDidFinishLaunching(responder:)
### 매개변수
* configuration: AceTM.AceConfiguration?
### 예제코드

```swift
// in swift
let aceConfiguration: AceConfiguration = AceConfiguration.Builder()
    .setServiceId(serviceId: "YOUR_ACECOUNTER_SID")
    // Xcode 콘솔로그에 AceTM 로그 표시 여부
    .setDebugMode(debug: true)
    // Cordova 개발 환경 여부
    .setCordovaPluginMode(cordovaPluginMode: false)
    .build()
AceTM.appDidFinishLaunching(configuration: aceConfiguration)
```

```objectivec
// in objc
AceConfiguration *aceConfiguration = [[[[[[Builder alloc] init] setServiceIdWithServiceId:@"YOUR_ACECOUNTER_SID"]
    // Xcode 콘솔로그에 AceTM 로그 표시 여부
    setDebugModeWithDebug:YES]
    // Cordova 개발 환경 여부
    setCordovaPluginModeWithCordovaPluginMode:NO]
    build];
[AceTM appDidFinishLaunchingWithConfiguration:aceConfiguration];
```

## AceTM.viewDidLoad(autoPv:)
* 각 UIViewController의 viewDidLoad 에서 호출
### 매개변수
* autoPv: Bool, default(YES, true) viewDidLoad하면서 page view도 전송하도록 설정
  * YES, true: page view도 전송 함
  * NO, false: page view도 전송 안함
  * 특이사항: 웹뷰가 포함된 viewController에서는 false로 지정해야함
### 예제코드

```swift
// in swift
AceTM.viewDidLoad()
// or
AceTM.viewDidLoad(autoPv: true)
```

```objectivec
// in objc
[AceTM viewDidLoadWithAutoPv:YES];
```

# 1.1 lifecycle 관련

AceCounter Plus 분석 서비스를 사용하기 위한 API 목록을 제공합니다.

## AceTM.appDidFinishLaunching(responder:) (deprecated 1.3.0)
* 앱 실행시 SDK를 초기화 합니다.
* AppDelegate의 didFinishLaunchingWithOptions delegate에서만 1회 호출합니다.
### overloading
* AceTM.appDidFinishLaunching(configuration:)
### 매개변수
* responder: UIResponder?
### 예제코드

```swift
// in swift
AceTM.appDidFinishLaunching(responder: self)
```

```objectivec
// in objc
[AceTM appDidFinishLaunchingWithResponder:self];
```

## AceTM.appDidFinishLaunching(configuration:)
* 앱 실행시 SDK를 초기화 합니다.
* AppDelegate의 didFinishLaunchingWithOptions delegate에서만 1회 호출합니다.
### overloading
* AceTM.appDidFinishLaunching(responder:)
### 매개변수
* configuration: AceTM.AceConfiguration?
### 예제코드

```swift
// in swift
let aceConfiguration: AceConfiguration = AceConfiguration.Builder()
    .setServiceId(serviceId: "YOUR_ACECOUNTER_SID")
    // Xcode 콘솔로그에 AceTM 로그 표시 여부
    .setDebugMode(debug: true)
    // Cordova 개발 환경 여부
    .setCordovaPluginMode(cordovaPluginMode: false)
    .build()
AceTM.appDidFinishLaunching(configuration: aceConfiguration)
```

```objectivec
// in objc
AceConfiguration *aceConfiguration = [[[[[[Builder alloc] init] setServiceIdWithServiceId:@"YOUR_ACECOUNTER_SID"]
    // Xcode 콘솔로그에 AceTM 로그 표시 여부
    setDebugModeWithDebug:YES]
    // Cordova 개발 환경 여부
    setCordovaPluginModeWithCordovaPluginMode:NO]
    build];
[AceTM appDidFinishLaunchingWithConfiguration:aceConfiguration];
```

## AceTM.viewDidLoad(autoPv:)
* 각 UIViewController의 viewDidLoad 에서 호출
### 매개변수
* autoPv: Bool, default(YES, true) viewDidLoad하면서 page view도 전송하도록 설정
  * YES, true: page view도 전송 함
  * NO, false: page view도 전송 안함
  * 특이사항: 웹뷰가 포함된 viewController에서는 false로 지정해야함
### 예제코드

```swift
// in swift
AceTM.viewDidLoad()
// or
AceTM.viewDidLoad(autoPv: true)
```

```objectivec
// in objc
[AceTM viewDidLoadWithAutoPv:YES];
```

# 1.2 페이지 뷰 관련

## AceTM.pv(responder:) (deprecated 1.3.0)
* 페이지 뷰(PageView)를 개발자가 메서드 호출로 전송합니다.
### overloading
* AceTM.pv(page:)
### 매개변수
* responder: UIResponder?
* page: 직접 페이지명 입력
### 예제코드

```swift
// in swift
AceTM.pv(responder: self)
// or
AceTM.pv(page: "직접 입력")
```

```objectivec
// in objc
[AceTM pvWithResponder:self];
// or
[AceTM pvWithPage:"직접 입력"];
```

## AceTM.pv()
* 페이지 뷰(PageView)를 개발자가 메서드 호출로 전송합니다.
* 중요 참고사항!!
```diff
- 페이지 명이 UIApplication의 rootViewController 이름으로 할당됩니다.
- container view 사용시 container view에 embedded된 ViewController에서 AceTM.pv() 사용하면 container view가 포함된 ViewController 의 이름이 페이지 명이 됩니다.
- 특정 페이지 명으로 수집 되기를 원할 경우 AceTM.pv(page: "직접 입력")을 사용하십시오.
```

### overloading
* AceTM.pv(page:)
### 매개변수
* page: 직접 페이지명 입력
### 예제코드

```swift
// in swift
AceTM.pv()
// or
AceTM.pv(page: "직접 입력")
```

```objectivec
// in objc
[AceTM pv];
// or
[AceTM pvWithPage:"직접 입력"];
```

# 1.3 웹앱 관련

웹앱의 경우 웹뷰가 포함된 viewController의 viewDidLoad에서 autoPv 설정을 false, NO로 해주셔야 합니다.
  * swift: AceTM.viewDidLoad(autoPv: false)
  * objective-c: [AceTM viewDidLoadWithAutoPv:NO];
# WKWebView 사용을 권장합니다.
* [UIWebView](https://developer.apple.com/documentation/uikit/uiwebview)는 iOS 12에서 deprecated 됐습니다.
* [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview)를 권장합니다.
## AceTM.webViewDidStartLoad
* UIWebView/wkWebView의 webViewDidStartLoad delegate 메서드 에서 사용 합니다.
### 매개변수
* webView: UIView?
### 예제코드

```swift
// in swift
AceTM.webViewDidStartLoad(webView: webView)
```

```objectivec
// in objc
[AceTM webViewDidStartLoadWithWebView:webView];
```

## AceTM.webViewDidFinishLoad
* UIWebView/wkWebView의 webViewDidFinishLoad delegate 메서드 에서 사용 합니다.
### 매개변수
* webView: UIView?
### 예제코드

```swift
// in swift
AceTM.webViewDidFinishLoad(webView: webView)
```

```objectivec
// in objc
[AceTM webViewDidFinishLoadWithWebView:webView];
```

## AceTM.uiWebView(webView:shouldStartLoadWith:navigationType)
* UIWebView 에서 사용합니다.
* UIWebView 에서 ACE 웹스크립트와 통신하기 위한 메서드입니다.

### 중요 참고사항!!
* [Script 설치 가이드 Wiki](https://github.com/nhnent/ace.guide.script/wiki)

```diff
- 웹페이지의 페이지 이동전에 로그를 전송해야 합니다.
- UIWebView는 document.location을 이용해 Ace 웹스크립트와 네이티브 SDK가 통신하기 때문입니다.
- 다음과 같이 document.location을 먼저 사용하는 경우
- 뒤에 Ace 웹스크립트 통신으로 인해 페이지 이동이 실패할 수 있습니다.
```
```javascript
// failed case
document.location = "https://new.acecounter.com";
_AceTM.PV('/example.html');

// succeed case
_AceTM.PV('/example.html');
document.location = "https://new.acecounter.com";
```
### 매개변수
* webView: UIWebView?
* request: URLRequest?
* navigationType: UIWebViewNavigationType
### 예제코드

```swift
// in swift
AceTM.uiWebView(webView: webView, shouldStartLoadWith: request, navigationType: navigationType)
```

```objectivec
// in objc
[AceTM uiWebViewWithWebView:webView shouldStartLoadWith:request navigationType:navigationType];
```

## AceTM.uiWebViewDidStartLoad (deprecated 1.2.7)
* UIWebView 에서 사용합니다.
* UIWebView 의 webViewDidStartLoad delegate 메서드 에서 사용 합니다.
* WKWebView 의 추가로 UIWebView에서 사용하는 것임을 명시적으로 표시 합니다.
### 매개변수
* webView: UIWebView?
### 예제코드

```swift
// in swift
AceTM.uiWebViewDidStartLoad(webView: webView)
```

```objectivec
// in objc
[AceTM uiWebViewDidStartLoadWithWebView:webView];
```

## AceTM.uiWebViewDidFinishLoad (deprecated 1.2.7)
* UIWebView 에서 사용합니다.
* UIWebView 의 uiWebViewDidFinishLoad delegate 메서드 에서 사용 합니다.
* WKWebView 의 추가로 UIWebView에서 사용하는 것임을 명시적으로 표시 합니다.
### 매개변수
* webView: UIWebView?
### 예제코드

```swift
// in swift
AceTM.uiWebViewDidFinishLoad(webView: webView)
```

```objectivec
// in objc
[AceTM uiWebViewDidFinishLoadWithWebView:webView];
```

## AceTM.loadView(_:wkUserContentController:)
* WKWebview 에서 사용합니다.
* WKWebview 초기화시 ACE 웹스크립트와 통신하기 위한 설정을 진행합니다.
* WKWebview 를 사용할 때는 꼭 loadView() 또는 viewDidLoad()에서 호출해주셔야 합니다.
### 매개변수
* self: WKScriptMessageHandler? 프로토콜을 구현한 클래스
* jsctrl: WKUserContentController?
### 예제코드

```swift
// in swift
AceTM.loadView(self, wkUserContentController:jsctrl)
```

```objectivec
// in objc
[AceTM loadView:self wkUserContentController:jsctrl];
```

## AceTM.wkWebViewDidStartLoad(webView:) (deprecated 1.2.7)
* WKWebview 에서 사용합니다.
* func webView(_ webView: WKWebView, didStartProvisionalNavigation navigation: WKNavigation!) 에서 사용합니다.
### 매개변수
* webView: WKWebView?
### 예제코드

```swift
// in swift
AceTM.wkWebViewDidStartLoad(webView: webView)
```

```objectivec
// in objc
[AceTM wkWebViewDidStartLoadWithWebView:webView];
```

## AceTM.wkWebViewDidFinishLoad(webView:) (deprecated 1.2.7)
* WKWebview 에서 사용합니다.
* func webView(_ webView: WKWebView, didFinish navigation: WKNavigation!) 에서 사용합니다.
### 매개변수
* webView: WKWebView?
### 예제코드

```swift
// in swift
AceTM.wkWebViewDidFinishLoad(webView: webView)
```

```objectivec
// in objc
[AceTM wkWebViewDidFinishLoadWithWebView:webView];
```

## AceTM.userContentController(_:didReceive:)
* WKWebview 에서 사용합니다.
* userContentController(_:didReceive:) 에서 사용합니다.
### 매개변수
* userContentController: WKUserContentController?
* message: WKScriptMessage?
### 예제코드

```swift
// in swift
AceTM.userContentController(userContentController, didReceive: message)
```

```objectivec
// in objc
[AceTM userContentController:userContentController didReceive:message];
```

# 1.4 로그인 관련

로그인/가입/탈퇴 을/를 위한 API 목록을 제공합니다.

## AceTM.join(responder:userId:userValue:) (deprecated 1.3.0)
* 회원 가입시 이벤트를 수집합니다.
### 매개변수
* responder: UIResponder?
* userId: String, 회원가입한 유저의 ID
* userValue: Int, 회원가입한 유저의 등급
### 예제코드

```swift
// in swift
AceTM.join(responder: self, userId: "유저 아이디", userValue: 1000);
```

```objectivec
// in objc
[AceTM joinWithResponder:self userId:@"유저 아이디" userValue:1000];
```

## AceTM.join(userId:userValue:)
* 회원 가입시 이벤트를 수집합니다.
### 매개변수
* userId: String, 회원가입한 유저의 ID
* userValue: Int, 회원가입한 유저의 등급
### 예제코드

```swift
// in swift
AceTM.join(userId: "유저 아이디", userValue: 1000);
```

```objectivec
// in objc
[AceTM joinWithUserId:@"유저 아이디" userValue:1000];
```

## AceTM.deactivate(responder:userId:) (deprecated 1.3.0)
* 회원 탈퇴시 이벤트를 수집합니다.
### 매개변수
* responder: UIResponder?
* userId: String, 회원가입한 유저의 ID
### 예제코드

```swift
// in swift
AceTM.deactivate(responder: self, userId: "유저 아이디");
```

```objectivec
// in objc
[AceTM deactivateWithResponder:self userId:@"유저아이디"];
```

## AceTM.deactivate(responder:userId:)
* 회원 탈퇴시 이벤트를 수집합니다.
### 매개변수
* userId: String, 회원가입한 유저의 ID
### 예제코드

```swift
// in swift
AceTM.deactivate(userId: "유저 아이디");
```

```objectivec
// in objc
[AceTM deactivateWithUserId:@"유저 아이디"];
```

## AceTM.login(responder:userId:userAge:userGender:) (deprecated 1.3.0)
* 로그인시 이벤트를 수집합니다.
### overloading
* AceTM.login(responder:userId:userAge:userGender:groupDictionary:)
* AceTM.login(responder:userId:userAge:userGender:group1:group2:group3:group4:group5:)

### 매개변수
* responder: UIResponder?
* page: String, 페이지 명
* userId: String, 로그인 유저의 ID
* userAge: Int, 로그인 유저의 나이
* userGender: String, 로그인 유저의 성별, (AceTM.GD_MAN, AceTM_WOMAN, AceTM.GD_UNKNOWN)
* group1: Int
* group2: Int
* group3: Int
* group4: Int
* group5: Int
* groupDictionary: [String: Int], group1~5를 하나의 객체를 [String: Int](or NSDictionary)로 사용
### 예제코드

```swift
// in swift
AceTM.login(responder: self, userId: "유저아이디", userAge: 25, userGender: AceTM.GD_MAN)
// or
AceTM.login(responder: self, userId: "유저아이디", userAge: 25, userGender: AceTM.GD_MAN, group1: 1, group2: 2, group3: 0, group4: 0, group5: 0)
// or
let groupDictionary: [String:Int] = ["group1":1, "group2":2, "group3":3, "group4":4, "group5":5]
AceTM.login(responder: self, userId: "유저아이디", userAge: 25, userGender: AceTM.GD_MAN, groupDictionary: groupDictionary)
```

```objectivec
// in objc
[AceTM loginWithResponder:self userId:@"test" userAge:25 userGender:[AceTM GD_MAN]];
// or
NSDictionary<NSString *, NSNumber*> *group = @{
    @"group1": [NSNumber numberWithInt:1],
    @"group2": [NSNumber numberWithInt:2],
    @"group3": [NSNumber numberWithInt:3],
    @"group4": [NSNumber numberWithInt:4],
    @"group5": [NSNumber numberWithInt:5]
};
[AceTM loginWithResponder:self userId:@"유저아이디" userAge:25 userGender:[AceTM GD_MAN] groupDictionary:group];
```

## AceTM.login(page:userId:userAge:userGender:)
* 로그인시 이벤트를 수집합니다.
### overloading
* AceTM.login(page:userId:userAge:userGender:groupDictionary:)
* AceTM.login(page:userId:userAge:userGender:group1:group2:group3:group4:group5:)
* AceTM.login(userId:userAge:userGender:)
* AceTM.login(userId:userAge:userGender:groupDictionary:)
* AceTM.login(userId:userAge:userGender:group1:group2:group3:group4:group5:)

### 매개변수
* page: String, 페이지 명
* userId: String, 로그인 유저의 ID
* userAge: Int, 로그인 유저의 나이
* userGender: String, 로그인 유저의 성별, (AceTM.GD_MAN, AceTM_WOMAN, AceTM.GD_UNKNOWN)
* group1: Int
* group2: Int
* group3: Int
* group4: Int
* group5: Int
* groupDictionary: [String: Int], group1~5를 하나의 객체를 [String: Int](or NSDictionary)로 사용
### 예제코드

```swift
// in swift
AceTM.login(userId: "유저아이디", userAge: 25, userGender: AceTM.GD_MAN)
// or
AceTM.login(userId: "유저아이디", userAge: 25, userGender: AceTM.GD_MAN, group1: 1, group2: 2, group3: 0, group4: 0, group5: 0)
// or
let groupDictionary: [String:Int] = ["group1":1, "group2":2, "group3":3, "group4":4, "group5":5]
AceTM.login(userId: "유저아이디", userAge: 25, userGender: AceTM.GD_MAN, groupDictionary: groupDictionary)
```

```objectivec
// in objc
[AceTM loginWithUserId:@"test" userAge:25 userGender:[AceTM GD_MAN]];
// or
NSDictionary<NSString *, NSNumber*> *group = @{
    @"group1": [NSNumber numberWithInt:1],
    @"group2": [NSNumber numberWithInt:2],
    @"group3": [NSNumber numberWithInt:3],
    @"group4": [NSNumber numberWithInt:4],
    @"group5": [NSNumber numberWithInt:5]
};
[AceTM loginWithUserId:@"유저아이디" userAge:25 userGender:[AceTM GD_MAN] groupDictionary:group];
```

# 1.5 deeplink, push 관련

deeplink, push을 위한 API 목록을 제공합니다.

## AceTM.appOpenUrl(responder:url:) (deprecated 1.3.0)
* deeplink로 인해 앱이 forground 된 경우 호출되는 delegate에 코드를 삽입합니다.
### 매개변수
* responder: UIResponder?
* url: URL?
### 예제코드

```swift
// in swift
AceTM.appOpenUrl(responder: self, url: url)
```

```objectivec
// in objc
[AceTM appOpenUrlWithResponder:self url:url];
```

## AceTM.appOpenUrl(url:)
* deeplink로 인해 앱이 forground 된 경우 호출되는 delegate에 코드를 삽입합니다.
### 매개변수
* url: URL?
### 예제코드

```swift
// in swift
AceTM.appOpenUrl(url: url)
```

```objectivec
// in objc
[AceTM appOpenUrlWithUrl:url];
```

## AceTM.push(data:)
* Push로 인해 앱이 forground 된 경우 호출되는 delegate에 코드를 삽입합니다.
### 매개변수
* data: data: [AnyHashable : Any]?
### 예제코드

```swift
// in swift
AceTM.push(data: response.notification.request.content.userInfo)
```

```objectivec
// in objc
[AceTM pushWithData:userInfo];
```

# 1.6 커머스 관련

커머스(Commerce) 위한 API 목록을 제공합니다.

## AceTM.customerClick(clickName:)
* 클릭 이벤트 발생시 수집합니다.
### 매개변수
* clickName: String?, 클릭 이벤트 이름
### 예제코드

```swift
// in swift
AceTM.customerClick(clickName: "클릭이름")
```

```objectivec
// in objc
[AceTM customerClickWithClickName:@"클릭이름"];
```

## AceTM.tel(phoneNumber:)
* 전화 이벤트 발생시 해당 전화 번호를 수집합니다.
### 매개변수
* phoneNumber: String?, 전화번호, 번호 구분은 '-' 을 사용(ex: 010-0000-0000)
### 예제코드

```swift
// in swift
AceTM.tel(phoneNumber: "010-0000-0000")
```

```objectivec
// in objc
[AceTM telWithPhoneNumber:@"010-0000-0000"];
```

## AceTM.sns(productNumber:sns:)
* 공유 버튼 클릭시 이벤트를 수집합니다.
### 매개변수
* productNumber: String?, 공유하고자 하는 상품의 번호
* sns: String?, 소셜네트워크 이름
### 예제코드

```swift
// in swift
AceTM.sns(productNumber: "",sns: "소셜네트워크 이름")
```

```objectivec
// in objc
[AceTM snsWithProductNumber:@"" sns:@"소셜네트워크이름"];
```

## AceTM.bannerClick(promotionCode: Int, bannerCode: Int)
* 배너 클릭시 이벤트를 수집합니다.
### 매개변수
* promotionCode: Int, 프로모션 코드
* bannerCode: Int, 배너 코드
### 예제코드

```swift
// in swift
AceTM.bannerClick(promotionCode: 1, bannerCode: 2)
```

```objectivec
// in objc
[AceTM bannerClickWithPromotionCode:1 bannerCode:2];
```

## AceTM.bannerView(promotionCode: Int, bannerCode: Int)
* 배너 클릭시 이벤트를 수집합니다.
### 매개변수
* promotionCode: Int, 프로모션 코드
* bannerCode: Int, 배너 코드
### 예제코드

```swift
// in swift
AceTM.bannerView(promotionCode: 1, bannerCode: 2)
```

```objectivec
// in objc
[AceTM bannerViewWithPromotionCode:1 bannerCode:2];
```

## AceTM.pay(payName:product:)
* 단일제품 결제 이벤트시 로그를 수집합니다.
### overloading
* AceTM.pay(payName:products:)
  * 복수제품 결제
### 매개변수
* payName: String?, 지불 방법(ex: NPAY, PAYCO...)
* product: AceProduct?, 구매할 상품의 Product 객체
* products: [AceProduct]?, 구매할 상품의 Product 객체 배열
### 예제코드

```swift
// in swift
let product: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
product.addOption(option: AceOption(code: "옵션코드", name: "옵션명", quantity: 2))
product.addOption(option: AceOption (code: "옵션코드", name: "옵션명", quantity: 4))
AceTM.pay(payName: "카카오톡 페이", product: product)
// or
let product1: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
product1.addOption(option: AceOption(code: "옵션코드", name: "옵션명", quantity: 2))
let product2: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
AceTM.pay(payName: "카카오톡 페이", products: [product1, product2])
```

```objectivec
// in objc
AceProduct* product = [[AceProduct alloc] initWithName:@"제품명" code:@"제품코드" price:3000 quantity:2];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:3]];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:4]];
[AceTM payWithPayName:@"카카오페이" product:product];
// or
AceProduct* product1 = [[AceProduct alloc] initWithName:@"제품명" code:@"제품코드" price:3000 quantity:2];
AceProduct* product2 = [[AceProduct alloc] initWithName:@"옵션명" code:@"옵션코드" price:3000 quantity:2];
[product2 addOptionWithOption:[[AceOption alloc] initWithCode:@"제품코드" name:@"제품명" quantity:3]];
[AceTM payWithPayName:@"카카오페이" products:[NSArray arrayWithObjects:product1, product2, nil]];
```

## AceTM.review(productNumber:reviewContents:score:)
* 제품 평점 이벤트를 수집합니다.
### 매개변수
* productNumber: String?, 제품 번호
* reviewContents: String?, 리뷰 내용
* score: Int, default(0) 평점
### 예제코드

```swift
// in swift
AceTM.review(productNumber: "상품번호", reviewContents: "상품평", score: 5)
```

```objectivec
// in objc
[AceTM reviewWithProductNumber:@"상품번호" reviewContents:@"상품평" score:4];
```

## AceTM.addCart(product:)
* 장바구니 담을때 이벤트를 수집합니다.
### 매개변수
* product: AceProduct?, 장바구니에 담을 상품의 Product 객체
### 예제코드

```swift
// in swift
let product: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
product.addOption(option: AceOption(code: "옵션코드", name: "옵션명", quantity: 2))
product.addOption(option: AceOption (code: "옵션코드", name: "옵션명", quantity: 4))
AceTM.addCart(product: product)
```

```objectivec
// in objc
AceProduct* product = [[AceProduct alloc] initWithName:@"제품명" code:@"제품코드" price:3000 quantity:2];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:3]];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:4]];
[AceTM addCartWithProduct:product];
```

## AceTM.wishList(product:)
* 위시 리스트에 담을때 이벤트를 수집합니다.
### 매개변수
* product: AceProduct?, 위시 리스트에 담을 상품의 Product 객체
### 예제코드

```swift
// in swift
let product: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
product.addOption(option: AceOption(code: "옵션코드", name: "옵션명", quantity: 2))
product.addOption(option: AceOption (code: "옵션코드", name: "옵션명", quantity: 4))        
AceTM.wishList(product: product)
```

```objectivec
// in objc
AceProduct* product = [[AceProduct alloc] initWithName:@"제품명" code:@"제품코드" price:3000 quantity:2];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:3]];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:4]];
[AceTM wishListWithProduct:product];
```

## AceTM.buyNow(product:)
* 즉시 구매시 이벤트를 수집합니다.
### 매개변수
* product: AceProduct?, 즉시 구매할 상품의 Product 객체
### 예제코드

```swift
// in swift
let product: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
product.addOption(option: AceOption(code: "옵션코드", name: "옵션명", quantity: 2))
product.addOption(option: AceOption (code: "옵션코드", name: "옵션명", quantity: 4))        
AceTM.buyNow(product: product)
```

```objectivec
// in objc
AceProduct* product = [[AceProduct alloc] initWithName:@"제품명" code:@"제품코드" price:3000 quantity:2];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:3]];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:4]];
[AceTM buyNowWithProduct:product];
```

## AceTM.buyList(paymentMethod:orderNumber:totalPrice:product:)
* 구매 완료시 이벤트를 수집합니다.
### overloading
* AceTM.buyList(paymentMethod:orderNumber:totalPrice:products:)
### 매개변수
* paymentMethod: String?, 구매방법(신용카드, 현금, 기타 등등...)
* orderNumber: String?, 주문 번호
* totalPrice: Any?, 구매 상품의 총 가격, String, Double 타입 사용가능
* product: AceProduct?, 구매한 상품의 Product 객체
* products: [AceProduct]?, 구매한 상품의 Product 객체 배열
### 예제코드

```swift
// in swift
let product: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
product.addOption(option: AceOption(code: "옵션코드", name: "옵션명", quantity: 2))
product.addOption(option: AceOption (code: "옵션코드", name: "옵션명", quantity: 4))
AceTM.buyList(paymentMethod: "무통장",orderNumber: "1003020", totalPrice: "50000", product: product)
// or
let product1: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
product1.addOption(option: AceOption(code: "옵션코드", name: "옵션명", quantity: 2))
let product2: AceProduct = AceProduct(name: "제품명", code: "제품코드", price: 3000, quantity: 2)
AceTM.buyList(paymentMethod: "무통장",orderNumber: "1003020", totalPrice: "50000", products: [product1,  product2])
```

```objectivec
// in objc
AceProduct* product = [[AceProduct alloc] initWithName:@"제품명" code:@"제품코드" price:3000 quantity:2];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:3]];
[product addOptionWithOption:[[AceOption alloc] initWithCode:@"옵션코드" name:@"옵션명" quantity:4]];
[AceTM buyListWithPaymentMethod:@"신용카드" orderNumber:@"주문번호" totalPrice:@"20000" product:product];
// or
AceProduct* product1 = [[AceProduct alloc] initWithName:@"제품명" code:@"제품코드" price:3000 quantity:2];
AceProduct* product2 = [[AceProduct alloc] initWithName:@"옵션명" code:@"옵션코드" price:3000 quantity:2];
[product2 addOptionWithOption:[[AceOption alloc] initWithCode:@"제품코드" name:@"제품명" quantity:3]];
[AceTM buyListWithPaymentMethod:@"신용카드" orderNumber:@"A199999" totalPrice:@"20000" products:[NSArray arrayWithObjects:product1, product2, nil]];
```

## AceTM.detailView(responder:productNumber:productName:productPrice:productCategory:productImageUrl:) (deprecated 1.3.0)
* 상세보기시 이벤트 수집합니다.
### overloading
* AceTM.detailView(page:productNumber:productName:productPrice:productCategory:productImageUrl:)
### 매개변수
* responder: UIResponder?
* page: String?, 페이지 명
* productNumber: String?, 상세 보기한 상품의 번호
* productName: String?, 상세 보기한 상품의 이름
* productPrice: Double, 상세 보기한 상품의 가격
* productCategory: String?, 상세 보기한 상품의 카테고리
* productImageUrl: String?, 상세 보기한 이미지 url
### 예제코드

```swift
// in swift
AceTM.detailView(responder: self, productNumber: "상품번호", productName: "상품이름", productPrice: 10000,
productCategory: "상품카테고리", productImageUrl: "상품 이미지 URL")
// or
AceTM.detailView(page: "페이지명", productNumber: "상품번호", productName: "상품이름", productPrice: 10000,
productCategory: "상품카테고리", productImageUrl: "상품 이미지 URL")
```

```objectivec
// in objc
[AceTM detailViewWithResponder:self productNumber: @"상품번호" productName: @"상품이름" productPrice: 10000
productCategory: @"상품카테고리" productImageUrl: @"상품 이미지 URL"];
// or
[AceTM detailViewWithPage:@"페이지명" productNumber: @"상품번호" productName: @"상품이름" productPrice: 10000
productCategory: @"상품카테고리" productImageUrl: @"상품 이미지 URL"];
```

## AceTM.detailView(productNumber:productName:productPrice:productCategory:productImageUrl:)
* 상세보기시 이벤트 수집합니다.
### overloading
* AceTM.detailView(page:productNumber:productName:productPrice:productCategory:productImageUrl:)
### 매개변수
* page: String?, 페이지 명
* productNumber: String?, 상세 보기한 상품의 번호
* productName: String?, 상세 보기한 상품의 이름
* productPrice: Double, 상세 보기한 상품의 가격
* productCategory: String?, 상세 보기한 상품의 카테고리
* productImageUrl: String?, 상세 보기한 이미지 url
### 예제코드

```swift
// in swift
AceTM.detailView(productNumber: "상품번호", productName: "상품이름", productPrice: 10000,
productCategory: "상품카테고리", productImageUrl: "상품 이미지 URL")
// or
AceTM.detailView(page: "페이지명", productNumber: "상품번호", productName: "상품이름", productPrice: 10000,
productCategory: "상품카테고리", productImageUrl: "상품 이미지 URL")
```

```objectivec
// in objc
[AceTM detailViewWithProductNumber:@"상품번호" productName: @"상품이름" productPrice: 10000
productCategory: @"상품카테고리" productImageUrl: @"상품 이미지 URL"];
// or
[AceTM detailViewWithPage:@"페이지명" productNumber: @"상품번호" productName: @"상품이름" productPrice:
10000 productCategory: @"상품카테고리" productImageUrl: @"상품 이미지 URL"];
```

# 1.7 검색 관련

검색을 위한 API 목록을 제공합니다.

## AceTM.innerSearch(responder:keyword:) (deprecated 1.3.0)
* 내부 검색 이벤트를 수집합니다.
### overloading
* innerSearch(page:keyword:)
### 매개변수
* responder: UIResponder?
* page: String?, 페이지명
* keyword: String?, 검색한 키워드
### 예제코드

```swift
// in swift
AceTM.innerSearch(responder: self, keyword: "검색어")
// or
AceTM.innerSearch(page: "메인페이지", keyword: "검색어")
```

```objectivec
// in objc
[AceTM innerSearchWithResponder:self keyword:@"검색어"];
// or
[AceTM innerSearchWithPage:@"메인페이지" keyword:@"검색어"];
```

## AceTM.innerSearch(keyword:)
* 내부 검색 이벤트를 수집합니다.
### overloading
* innerSearch(page:keyword:)
### 매개변수
* page: String?, 페이지명
* keyword: String?, 검색한 키워드
### 예제코드

```swift
// in swift
AceTM.innerSearch(keyword: "검색어")
// or
AceTM.innerSearch(page: "메인페이지", keyword: "검색어")
```

```objectivec
// in objc
[AceTM innerSearchWithKeyword:@"검색어"];
// or
[AceTM innerSearchWithPage:@"메인페이지" keyword:@"검색어"];
```

# CocoaPods 설치 가이드

항상 최신 버전에 연결하려면 SDK 자체를 다운로드하는 대신 CocoaPods를 사용하여 AceCounter Plus iOS SDK(AceAnalytics)에 연결하세요.

* `중요`
    * `1.3.15` swift 4.2 대응 framework 입니다.
        * Xcode 10.x 이상의 환경에서 사용합니다.
    * `1.3.14` swift 4.1 대응 framework 입니다.
        * Xcode 9.3 <= `1.3.14` <= Xcode 9.4.1 의 환경에서 사용합니다.
        * `pod 'AceAnalytics', '= 1.3.14'`
        * swift 4.1 대응은 당분간 최신 버전에서 패치버전 1 낮은 버전으로 제공합니다.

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

# FAQ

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

## Q : SDK를 설치하고 앱 배포 또는 validate 검사시 x86_64, i386 오류가 납니다.
* ACE iOS SDK는 앱 배포 또는 아이폰에 빌드시 추가작업이 필요합니다.
  * [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#ace-ios-sdk%EB%8A%94-universal-build%EB%A1%9C-fat-file-%ED%98%95%ED%83%9C%EB%A1%9C-%EC%A0%9C%EA%B3%B5%EB%90%A9%EB%8B%88%EB%8B%A4) 참고바랍니다.
* `run script`를 앱 타겟에 추가하지 않고 앱을 배포하거나 validate 검사를 하면 아래와 같은 오류가 발생합니다.
* `run script`를 `Build Phases` 가장 하단에 있도록 합니다.

![x86_64_error](./assets/x86_64_error.png)

## Q : 테스트시 테스트 폰 또는 특정 단말기의 수집 여부를 확인 하고 싶습니다.
* 몇가지 추가 정보와 함께 수집 확인 요청을 고객센터를 통해서 문의를 주시면 확인해드립니다.
    1. SDK 정상 설치 후 실행시 Xcode 콘솔창에 `AceSDK Info:cid: 1540533613943671925` 와 같이 출력 됩니다.
    2. 발급 받은 sid와 함께 1번의 cid 값 그리고 실행한 날짜와 시간을 알려주시기 바랍니다.

## Q : Apple Crash organizer에 보고된 AceTM 관련 오류 제보를 하고 싶습니다.
* AceTM 관련 모든 오류를 제보 받습니다.
* 제보된 오류는 빠른 시일 내에 수정하도록 노력 하겠습니다.
* 제보 방법은 다음과 같습니다.
1. Xcode 상단메뉴 > Window > Organizer 실행
2. AceTM 관련 Crash를 선택 후 마우스 오른쪽 클릭 `Show in Finder` 선택

![apple_crash_show_in_finder](./assets/apple_crash_show_in_finder.png)
3. `xccrashpoint`의 파일을 [고객센터](https://new.acecounter.com/common/front/svcCenter/inquiry)의 `1:1문의` 기능을 이용해 첨부파일로 첨부하고 내용 작성 후 제보

![apple_crash_select_crashpoint_file_in_finder](./assets/apple_crash_select_crashpoint_file_in_finder.png)

# 릴리스 노트

AceCounter Plus iOS SDK 릴리스 노트 입니다.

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
