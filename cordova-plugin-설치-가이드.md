AceCounter Plus cordova plugin iOS SDK 설치 가이드 입니다.
* IONIC 플랫폼 위주로 설명

# 구성
* [SDK 다운로드](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sdk-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C)
* [Project에 SDK 추가하는 방법](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#project%EC%97%90-sdk-%EC%B6%94%EA%B0%80%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)
* [Info.plist 설정](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#infoplist-%EC%84%A4%EC%A0%95)
* [objective-c 개발 환경의 경우](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#objective-c-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD%EC%9D%98-%EA%B2%BD%EC%9A%B0)
* [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#ace-ios-sdk%EB%8A%94-universal-build%EB%A1%9C-fat-file-%ED%98%95%ED%83%9C%EB%A1%9C-%EC%A0%9C%EA%B3%B5%EB%90%A9%EB%8B%88%EB%8B%A4)
* [bundle ID 확인](./cordova-plugin-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#bundle-id-확인)
* [Plugin 설치](./cordova-plugin-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#plugin-설치)
* [SDK 초기화 하기](./cordova-plugin-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sdk-%EC%B4%88%EA%B8%B0%ED%99%94-%ED%95%98%EA%B8%B0)
* [Sample](./cordova-plugin-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sample)
* [ACE 웹스크립트 적용하기](./cordova-plugin-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#deeplink)
* [DeepLink](./cordova-plugin-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#deeplink)
* [Push 서비스](./cordova-plugin-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#push-%EC%84%9C%EB%B9%84%EC%8A%A4)

## SDK 다운로드
* [SDK 다운로드](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#sdk-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C) 와 동일

## Project에 SDK 추가하는 방법
* [Project에 SDK 추가하는 방법](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#project%EC%97%90-sdk-%EC%B6%94%EA%B0%80%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95) 와 동일

## Info.plist 설정
* [Info.plist 설정](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#infoplist-%EC%84%A4%EC%A0%95) 와 동일

## objective-c 개발 환경의 경우
* [objective-c 개발 환경의 경우](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#objective-c-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD%EC%9D%98-%EA%B2%BD%EC%9A%B0) 와 동일

## ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.
* [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./native-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C#ace-ios-sdk%EB%8A%94-universal-build%EB%A1%9C-fat-file-%ED%98%95%ED%83%9C%EB%A1%9C-%EC%A0%9C%EA%B3%B5%EB%90%A9%EB%8B%88%EB%8B%A4) 와 동일

## bundle ID 확인
* cordova/IONIC 프로젝트의 config.xml 파일에 widget id 값이 서비스 추가 입력한 bundle ID와 동일한지 확인합니다.
<p align="center">
<img src="./assets/server_bundle_id.png"/>
</p>

## Plugin 설치
1. cordova/IONIC 프로젝트에 native SDK를 위 내용을 참고해 설치
2. 다음 명령어를 실행해 정상 빌드를 확인합니다.
```
ionic cordova build ios
```
3. 다운받은 SDK에 plugins_src 폴더채 cordova/IONIC 프로젝트로 복사, 붙여넣기 합니다.
<p align="center">
<img src="./assets/plugins_src_copy.png"/>
</p>
4. 프로젝트 위치에서 아래 명령어를 실행합니다.

```
cordova plugin add plugins_src/AceSDK

또는

ionic cordova plugin add plugins_src/AceSDK
```
5. 다음 명령어를 실행해 정상 빌드를 확인합니다.
```
ionic cordova build ios
```
6. xcode로 프로젝트를 열어 AceSDK가 정상적으로 추가 됐는지 확인합니다.
      1. cordova_plugins.js에 AceSDK 내용 포함 확인
      2. 프로젝트 > Plugins 에 AceSDK.m 파일 포함 확인

## SDK 초기화 하기
IONIC 프로젝트를 생성하면 기본으로 생성되는 Home 을 기준으로 설명합니다.

1. AceSDK plugin 사용을 위해 `declare let AceSDK: any;`를 추가합니다.
```typescript
import { Component } from '@angular/core';
import { Platform } from 'ionic-angular';
import { NavController } from 'ionic-angular';

declare let AceSDK: any;
@Component({
  selector: 'page-home',
  templateUrl: 'home.html'
})
```
2. init를 호출해 초기화합니다.
* 상세 내용은 [javascript API 가이드](./cordova-javascript-api-%EA%B0%80%EC%9D%B4%EB%93%9C#acesdkinitserviceid-isdebugmode-successcallback-failurecallback) 참고하세요.
```typescript
AceSDK.init('YOUR_ACECOUNTER_SID', true, function (result) {
    alert(JSON.stringify(result, undefined, 2));
}, function (result) {
    alert(JSON.stringify(result, undefined, 2));
});
```

## Sample
* IONIC에서 `SDK 초기화 -> serviceId 확인 -> 기본 페이지뷰(PageView) 수집`까지의 Sample 소스
    * 상세 내용은 [javascript API 가이드](./cordova-javascript-api-%EA%B0%80%EC%9D%B4%EB%93%9C) 참고하세요.
* `중요`
    * 2018-09 현재 Ace iOS cordova plugin은 Ace 웹스크립트를 통해서 연동합니다.
        * Ace iOS native, cordova plugin 2개만으로는 연동하기 어렵습니다.
    * 자세한 것은 Ace 웹스크립트 가이드를 참고하세요
```typescript
import { Component } from '@angular/core';
import { Platform } from 'ionic-angular';
import { NavController } from 'ionic-angular';

declare let AceSDK: any;
@Component({
  selector: 'page-home',
  templateUrl: 'home.html'
})
export class HomePage {

  constructor(public navCtrl: NavController, public platform: Platform) {
      // load 끝나면 초기화 시작
      platform.ready().then(() => this.tryAceSDK())
  }

  tryAceSDK() {
        // 초기화
        AceSDK.init('YOUR_ACECOUNTER_SID', true, this.aceInitSucceedCallback(this), function (result) {
            alert(JSON.stringify(result, undefined, 2));
        });
    }

    // init 성공 callback
    aceInitSucceedCallback(outerThis: HomePage): {(parameter): void} {
        return function (parameter) {
            console.log('in aceInitSucceedCallback::parameter: ' + parameter);
            // init에 첫번째 파라미터로 전달한 'YOUR_ACECOUNTER_SID'가 잘 전달 됐는지 확인
            outerThis.getServiceId();
        }
    }

    // getServiceId() 성공 callback
    aceGetServiceIdSucceedCallback(outerThis: HomePage): {(parameter): void} {
        return function (parameter) {
            console.log('in aceGetServiceIdSucceedCallback::parameter: ' + parameter);
            // 페이지 뷰 전달을 위해 SDK로부터 parameter 요청
            outerThis.getPvParameter();
        }
    }

    // getPvParameter() 성공 callback
    aceGetPvParameterSucceedCallback(outerThis: HomePage): {(parameter): void} {
        return function (parameter) {
            console.log('in aceGetPvParameterSucceedCallback::parameter: ' + parameter);
            // 필요할 경우 파라미터 수정
            // TODO

            // 파라미터를 URL 포맷의 문자열로 페이지 뷰로 전달
            outerThis.sendPv(parameter);
        }
    }

    getServiceId() {
        AceSDK.getServiceId(this.aceGetServiceIdSucceedCallback(this), function (result) {
            alert(JSON.stringify(result, undefined, 2));
        });
    }

    getPvParameter() {
        AceSDK.getPVParameter('/cordova-test', this.aceGetPvParameterSucceedCallback(this), function (result) {
            alert(JSON.stringify(result, undefined, 2));
        });
    }

    sendPv(parameter) {
        AceSDK.pv(parameter, function (result) {
            alert(JSON.stringify(result, undefined, 2));
        }, function (result) {
            alert(JSON.stringify(result, undefined, 2));
        });
    }

}
```

## ACE 웹스크립트 적용하기
* Ace 웹 스크립트가 필요할 경우 적용
* Ace 웹 스크립트와 연동하는 경우 Ace 웹스크립트 가이드를 참고하세요
```html
<script type="text/javascript">
var AceTM=function(){this._queue=[];}
AceTM.prototype={PV:function(){this.invoke("PV",arguments);},SNS:function(){this.invoke("SNS",arguments);},referPV:function(){this.invoke("referPV",arguments);},Data:function(){this.invoke("Data",arguments);},CustomerClick:function(){this.invoke("CustomerClick",arguments);},oBannerClick:function(){this.invoke("oBannerClick",arguments);},oBannerView:function(){this.invoke("oBannerView",arguments);},invoke:function(func,args){this._queue.push(function(target){target[func].apply(target,args);});},force:function(){if(this._queue.length>0&&_AceTM){this._queue.reduce(function(target,thunkFunc,index){thunkFunc(_AceTM);return index;},_AceTM);this._queue=[];};}};
var _AceTM=(function(_j,_s,_b,_o,_y){var _uf='undefined',_pmt='',_lt=location;var _ap=String(typeof(_y.appid)!=_uf?_y.appid():(isNaN(window.name))?0:window.name);var _ai=(_ap.length!=6)?(_j!=0?_j:0):_ap;if(typeof(_y.em)==_uf&&_ai!=0){var _sc=document.createElement('script');var _sm=document.getElementsByTagName('script')[0];var _cn={tid:_ai+_s,hsn:_lt.hostname,hrf:(document.referrer.split('/')[2]),dvp:(typeof(window.orientation)!=_uf?(_ap!=0?2:1):0),tgp:'',tn1:_y.uWorth,tn2:0,tn3:0,tw1:'',tw2:'',tw3:'',tw4:'',tw5:'',tw6:'',tw7:_y.pSearch};_cn.hrf=(_cn.hsn!=_cn.hrf)?_cn.hrf:'in';for(var _aix in _y){var _ns=(_y[_aix])||{};if(typeof(_ns)!='function'){_cn.tgp=String(_aix).length>=3?_aix:'';_cn.tn2=_ns.pPrice;_cn.tn3=_ns.bTotalPrice;_cn.tw1=_ns.bOrderNo;_cn.tw2=_ns.pCode;_cn.tw3=_ns.pName;_cn.tw4=_ns.pImageURl;_cn.tw5=_ns.pCategory;_cn.tw6=_ns.pLink;break;};};
_cn.rnd=(new Date().getTime());for(var _alx in _cn){var _ct=String(_cn[_alx]).substring(0,128);_pmt+=(_alx+"="+encodeURIComponent((_ct!=_uf)?_ct:'')+"&");};_y.acid=_ai;_y.atid=_cn.tid;_y.em=_cn.rnd;_sc.onload=function(){_y.force();};_sc.src=((_lt.protocol.indexOf('https')==0?_lt.protocol:'http:')+'//'+_b+'/'+_o)+'?'+_pmt+'py=0';_sm.parentNode.insertBefore(_sc,_sm);};return _y;})(0,'AX-40-A','atm.acecounter.com','ac.js',_AceTM||new AceTM());
</script>
```

## DeepLink
* 사용하고계신 deeplink plugin success callback에서 ACE 웹스크립트 API 호출

## Push 서비스
* 사용하고계신 push plugin success callback에서 ACE 웹스크립트 API 호출

## 기타
* js에서 출력되는 모든 console.log를 xcode 콘솔에서 확인하기
    * native iOS Ace SDK가 정상적으로 설치된 경우, 다음 코드를 삽입하면 Xcode 콘솔창에 javascript console.log가 표시 됩니다.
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

- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view from its nib.

    [AceTM viewDidLoadWithResponder:self autoPv:NO];
    if ([self.webView class] == [WKWebView class]) {
        NSLog(@"%s, [Line %d], success WKWebView casting", __PRETTY_FUNCTION__, __LINE__);
        WKWebView *wkWebView = (WKWebView *)self.webView;
        WKUserContentController *userContentController = wkWebView.configuration.userContentController;
        AceScriptMessageHandler *scriptHandler = [[AceScriptMessageHandler alloc] init];
        [AceTM showJSLogWithWebView:wkWebView scriptMessageHandler:scriptHandler wkUserContentController:userContentController];
    }
    else if ([self.webView class] == [UIWebView class]) {
        NSLog(@"%s, [Line %d], success UIWebView casting", __PRETTY_FUNCTION__, __LINE__);
        [AceTM showJSLogWithWebView:(UIWebView *)self.webView];
    }
    else {
        NSLog(@"%s, [Line %d], failure unknown webview class", __PRETTY_FUNCTION__, __LINE__);
    }
    [AceTM injectServiceIdWithHybridFlagAtWebView:self.webView isCordovaPlugin:YES];
}
```

* 수집할 웹 페이지
```html
<script type="text/javascript">
    window.onerror = function(message, source, lineno, colno, error) {
        var errorMessage = message + "\t(" + source + ":" + lineno + ")";
        console.error(errorMessage);
    };
</script>
```
