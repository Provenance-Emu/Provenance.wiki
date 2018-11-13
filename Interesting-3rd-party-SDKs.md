# Interesting 3rd Party Frameworks

## Cloud Database syncing

### Realm Cloud

https://cloud.realm.io/login
Can also be self hosted
https://github.com/realm/realm-object-server
https://docs.realm.io/platform/self-hosted/installation

### IceCream

Sync Realm Database with CloudKit
https://github.com/caiyue1993/IceCream

### SyncKit

SyncKit automates the process of synchronizing Core Data or Realm models using CloudKit.
https://github.com/mentrena/SyncKit

----

## Others

### VirtualGameController

https://github.com/robreuss/VirtualGameController

### File Browser

https://github.com/marmelroy/FileBrowser

## P2P Networking

### Merhaba

Bonjour networking for discovery and connection between iOS, macOS and tvOS devices.
https://github.com/abdullahselek/Merhaba

### sReto

P2P Framework for realtime collaboration in Swift
https://github.com/ls1intum/sReto
http://www1.in.tum.de

```swift
// 1. Create the modules for the communication mechanisms to be used
let wlanModule = WlanModule(type: "ExampleType", dispatchQueue: DispatchQueue.main)
let bluetoothModule = BluetoothModule(type: "ExampleType", dispatchQueue: DispatchQueue.main)
let remoteModule = RemoteP2PModule(baseUrl: NSURL(string: "http://www.example.com")!, dispatchQueue: DispatchQueue.main)
// 2. Create a LocalPeer and pass an array of modules
let localPeer = LocalPeer(modules: [wlanModule], dispatchQueue: DispatchQueue.main)
// 3. Start the LocalPeer
localPeer.start(
  onPeerDiscovered: { peer in 
    print("Discovered peer: \(peer)") 
  },
  onPeerRemoved: { peer in 
    print("Removed peer: \(peer)") 
  },
  onIncomingConnection: { peer, connection in 
    print("Received incoming connection: \(connection) from peer: \(peer)") 
  },
  displayName: "MyLocalPeer"
)
```

## Caching / Networking

### KingFisher

A lightweight, pure-Swift library for downloading and caching images from the web.
https://github.com/onevcat/Kingfisher

```swift
let url = URL(string: "url_of_your_image")
imageView.kf.setImage(with: url)
```

### Moya

Network abstraction layer written in Swift
https://moya.github.io

```swift
provider = MoyaProvider<GitHub>()
provider.request(.zen) { result in
    switch result {
    case let .success(moyaResponse):
        let data = moyaResponse.data
        let statusCode = moyaResponse.statusCode
        // do something with the response data or statusCode
    case let .failure(error):
        // this means there was a network failure - either the request
        // wasn't sent (connectivity), or no response was received (server
        // timed out).  If the server responds with a 4xx or 5xx error, that
        // will be sent as a ".success"-ful response.
    }
}

// Reactive Extensions
provider = MoyaProvider<GitHub>()
provider.reactive.request(.userProfile("ashfurrow")).start { event in
    switch event {
    case let .value(response):
        image = UIImage(data: response.data)
    case let .failed(error):
        print(error)
    default:
        break
    }
}

provider = MoyaProvider<GitHub>()
provider.rx.request(.userProfile("ashfurrow")).subscribe { event in
    switch event {
    case let .success(response):
        image = UIImage(data: response.data)
    case let .error(error):
        print(error)
    }
}
```

### Alamofire

Elegant HTTP Networking in Swift
https://github.com/Alamofire/Alamofire

## Utilities

### Disk

https://github.com/saoudrizwan/Disk
Delightful framework for iOS to easily persist structs, images, and data

### FireBase

Analytics, Push, storage...
https://firebase.google.com/docs/ios/setup

### FileKit

Simple and expressive file management in Swift
https://github.com/nvzqz/FileKit

```swift
let home = Path("~")
let drive: Path = "/Volumes/Macintosh HD"
let file:  Path = "~/Desktop/file\(1)"

try Path(".gitignore").createFile()

// You can find all paths with the ".txt" extension five folders deep into the Desktop with:
let textFiles = Path.userDesktop.find(searchDepth: 5) { path in
    path.pathExtension == "txt"
}

// Iterating Through Paths

for download in Path.userDownloads {
    print("Downloaded file: \(download)")
}
```

### SwiftyUserDefaults

