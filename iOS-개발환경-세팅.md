
## 0. Xcode 환경

|Tool|Version|
|------|---|
|Mac OS|MacOS BigSur Version 11.4|
|Xcode|Version 12.5.1|

---

## 1. App 프로젝트 생성

**1) Xcode 에서 새 프로젝트 만들기를 선택합니다. (iOS → App)**

<img width="1512" alt="1" src="https://user-images.githubusercontent.com/53016167/125618821-330b22ce-c3b0-4ac5-9a11-51569c8c561e.png">

**2) 다음과 같이 프로젝트의 옵션을 설정 해줍니다.**

Product Name = "saver-ios"

Organiziation Identifier = "saver.42seoul.io"

Interface = "Storyboard"

Life cycle = "UIKit App Delegate"

Language = "Swift"

<img width="1512" alt="2" src="https://user-images.githubusercontent.com/53016167/125619009-45432503-d694-45f2-a6f3-679a49619bf0.png">

**3) WebKit 사용을 위한 세팅**

saver-ios 프로젝트 설정 → Build Phases → Link Binary With Libraries 항목에서

WebKit.framework 를 추가해줍니다.

<img width="1512" alt="3" src="https://user-images.githubusercontent.com/53016167/125619106-070d46d2-7da0-4952-a9fa-c8e987bd540f.png">

**4) http 통신 허용**

info.plist 파일에서 App Transport Security Settings 항목을 추가하고, 해당 항목 안에 Allow Arbitrary Loads 항목을 추가한 후 Value 를 YES 로 설정합니다.

<img width="1512" alt="4" src="https://user-images.githubusercontent.com/53016167/125619222-9d4d3fe0-e6d6-413f-bccb-e807bcc1a5a8.png">

---

## 2. 프로젝트에 Firebase 추가

**1) Firebase console에서 새 프로젝트를 추가합니다. (국가 - 대한민국)**

<img width="1681" alt="5" src="https://user-images.githubusercontent.com/53016167/125619309-6608fac3-e5eb-46e0-b1b5-442673b2b28b.png">

**2) iOS 앱에 Firebase 추가 버튼을 눌러서 절차를 진행한다.**

<img width="1681" alt="6" src="https://user-images.githubusercontent.com/53016167/125619360-af9a4165-5127-42ed-af04-57cb5124714b.png">

**3) GoogleService-info.plist는 Saver-ios 파일 안에 저장하고 pod 을 생성합니다.**

(cocoa pods가 없는 경우 → `brew install cocoapods`)

iterm을 켜서 `saver-ios.xcodeproj` 파일이 있는 'saver-ios' 디렉토리에서 `pod init` 을 수행하고,

만들어진 `podfile`에 다음 코드를 추가합니다.

```swift
# add the Firebase pod for Google Analytics
pod 'Firebase/Analytics'
# or pod ‘Firebase/AnalyticsWithoutAdIdSupport’
# for Analytics without IDFA collection capability

# add pods for any other desired Firebase products
# https://firebase.google.com/docs/ios/setup#available-pods
```

그 후 `pod install` 명령을 실행하면 설치 완료

<img width="984" alt="7" src="https://user-images.githubusercontent.com/53016167/125625250-579cd7c3-da85-4730-946f-9d6ae907ec5f.png">


---



**<pod install 유의사항>**

pod install 시 CocooaPods 1.10.0 이상의 버전을 요구함으로
이전 `brew install cocoapods` 작업 수행 시 버전에 유의해야합니다.

혹 실수로 낮은 버전을 받았을 시에는 아래 명령어로 버전을 확인하고

`pod --version`


아래 명령어로 업데이트 시켜주고

`sudo gem install cocoapods -v 1.10.1`

`pod install` 재시도합니다.



---




개발은 `saver-ios.xcworkspace` 에서 진행한다.

<img width="1053" alt="8" src="https://user-images.githubusercontent.com/53016167/125625340-aab773bd-8047-4298-8dfe-f7212463b636.png">

**4) 초기화 코드 추가**

`AppDelegate.swift` 파일의 class 안에 다음의 코드를 추가한다. 이 작업을 통해 앱을 시작할 때 Firebase에 연결된다.

```swift
import UIKit
import Firebase

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

  var window: UIWindow?

  func application(_ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions:
      [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    FirebaseApp.configure()
    return true
  }
}
```

<img width="1646" alt="9" src="https://user-images.githubusercontent.com/53016167/125625406-2cae471b-a8ed-40ca-b286-a9d06f9a711b.png">

## 3. Config 파일 추가
saver-ios/Config.xcconfig 파일을 추가한다.