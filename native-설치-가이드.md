AceCounter Plus native iOS SDK 설치 가이드 입니다.

# 구성
* [SDK 다운로드](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sdk-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C)
* [Project에 SDK 추가하는 방법](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#project%EC%97%90-sdk-%EC%B6%94%EA%B0%80%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)
* [Info.plist 설정](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#infoplist-%EC%84%A4%EC%A0%95)
* [AceCounter Plus SID 설정](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#user-content-acecounter-plus-sid-설정)
* [objective-c 개발 환경의 경우](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#objective-c-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD%EC%9D%98-%EA%B2%BD%EC%9A%B0)
* [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#ace-ios-sdk%EB%8A%94-universal-build%EB%A1%9C-fat-file-%ED%98%95%ED%83%9C%EB%A1%9C-%EC%A0%9C%EA%B3%B5%EB%90%A9%EB%8B%88%EB%8B%A4)
* [framework import 하기](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#framework-import-%ED%95%98%EA%B8%B0)
* [SDK 초기화 하기](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sdk-%EC%B4%88%EA%B8%B0%ED%99%94-%ED%95%98%EA%B8%B0)
* [기본적인 페이지뷰(PageView) 수집 방법](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-%ED%8E%98%EC%9D%B4%EC%A7%80%EB%B7%B0pageview-%EC%88%98%EC%A7%91-%EB%B0%A9%EB%B2%95)
* [Hybrid/Web App에 ACE SDK 적용 하기](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#hybridweb-app%EC%97%90-ace-sdk-%EC%A0%81%EC%9A%A9-%ED%95%98%EA%B8%B0)
  * [UIWebView](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#uiwebview)
  * [WKWebView](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#wkwebview)
* [DeepLink](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#deeplink)
* [Push 서비스](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#push-%EC%84%9C%EB%B9%84%EC%8A%A4)
  * [APNS](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#apns)

## SDK 다운로드
ACECounter Plus 관리자 페이지에서 서비스 관리 > 분석 스크립트 선택 > 다운로드
<p align="center">
<img src="./assets/download_sdk.png"/>
</p>

## Project에 SDK 추가하는 방법

1. Framework 추가하기 (Xcode>프로젝트파일> AceTM-x.y.z.framework Drag&Drop)
<p align="center">
<img src="./assets/README1.png"/>
</p>

2. Framwoke 설정하기 (프로젝트>Embedded Binaries> AceTM-x.y.z.framework 추가)
<p align="center">
<img src="./assets/README2.png"/>
</p>

3. 중복 확인
  * Framwork 링크 제거(경우에 따라 Linked Frameworks and Libraries가 두개 추가 될 수 있음)
  * 프로젝트>프로젝트>Embedded Binaries>AceTM-x.y.z.framework 추가>AceTM-x.y.z.framework 가 1개만 있을 수 있도록 다른 하나 삭제
  <p align="center">
  <img src="./assets/README3.png"/>
  </p>

## Info.plist 설정
* 인터넷 퍼미션 추가
<p align="center">
<img src="./assets/README5.png"/>
</p>

## AceCounter Plus SID 설정
* Info.plist에 ACECOUNTER_SID key 추가 (deprecated 1.2.0)
  * ACECOUNTER_SID 이름으로 추가 후 할당 받은 sid 입력
<p align="center">
<img src="./assets/README6.png"/>
</p>

* AppDelegate에서 초기화시 ACECOUNTER_SID 주입 (recommend)
  * [SDK 초기화 하기](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sdk-%EC%B4%88%EA%B8%B0%ED%99%94-%ED%95%98%EA%B8%B0)를 참고하세요.

## objective-c 개발 환경의 경우
* Build Settings > Always Embed Swift Standard Libraries 를 YES로 변경
<p align="center">
<img src="./assets/always_embed_swift_standard_lib.png"/>
</p>

* 브릿지 헤더파일을 import 해서 사용이 가능합니다.
  * `#import <AceTM/AceTM-Swift.h>`

## ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.
* Universal Build로 아래와 같이 모든 아키텍쳐가 포함된 파일이므로 앱 스트어 배포시에는 x86_64, i386 아키텍처를 제거해서 배포해야합니다.
<p align="center">
<img src="./assets/architectures.png"/>
</p>

* Build Phases > + 버튼 눌러서 run script 추가
<p align="center">
<img src="./assets/add_run_script.png"/>
</p>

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
<p align="center">
<img src="./assets/embed_frameworks_first.png"/>
</p>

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

각 UIViewController의 viewDidLoad() 함수에 아래 코드 삽입 :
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
<p align="center">
<img src="./assets/deep_link.png"/>
</p>

AppDelegate 에 deeplink 수신시 호출되는 delegate 메서드에 코드 추가:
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
2. AppDelegate 에 APNS 수신시 호출되는 delegate 메서드에 코드 추가:
```swift
// in swift
import UserNotifications

func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void) {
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
