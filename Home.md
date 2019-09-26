# Wayfinding Kit 

## Overview
The Mist WayfindingKit enables location-based capabilities that are afforded by the Mist Systems infrastructure and software. It provides indoor location and navigation and can be added to a mobile application powered by Mist's location technology.
 
Mist SDK provides you with the indoor bluedot experience using Mist’s 16 vBLE antenna array Access point. Using this SDK your users will know their location, be able to navigate and can be provided proximity-related notifications using Mist’s patented vBeacon technology.

This integration guide will help you create your first Mist location technology enabled iOS application. For your convenience and reference, the xCode project with the completed code can be found [here](https://github.com/mistsys/mist-wayfinding-kit-ios/tree/master/Samples). 

#### System requirements
* iOS Deployment Target: 11.0 or higher
* Development environment: xCode 10.0 or higher

#### Permissions
Using the wayfinding kit will require the application to have permission to the iOS services listed below.
* Location
* Internet
* Bluetooth
```
 <key>NSAppTransportSecurity</key>
      <dict>
      <key>NSAllowsArbitraryLoads</key>
           <true/>
      </dict>
 <key>NSBluetoothPeripheralUsageDescription</key>
 <string>(Insert description)</string>
 <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
 <string>(Insert description)</string>
```
Related Links:
* Apple Human Interface Guidelines: [Requesting Permission](https://developer.apple.com/design/human-interface-guidelines/ios/app-architecture/requesting-permission/)
* [Location Services](https://developer.apple.com/documentation/corelocation/choosing_the_authorization_level_for_location_services/requesting_always_authorization?language=objc)
* [Bluetooth](https://developer.apple.com/documentation/corebluetooth)

#### Map Supported
The wayfinding kit supports two map types.

* Jibestream Map
* Mist Map

Related Link:  [Jibestream](https://www.jibestream.com/)

#### In Action
Here is a screenshot of navigation in action using Mist Wayfinding Kit.

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/jmap_touch_nav.PNG" width="50%" height="50%">

<br/>
<br/>

### INTEGRATION
#### Required frameworks
* iOS MistSDK
* Mist Wayfinding Kit
* JMap iOS SDK
    
#### Adding required frameworks
* iOS MistSDK:
  * Download the iOS MistSDK [here](https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Frameworks/MistSDK.framework.zip) 
  * Add to the xCode project (more details below)
 

* Mist Wayfinding Kit:
  * Download the Mist Wayfinding Kit  [here](https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Frameworks/MSTWayfindingKit.framework.zip)

* JMap iOS SDK: Add following pod dependency in your podfile.

```swift  
pod 'JMapiOSSDK', :git => 'https://github.com/Jibestream/JMap-iOS-SDK-Pod.git' 
```
#### Steps to create a Mist location enabled iOS application

* Create a Single View App project in Xcode.
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/create_app_1.PNG" width="50%" height="50%">

<br/>
<br/>

* Enter Product name, Organization name and Identifier
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/create_app_2.PNG" width="50%" height="50%">

<br/>
<br/>

* Select your project in the project navigator, then go to PROJECT -> `Name of your project` -> Build Settings (tab) -> Build Options -> Enable Bitcode and set it to **`NO`**

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/bitcode_no.PNG" width="50%" height="50%">

<br/>
<br/>

* Drag and Drop the **`Mist Core SDK`** and **`Mist Wayfinding Kit`**  frameworks in xCode project and select **`Copy items if needed`**( the framework can be found [here](https://github.com/mistsys/mist-wayfinding-kit-ios/tree/master/Frameworks), extract the zip and get .framework before using it in your project)
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/framework_drop.PNG" width="50%" height="50%">

<br/>
<br/>

* Here is how the project navigator should look like after the frameworks are added.
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/project_structure.PNG" width="50%" height="50%">

<br/>
<br/>

* Select your project in the project navigator, then go to TARGETS -> `Name of your project` -> `General (Tab)` ->  `Embedded Binaries`

* click + to add the required frameworks

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/embeded.PNG" width="50%" height="50%">

<br/>
<br/>

* Select both **`MistSDK.framework`** and **`MSTWayfindingKit.framework`** and select Add.    
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/embeded_lib_add.PNG" width="50%" height="50%">

<br/>
<br/>

* Close the Xcode project
* Open a terminal and go to the project’s directory

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/terminal_directory.PNG" width="50%" height="50%">

<br/>
<br/>

* Do **`pod init`**. Make sure you have installed cocoapod in your system. You can follow this [link](https://guides.cocoapods.org/using/getting-started.html#getting-started) to install cocoapod. 

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/pod_init.PNG" width="50%" height="50%">

<br/>
<br/>

* After **`pod init`**, you will see a **`podfile`** in your project directory
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/podfile_directory.PNG" width="50%" height="50%">

<br/>
<br/>

* Open the podfile and add JMap dependency 

```swift 
pod 'JMapiOSSDK', :git => 'https://github.com/Jibestream/JMap-iOS-SDK-Pod.git' 
```

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/podfile.PNG" width="50%" height="50%">

<br/>
<br/>

* Go to terminal and run **`pod install`**
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/pod_install.PNG" width="50%" height="50%">

<br/>
<br/>

* If `pod install` successfully gets installed you will see something like this on terminal
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/pod_install_after.PNG" width="50%" height="50%">

<br/>
<br/>

* If you see your project structure in finder, you will notice .xcworkspace is created. Use this to open our new project workspace now.
 <img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/xcworkspace.PNG" width="50%" height="50%">

<br/>
<br/>

* You will see the below structure in your Xcode when you open the project with .xcworkspace
 <img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/xcworkspace2.PNG" width="50%" height="50%">

<br/>
<br/>


* Go to the ViewController.swift of the project and add the following imports

```swift  
import MSTWayfindingKit
import MistSDK
```
<br/>


#### Steps to render Mist map
* After following the above common steps, we need to add this code, in order to render Mist map with a blue dot. (This presumes the Mist AP location infrastructure is ready and available. The map and blue dot will only render if the application `hears the Access Points BLE signals`

* You have to enter your SDK Secret token in the sample code
  * Obtain the invitation token from the Mist portal at the following path: 
**Organization** -> **Mobile SDK**
This will only successfully build and run on a device and will not work using the simulator


* Code snippet for Mist Map
```swift    
override func viewDidLoad() {
        super.viewDidLoad()
        MSTMapOrgCredentialsManager.enrollDevice(withToken: "YOUR_ORG_SECRET_TOKEN", onComplete: { (response, error) in
            if(error == nil){
                if let mapVC = MSTFloorplanPageViewController.getNewInstance() as MSTFloorplanPageViewController?{
                    self.present(mapVC, animated: false, completion: nil)
                }
            }
        })
    }
```

<br/>
<br/>

* The map will show with the location as blue dot
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/mistmap_sample.PNG" width="50%" height="50%">

<br/>

#### Steps to integrate a Jibestream map
* After following the above common steps, we need to add this code, in order to render the Mist map with a blue dot. (This presumes the Mist AP location infrastructure is ready and available. The map and blue dot will only render if the application “hears the Access Points BLE signals”)


* Enter your SDK Secret token in the sample code
* Provide the jibestream details in Mist portal under Wayfinding third party Integration.
  * Go to Location -> Live view in your Mist Portal dashboard

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/live_view.PNG" width="50%" height="50%">

<br/>
<br/>

  * Select the site and the map whose jibestream detail you want to enter, then click on `Wayfinding Paths` button 

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/live_view_buttons.PNG" width="50%" height="50%">

<br/>
<br/>

  * Select `Third Party Integration` 
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/third_party_integration.PNG" width="50%" height="50%">

<br/>
<br/>

  * Now select `jibestream` as a vendor and add all the jibestream specific details.

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/thirdparty_integration.PNG" width="50%" height="50%">

<br/>
<br/>

* Add this code snippet in the ViewController.swift of the project, the code is very similar to Mist Map sample, the only difference is the mapVC used here, which is `MSTJMapViewController`. 
```swift      
override func viewDidLoad() {
        super.viewDidLoad()
        MSTMapOrgCredentialsManager.enrollDevice(withToken: "YOUR_ORG_SECRET_TOKEN", onComplete: { (response, error) in
            if(error == nil){
                if let mapVC = MSTJMapViewController.getNewInstance() as MSTJMapViewController? {
                    self.present(mapVC, animated: false, completion: nil)
                }
            }
        })
    }
```

<br/>
<br/>

* The Jibestream map will show with the location as blue dot
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/jmap_sample.PNG" width="50%" height="50%">

<br/>

#### Steps to Navigate using Jibestream map

* You can search for directory and navigate to it just by selecting it and starting navigation.
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/jmap_dest.jpg" width="50%" height="50%">

<br/>
<br/>

* You can also navigate by clicking on the Map and selecting the navigable area and tapping `Navigate`
 
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/jmap_touch.PNG" width="50%" height="50%">

<br/>
<br/>

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/jmap_touch_nav.PNG" width="50%" height="50%">

<br/>

#### Steps to Navigate using Jibestream map programmatically

* If we want the navigation path to be created programmatically we have an option to disable the touch to navigate. This method needs to be called after the Map is presented or added as subview/child.

```swift  
self.mapVC.disableTaponElement()
```

```swift      
override func viewDidLoad() {
        super.viewDidLoad()
        MSTMapOrgCredentialsManager.enrollDevice(withToken: "YOUR_ORG_SECRET_TOKEN", onComplete: { (response, error) in
            if(error == nil){
                if  let map = MSTJMapViewController.getNewInstance() as MSTJMapViewController? {
                    // running it on the main thread as working with a view like adding the jmap as a subview of the current view controller and moving the navigate and stop button to the front after adding the map
                    DispatchQueue.main.async {
                        self.mapVC = map
                        self.addChild(self.mapVC)
                        self.view.addSubview(self.mapVC.view)
                        self.mapVC.view.frame = self.view.frame
                        self.mapVC.view.center = self.view.center
                        // to move these button to front
                        self.view.bringSubviewToFront(self.navigate)
                        self.view.bringSubviewToFront(self.stop)
                        self.mapVC.disableTaponElement() // disable tap on navigation if you want to navigate programmatically, this should be after the Map code is added as child/subview
                    }
                }
            }
        })
    }
```

<br/>
<br/>

* To showcase the navigation programmatically to a certain random location we have created 2 buttons, one to Navigate and one to stop navigation.
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/basic_app_layout.PNG" width="50%" height="50%"> 

<br/>
<br/>

* To navigate to a random x,y by getting the nearest Jmap waypoint, see the below snippet.

```swift  
// 2500 is used as random x,y coordinate, which is in pixels of map image used and then we are getting the nearest waypoint to draw the destination.
    @IBAction func onNavigate(_ sender: Any) {
        self.mapVC.navigateSilently(toDestination: self.mapVC.getNearestWaypoint(CGPoint.init(x: 2500, y: 2500)))
    }
```

<br/>
<br/>

* The silent navigation will look like below without the red `End Navigation` button which is there for `Touch for Navigation`.

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/jmap_nav_prog_start.jpg" width="50%" height="50%"> 

<br/>
<br/>

* To stop the navigation, call `stopNavigation`

```swift   
 @IBAction func onStop(_ sender: Any) {
        self.mapVC.stopNavigation()
    }
```

<br/>

### Support
For further questions please reach out to [support@mist.com](support@mist.com)
