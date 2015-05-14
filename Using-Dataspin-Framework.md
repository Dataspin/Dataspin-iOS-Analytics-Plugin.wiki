The Dataspin Analytics SDK is broken up into two core sections and will get you up and running with a fully working Dataspin integration:

* [Requests](https://github.com/Dataspin/Dataspin-iOS-Analytics-Plugin/wiki/Using-Dataspin-Framework#requests) - sending data to server
    + [Register User] (https://github.com/Dataspin/Dataspin-iOS-Analytics-Plugin/wiki/Using-Dataspin-Framework#register-user)
    + [Register Device] (https://github.com/Dataspin/Dataspin-iOS-Analytics-Plugin/wiki/Using-Dataspin-Framework#register-device)
    + [Start Session] (https://github.com/Dataspin/Dataspin-iOS-Analytics-Plugin/wiki/Using-Dataspin-Framework#start-session)
    + [End Session] (https://github.com/Dataspin/Dataspin-iOS-Analytics-Plugin/wiki/Using-Dataspin-Framework#end-session)
    + [Register Custom Event] (https://github.com/Dataspin/Dataspin-iOS-Analytics-Plugin/wiki/Using-Dataspin-Framework#register-custom-event)
    + [Get Items] (https://github.com/Dataspin/Dataspin-iOS-Analytics-Plugin/wiki/Using-Dataspin-Framework#get-items)
    + [Purchase Item] (https://github.com/Dataspin/Dataspin-iOS-Analytics-Plugin/wiki/Using-Dataspin-Framework#purchase-item)

***

##Requests

All the methods listed below are non-static members of the DataspinManager class and should be called in the following pattern: like Dataspin.Instance.MethodName(). These methods can be called from any Swift classes. 

All Dataspin methods pattern looks like this:
```swift
import DataspinSDK

DataspinManager.Instance.FunctionCall(parameters: parameters) { (error) in 
     if(error) {
     	// There was an error while executing connection
     }
     else {
     	//Everything worked fine, process.
     }
}
```
#### DataspinManager class exposes the following methods:

#####Start SDK
`Start(domainLabel.text, apiKey: apiKeyLabel.text, debugMode: debugSwitch.on, appVersion: appVersionLabel.text)`

Initializes Dataspin library and starts Dataspin service. It is necessary to call this function before anything else. 


#####Register User
`RegisterUser(userName: String?=nil, surname: String?=nil, email: String?=nil, facebookId: String?=nil, gamecenterId: String?=nil, forceUpdate: Bool?=false, completion: ((error: NSError?) -> Void))`

Registers a user, all parameters are optional. With `forceUpdate` you choose whether to update current user data or create a new user.  

***

#####Register Device
`RegisterDevice(applePushNotificationsToken: String?=nil, advertisingId: String?=nil,completion: ((error: NSError?) -> Void))`

Registers a device, the `apnTokenLabel.text ` parameter is optional and stands for Apple Push Notification token id.

***

#####Start Session
`StartSession(completion: ((error: NSError?) -> Void))`

Starts session.

***


#####End Session
`EndSession(completion: ((error: NSError?) -> Void))`

End session.

***

#####Register Custom Event
`RegisterEvent(customEvent : String, extraData: String? = nil, completion: ((error: NSError?) -> Void))`

Sends info about any action taken by user. The `custom_event` parameter is mandatory and you should fill out this field with event internal id. The `extraData` parameter is optional and if sent, should be in the json format. We recommend creating a generic Dictionary and parsing it with MiniJSON.

***

#####Purchase Item
`PurchaseItem(itemId: String, completion: ((error: NSError?) -> Void))`

Purchases a desired item. The `item_name ` parameter is mandatory and should be the same as item name. `Amount` is optional, use it when user buys more than one item at the same time, default is 1.

***

#####Get Items
`GetItems(completion: ((items: [Item], error: NSError?) -> Void))`

Starts request for the list of all items available on Dataspin. Returns list of Items.