Modern Swift API for NSUserDefaults
https://github.com/radex/SwiftyUserDefaults

```swift
extension DefaultsKeys {
    static let username = DefaultsKey<String?>("username")
    static let launchCount = DefaultsKey<Int>("launchCount")
}

// Get and set user defaults easily
let username = Defaults[.username]
Defaults[.hotkeyEnabled] = true

// Modify value types in place
Defaults[.launchCount] += 1
Defaults[.volume] -= 0.1
Defaults[.strings] += "… can easily be extended!"

// Use and modify typed arrays
Defaults[.libraries].append("SwiftyUserDefaults")
Defaults[.libraries][0] += " 2.0"

// Easily work with custom serialized types
Defaults[.color] = NSColor.white
Defaults[.color]?.whiteComponent // => 1.0

// ENUMS!
enum MyEnum: String {
    case A, B, C
}

extension UserDefaults {
    subscript(key: DefaultsKey<MyEnum?>) -> MyEnum? {
        get { return unarchive(key) }
        set { archive(key, newValue) }
    }
}
```

### GDPerformanceView-Swift

Show CPU/Memory stats
https://github.com/dani-gavrilov/GDPerformanceView-Swift
![Alt text](https://github.com/dani-gavrilov/GDPerformanceView-Swift/blob/master/performance_view.PNG?raw=true "Example PNG")

### DeviceKit

DeviceKit is a value-type replacement of UIDevice.
https://github.com/dennisweissmann/DeviceKit

```swift
let groupOfAllowedDevices: [Device] = [.iPhone6, .iPhone6Plus, .iPhone6s, .iPhone6sPlus, .simulator(.iPhone6), .simulator(.iPhone6Plus), .simulator(.iPhone6s), .simulator(.iPhone6sPlus)]
let device = Device()

if device.isOneOf(groupOfAllowedDevices) {
  // Do your action
}

// Battery
if device.batteryLevel >= 50 {
  install_iOS()
} else {
  showError()
}

// Screen brightness
if device.screenBrightness > 50 {
  print("Take care of your eyes!")
}

// Multi-device matching
let groupOfAllowedDevices: [Device] = [.iPhone6, .iPhone6Plus, .iPhone6s, .iPhone6sPlus, .simulator(.iPhone6), .simulator(.iPhone6Plus), .simulator(.iPhone6s), .simulator(.iPhone6sPlus)]
let device = Device()

if device.isOneOf(groupOfAllowedDevices) {
  // Do your action
}
```

## Coding Patterns

### RxSwift

Reactive Programming in Swift
https://github.com/ReactiveX/RxSwift

```swift
let searchResults = searchBar.rx.text.orEmpty
    .throttle(0.3, scheduler: MainScheduler.instance)
    .distinctUntilChanged()
    .flatMapLatest { query -> Observable<[Repository]> in
        if query.isEmpty {
            return .just([])
        }
        return searchGitHub(query)
            .catchErrorJustReturn([])
    }
    .observeOn(MainScheduler.instance)
```

### PromisesKit

https://github.com/mxcl/PromiseKit/blob/master/Documentation/CommonPatterns.md
ex:

```swift
firstly {
    fetch()
}.then {
    map($0)
}.then {
    set($0)
    return animate()
}.ensure {
    cleanup()
}.catch {
    handle(error: $0)
}
```

```swift
class MyRestAPI {
    func avatar() -> Promise<UIImage> {
        let bgq = DispatchQueue.global(qos: .userInitiated)

        return firstly {
            user()
        }.then(on: bgq) { user in
            URLSession.shared.dataTask(.promise, with: user.imageUrl)
        }.compactMap(on: bgq) {
            UIImage(data: $0)
        }
    }
}
```

-----

## UI

### SkeletonView

An elegant way to show users that something is happening and also prepare them to which contents he is waiting
https://github.com/Juanpe/SkeletonView
<img src="https://github.com/Juanpe/SkeletonView/raw/master/Assets/gradient_animated.gif">

### DropdownTitleView

A UINavigationItem.titleView compatible UIControl with a title, subtitle, and dropdown.
https://github.com/GitHawkApp/DropdownTitleView
<img src="https://github.com/GitHawkApp/DropdownTitleView/raw/master/readme.png">

### FloatingPanel

A clean and easy-to-use floating panel UI component for iOS
https://github.com/SCENEE/FloatingPanel
<span><img src="https://github.com/SCENEE/FloatingPanel/raw/master/assets/maps.gif">
<img src="https://github.com/SCENEE/FloatingPanel/raw/master/assets/stocks.gif"></span>

### Fluky

🎲 Loading based on random icons
https://github.com/pedrommcarrasco/Fluky
<img src="https://github.com/pedrommcarrasco/Fluky/raw/master/Design/box.gif?raw=true">

### MGSwipeTableCell

An easy to use UITableViewCell subclass that allows to display swippable buttons with a variety of transitions.
https://github.com/MortimerGoro/MGSwipeTableCell
<img src="https://raw.githubusercontent.com/MortimerGoro/MGSwipeTableCell/master/readme-assets/border.gif">

### SwipyCell

Easy to use UITableViewCell implementing swiping to trigger actions (known from the Mailbox App)
https://github.com/moritzsternemann/SwipyCell
<img src="https://raw.githubusercontent.com/moritzsternemann/SwipyCell/master/github-assets/swipycell-switch.gif?raw=true">

### DropDown

A Material Design drop down for iOS
https://github.com/AssistoLab/DropDown
<img src="https://github.com/AssistoLab/DropDown/raw/master/Screenshots/2.png">

### Layout

XML replacement for storyboards with live editing / viewing
https://github.com/schibsted/layout

### Natalie

Natalie generates Swift code based on storyboard files to make work with Storyboards and segues easier. Generated file reduce usage of Strings as identifiers for Segues or Storyboards.
https://github.com/krzyzanowskim/Natalie

### SwiftUI

High performance and lightweight UIView, UIImage, UIImageView, UIlabel, UIButton, Promise and more.
https://github.com/haoking/SwiftyUI

### VSAlert

An drop-in replacement for UIAlertController with more power and better looks. https://www.vsalert.io
https://github.com/vsanthanam/VSAlert

### PMAlertController

PMAlertController is a great and customizable substitute to UIAlertController
https://github.com/pmusolino/PMAlertController
<img src="https://raw.githubusercontent.com/pmusolino/PMAlertController/master/preview_pmalertacontroller.png">

### SCLAlertView-Swift

Beautiful animated Alert View. Written in Swift
https://github.com/vikmeup/SCLAlertView-Swift?utm_source=mybridge&utm_medium=blog&utm_campaign=read_more
<img src="https://raw.githubusercontent.com/vikmeup/SCPopUpView/master/editScreenshot.png">

### SwiftMessages

A very flexible message bar for iOS written in Swift.
https://github.com/SwiftKickMobile/SwiftMessages
<img src="https://github.com/SwiftKickMobile/SwiftMessages/raw/master/Demo/demo.png">

### XLActionController

Fully customizable and extensible action sheet controller written in Swift
https://github.com/xmartlabs/XLActionController
<img src="https://github.com/xmartlabs/XLActionController/raw/master/Media/demo_spotify.gif"><img src="https://github.com/xmartlabs/XLActionController/raw/master/Media/demo_tweetbot.gif">

### Persei

Animated top menu for UITableView / UICollectionView / UIScrollView written in Swift https://yalantis.com/?utm_source=github
<img src="https://github.com/Yalantis/Persei/raw/master/Assets/animation.gif">

### TextFieldEffects

Custom UITextFields effects inspired by Codrops, built using Swift
https://github.com/raulriera/TextFieldEffects
<img src="https://github.com/raulriera/TextFieldEffects/raw/master/Screenshots/Hoshi.gif">

### GuillotineMenu

Our Guillotine Menu Transitioning Animation implemented in Swift reminds a bit of a notorious killing machine. https://yalantis.com/
https://github.com/Yalantis/GuillotineMenu
<img src="https://yalantis-com-dev-06-09.s3.amazonaws.com/uploads/ckeditor/pictures/671/activitytopmenu_vKfwzSX.gif">

### folding-cell

:octocat: 📃 FoldingCell is an expanding content cell with animation inspired by folding paper card material design. Swift UI Library by @Ramotion https://dev.ramotion.com
https://github.com/Ramotion/folding-cell
<img src="https://github.com/Ramotion/folding-cell/raw/master/Screenshots/foldingCell.gif">

### reel-search

:octocat: 🔍 RAMReel is a UI controller that allows you to choose options from a list. Swift UI library made by @Ramotion https://dev.ramotion.com
https://github.com/Ramotion/reel-search
<img src="https://github.com/Ramotion/reel-search/raw/master/reel-search.gif">

### Natatlie

Natalie - Storyboard Code Generator (for Swift) http://blog.krzyzanowskim.com/2015/04…
https://github.com/krzyzanowskim/Natalie

### Presentr

Swift wrapper for custom ViewController presentations on iOS
https://github.com/IcaliaLabs/Presentr
<img src="https://camo.githubusercontent.com/2f9bc3bafa1c165466708edf23730a80af98918b/687474703a2f2f64616e69656c6f7a616e6f2e636f6d2f50726573656e74722f476966732f506f707570536c6f772e676966">

### layout

A declarative UI framework for iOS
https://github.com/schibsted/layout
<img src="https://github.com/schibsted/layout/raw/master/Layout.gif?raw=true">

### BubbleTransition

A custom modal transition that presents and dismiss a controller with an expanding bubble effect.
https://github.com/andreamazz/BubbleTransition
<img src="https://raw.githubusercontent.com/andreamazz/BubbleTransition/master/assets/screenshot.gif">

### navigation-stack

:octocat: NavigationStack is a stack-modeled UI navigation controller. Swift UI library made by @Ramotion https://dev.ramotion.com
https://github.com/Ramotion/navigation-stack
<img src="https://github.com/Ramotion/navigation-stack/raw/master/navigation-stack.gif">

### Hero

Elegant transition library for iOS & tvOS
https://github.com/lkzhao/Hero
<img src="https://cdn.rawgit.com/lkzhao/Hero/ebb3f2c/Resources/defaultAnimations.svg"/>
<img src="https://cdn.rawgit.com/lkzhao/Hero/ebb3f2c/Resources/defaultAnimations2.svg"/>

### ViewAnimator

ViewAnimator brings your UI to life with just one line
https://github.com/marcosgriselli/ViewAnimator
<img src="https://camo.githubusercontent.com/4688fdf7ebe5fa122aed346587b4322ad7c2dd43/68747470733a2f2f63646e2e6472696262626c652e636f6d2f75736572732f3730323738392f73637265656e73686f74732f333831363038372f707265766965772d6d657373616b692e676966">

### Spring

A library to simplify iOS animations in Swift. http://designcode.io
<img src="https://camo.githubusercontent.com/301f360304b089f40989a870ff3c04572054e288/687474703a2f2f636c2e6c792f696d6167652f316e3145326a3357337932342f737072696e6773637265656e2e6a7067">

### SearchTextField

UITextField subclass with autocompletion suggestions list<br/>
https://github.com/apasccon/SearchTextField<br/>
<img src="https://raw.githubusercontent.com/apasccon/SearchTextField/master/Example/SearchTextField/SearchTextField_Demo.gif"  width="40%" height="40%">

### Panels

https://github.com/antoniocasero/Panels<br/>
<img src="https://github.com/antoniocasero/Panels/blob/master/Resources/Demo1.gif" width="40%" height="40%">
<img src="https://github.com/antoniocasero/Panels/blob/master/Resources/Demo2.gif" width="40%" height="40%">
<img src="https://github.com/antoniocasero/Panels/blob/master/Resources/Demo3.gif" width="40%" height="40%">

## Streaming

### Live

https://github.com/ltebean/Live
<img src="https://cloud.githubusercontent.com/assets/1646564/16943747/de7a0c36-4dcf-11e6-913f-103301ef8fda.png">

## Bluetooth

### RxBluetoothKit

https://github.com/polidea/RxBluetoothKit

### SwiftyBluetooth

https://github.com/jordanebelanger/SwiftyBluetooth

### BlueCap

https://github.com/troystribling/BlueCap

### BlueJay

https://github.com/steamclock/bluejay

### BluetoothKit

https://github.com/rhummelmose/BluetoothKit

## List of other projects

https://getawesomeness.herokuapp.com/get/swift

## GitHub Templates

https://github.com/devspace/awesome-github-templates
https://github.com/angular-translate/angular-translate/blob/master/.github/PULL_REQUEST_TEMPLATE.md
https://github.com/appium/appium/blob/master/.github/PULL_REQUEST_TEMPLATE.md
https://github.com/ionic-team/ionic/blob/master/.github/PULL_REQUEST_TEMPLATE.md
https://github.com/go-sql-driver/mysql/blob/master/.github/PULL_REQUEST_TEMPLATE.md
https://github.com/theos/theos/blob/master/.github/PULL_REQUEST_TEMPLATE.md