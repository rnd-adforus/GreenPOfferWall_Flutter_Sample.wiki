## 1.0.4
* Theme.AppCompat 오류를 수정했습니다. 추가적인 테마 설정은 필요 없습니다.
```c
E/AndroidRuntime(17535): java.lang.RuntimeException: Unable to start activity
ComponentInfo{com.example.greenpsample/
com.adforus.sdk.greenp.v3.ui.
view.activity.GreenpOfferwallActivity}:java.lang.IllegalStateException: 
You need to use a Theme.AppCompat theme (or descendant) with this activity.
```
* `GreenP SDK Android 3.5.4` 및 `GreenP SDK iOS 3.5.0` 업데이트를 적용했습니다


## 1.0.3
* 불필요한 Gradle 및 Podfile 설치를 제거했습니다.
* 이에 대한 자세한 내용은 문서를 참고하세요.
* `adforus_greenp_extension: ^1.0.0` 플러그인 지원을 추가했습니다.