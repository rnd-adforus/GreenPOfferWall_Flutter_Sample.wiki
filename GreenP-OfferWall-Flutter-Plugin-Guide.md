## 기본 요건

* Flutter SDK 3.13.1 이상
* 권장사항: Flutter SDK 3.27.1 이상
* Android: 최신 버전의 Android Studio
* iOS: 최신 버전의 Xcode와 명령어 도구 활성화

##  바로가기
1. [Android: AndroidManifest.xml 권한 설정](#chapter-1)
2. [Android: http 통신 예외처리](#chapter-2)
3. [(Optional) Android: Application ID 설정](#chapter-3)
4. [iOS: Podfile 설정](#chapter-4)
5. [iOS: 광고 추적 권한](#chapter-5)
6. [iOS: http 통신 예외처리](#chapter-6)
7. [(Optional) iOS: Application ID 설정 및 광고 최적화 설정](#chapter-7)
8. [Flutter: Plugin 사용법](#chapter-8)
9. [Flutter: UAD Adapter 사용법](#chapter-9)
10. [파라미터 콜백 설정](#chapter-10)


## 1. Android: AndroidManifest.xml 권한 설정 <a id="chapter-1"></a>
개인 식별과 리워드 적립을 위해 아래의 권한이 필요합니다. 권한 설정이 되지 않는 경우 SDK를 사용할 수 없습니다.

```xml
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>  
<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
<!-- CS 첨부파일 등록을 위해 외부 파일 접근권한이 필요합니다. api level에 따라 선택해서 선언해주세요. --> <!-- targetSdk 32 이하 --> 
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/> 
```

## 2. Android: HTTP 트래픽 설정 <a id="chapter-2"></a>
그린피 SDK 에서는 HTTPS 를 사용하고 있지 않습니다. 따라서 SDK의 AndroidManifest.xml 을 통해 아래의 내용을 포함하고 있습니다.
(그린피에서는 많은 광고사를 실시간으로 연동하고 있어 여러 도메인이 추가/삭제 될 수 있습니다. 가급적 모든 HTTP 트래픽의 허용을 권장드립니다.)

```xml
<application 
	... 
	android:usesCleartextTraffic="true"> 
	... 
<application/>
```

앱의 보안을 위해 HTTP 프로토콜을 허용하지 않고자 하시는 경우 usesCleartextTraffic 을 false 로 변경 후 network_security_config.xml 에 아래의 도메인을 예외사항으로 추가해주세요.
(허용이 필요한 도메인의 목록은 예고없이 추가/삭제 될 수 있습니다.)

[network_security_config.xml]
```xml
<domain includeSubdomains="true">greenp.kr</domain> 
<domain includeSubdomains="true">decaffeine.net</domain> 
<domain includeSubdomains="true">adboost.co.kr</domain>
```

***

## 3. (Optional) Android: Application ID 설정 <a id="chapter-3"></a>

<details><br>
<summary><b>더보기</summary>
오퍼월 UI 내에 Admob 광고는 Admob Mediation Adapter SDK 중 일부를 포함합니다.
Admob 광고 게시를 위해 프로젝트의 `dependencies` 내에 `adforus_uad_adapter` 를 작성해주세요.

* `adforus_uad_adapter` 버전:  [최신 버전 알아보기](https://pub.dev/packages/adforus_uad_adapter) 

```
dependencies:
  adforus_uad_adapter: ^x.y.z #최신 버전알아보기

```

Google Offerwall SDK를 사용하여 AdMob 광고를 표시하려면, AndroidManifest.xml에 AdMob Application ID를 추가해야 합니다, 이 설정을 하지 않으면 앱이 실행되지 않습니다. 
Application Id를 입력하세요. (앱별 Application ID를 Adforus 운영팀에 문의해주세요.)

```xml
<manifest>
    <application>

        <meta-data
            android:name="com.google.android.gms.ads.APPLICATION_ID"
            android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"/>

    <application>
<manifest>

```

<br>
</details>

## 4. iOS: Podfile 설정 <a id="chapter-4"></a>

BUILD_LIBRARY_FOR_DISTRIBUTION 설정을 post_install do |installer|에 적용하고, 값을 YES로 설정해야 합니다. 이 설정이 올바르게 되어 있지 않으면 iOS 앱이 시작할 때 크래시가 발생합니다

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['BUILD_LIBRARY_FOR_DISTRIBUTION'] = 'YES'
    end
  end
end

```

## 5. iOS: 광고 추적 권한 <a id="chapter-5"></a>

* iOS 14 이상에서는 NSUserTrackingUsageDescription 키가 앱의 Info.plist 파일에 반드시 포함되어야 합니다. 이 키는 앱이 사용자의 트래킹 데이터를 수집하거나 추적하려는 목적을 사용자에게 명확히 설명하는 데 필요합니다. 만약 이 항목이 Info.plist 파일에 없다면, 앱은 앱 스토어에 제출될 때 거부될 수 있습니다.
```xml

<key>NSUserTrackingUsageDescription</key>
<string>개인 맞춤 광고를 제공하기 위해 귀하의 활동을 추적하려고 합니다. 이를 허용하시겠습니까?</string>

```

* `<key>NSUserTrackingUsageDescription</key>` : 변경하지 않고 그대로 사용해야 하는 고정된 키입니다.
* `<string>개인 맞춤 광고를 제공하기 위해 귀하의 활동을 추적하려고 합니다. 이를 허용하시겠습니까?</string>` : 사용자에게 표시될 대화 상자 메시지.

### ⚠️ 주위사항
* 메시지는 명확하고 의미 있게 작성해야 함.
* Apple은 적절한 설명이 없으면 앱을 거부할 수 있음

***

## 6. iOS: http 통신 예외처리 <a id="chapter-6"></a>

이 코드는 iOS의 App Transport Security (ATS) 설정을 수정하여, 특정 도메인(greenp.kr)에 대해 HTTP 통신을 허용하는 예외처리입니다. 기본적으로 ATS는 HTTPS만 허용하지만, 이 설정을 통해 HTTP 연결을 허용할 수 있습니다. 보안상 주의가 필요하며, 특정 도메인에만 예외를 적용합니다.

```xml
<key>NSAppTransportSecurity</key>
<dict>
	<key>NSAllowsArbitraryLoads</key>
	<true/>
	<key>NSExceptionDomains</key>
	<dict>
		<key>greenp.kr</key>
		<dict/>
	</dict>
</dict>
```

## 7. (Optional) iOS: Application ID 설정 및 광고 최적화 설정 <a id="chapter-7"></a>

<details><br>
<summary><b>더보기</summary>
오퍼월 UI 내에 Admob 광고는 Admob Mediation Adapter SDK 중 일부를 포함합니다.
Admob 광고 게시를 위해 프로젝트의 `dependencies` 내에 `adforus_uad_adapter` 를 작성해주세요.

* `adforus_uad_adapter` 버전:  [최신 버전 알아보기](https://pub.dev/packages/adforus_uad_adapter) 

```
dependencies:
  adforus_uad_adapter: ^x.y.z #최신 버전알아보기

```

GADApplicationIdentifier키 값에 Application Id를 입력하세요. (앱별 Application ID를 Adforus 운영팀에 문의해주세요.)

```xml
<key>GADApplicationIdentifier</key>  
<string>ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy</string>  
```

### 광고 최적화를 위해 광고 추적 예외 설정에 필요한 값을 추가합니다. 아래 스니펫을 Info.plist에 포함하여 주세요.
<details><br>
<summary><b>작성예시</summary>

```xml
<key>SKAdNetworkItems</key>
<array>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>cstr6suwn9.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4fzdc2evr5.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4pfyvq9l8r.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>2fnua5tdw4.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ydx93a7ass.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>5a6flpkh64.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>p78axxw29g.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>v72qych5uu.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ludvb6z3bs.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>cp8zw746q7.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>3sh42y64q3.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>c6k4g5qg8m.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>s39g8k73mm.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>3qy4746246.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>f38h382jlk.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>hs6bdukanm.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
	<string>v4nxqhlyqp.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>wzmmz9fp6w.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>yclnxrl5pm.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>t38b2kh725.skadnetwork</string>
  </dict>
  <dict>
	<key>SKAdNetworkIdentifier</key>
	<string>7ug5zh24hu.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>gta9lk7p23.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>vutu7akeur.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>y5ghdn5j9k.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>n6fk4nfna4.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>v9wttpbfk9.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>n38lu8286q.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>47vhws6wlr.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>kbd757ywx3.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>9t245vhmpl.skadnetwork</string>
  </dict>
  <dict>
	<key>SKAdNetworkIdentifier</key>
	<string>eh6m2bh4zr.skadnetwork</string>
  </dict>
  <dict>
	<key>SKAdNetworkIdentifier</key>
	<string>a2p9lx4jpn.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>22mmun2rn5.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4468km3ulz.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>2u9pt9hc89.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>8s468mfl3y.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>klf5c3l5u5.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ppxm28t8ap.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ecpz2srf59.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>uw77j35x4d.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>pwa73g5rt2.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
	 <string>mlmmfzh3r3.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>578prtvx9j.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4dzt52r2t5.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>e5fvkxwrpn.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>8c4e2ghe7u.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>zq492l623r.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>3rd42ekr43.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>3qcr597p9d.skadnetwork</string>
  </dict>
</array>
```
<br>
</details>
<br>
</details>

***

## 8. Flutter: Plugin 사용법 <a id="chapter-8"></a>

`pubspec.yaml`에 플러그인 추가하기

```
dependencies:
  adforus_greenp_plugin: ^1.0.4

```

### Plugin 초기화 

```dart

import 'package:greenp_plugin/greenp_plugin.dart

GreenpSdkManager greenpSdkManager = GreenpSdkManager();

```
* `import 'package:greenp_plugin/greenp_plugin.dart';` 이 코드는 플러그인을 임포트하는 줄입니다. 
* `GreenpSdkManager greenpSdkManager = GreenpSdkManager();` 를 초기화하여 SDK를 설정합니다
* `greenpSdkManager.initGreenpSDK` Plugin 초기화 함수 실행합니다

```dart

greenpSdkManager.initGreenpSDK(
      appCode: Platform.isIOS ? GREENP_IOS_APP_CODE : GREENP_AOS_APP_CODE,
      userId: USER_ID,
      onFailed: (error) {
        print("Initialize Error $error");
      },
    );
```

### greenpSdkManager.initGreenpSDK 함수 필수 값

* `appCode` `GREENP_IOS_APP_CODE` 또는 `GREENP_AOS_APP_CODE` 
* `userId` `USER_ID` 사용자 아이디 값입니다
* `onFailed`는 플러그인 초기화 실패 시 실행되는 함수입니다. 오류 메시지를 확인하기 위해 값을 반환합니다

※ 유저 구분값 생성 규칙
1. 각각의 유저별 고유한 값을 이용해야 합니다.
2. 개인정보 및 ADID는 사용할 수 없습니다. ( 암호화 후 사용 가능 )
3. 한글, 특수문자, 공백은 반드시 URL 인코딩 후 사용하셔야 합니다.

### 오퍼월 이동하기

```dart

greenpSdkManager.navigateToOfferWall();

```

* 플러그인 초기화에 성공하면 오퍼월 페이지로 이동할 수 있습니다. 실패한 경우 이동이 불가능합니다.
* 오퍼월로 이동되지 않는 경우, 플러그인이 정상적으로 초기화되었는지 확인하는 것이 중요합니다.
* 오퍼월 이동하는 함수입니다 `greenpSdkManager.navigateToOfferWall();`

***

## 9. Flutter: UAD Adapter 사용법 <a id="chapter-9"></a>
Google Admob 오퍼월 사용하기에 필수 플러긴 추가하기

```
dependencies:
  adforus_uad_adapter: ^1.0.1

```

***

## 10. 파라미터 콜백 설정 <a id="chapter-10"></a>
> 광고 참여가 정상적으로 완료된 경우, 매체사에서 등록 하신 콜백 URL로 암호화키를 전송해 드립니다.
> <pre><b>CallBack url : 매체사 URL</b></pre>
> <pre><b>Method : GET or POST (기본은 GET 방식이나 요청시 POST 방식으로도 가능합니다.</b></pre>
|Ad Parameter|Type|설명|
|----------------|-------------------------------|-----------------------------|
|ads_idx   |`int`    |광고키             |
|ads_name  |`string` |갬페인 타이틀        |
|rwd_cost  |`int`    |매체사에 지급되는 단가 |
|app_uid   |`string` |매체사에 보낸 유저 구분 값 (UserID) |
|gp_key    |`int`    |전환 건에 대한 유니크 값 |
|etc       |`int`    |referrer 값. 매체용 추가 정보(매체 uniq 클릭값 등) etc 대신 원하는 파라미터로 변경가능 |
