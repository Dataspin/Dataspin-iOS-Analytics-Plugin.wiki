import DataspinSDK

```swift
class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        
        DataspinManager.Instance.Start("yourcompany", apiKey: "app_secret", debugMode: TRUE, appVersion: "1.0")
        DataspinManager.Instance.RegisterUser(userName: "John", surname: "Appleseed", email: "tom@dataspin.io", facebookId: "1234", gamecenterId: "4567", forceUpdate: FALSE) { (error) in
        
            if(error == nil) {
                // User registered succesfully. Your code goes here.
        DataspinManager.Instance.RegisterDevice(applePushNotificationsToken: "apn_token", advertisingId: "ads_id") { (error) in
                if(error == nil) {
                    StartSession();
                }
                else {
                	//Error while registering device
                }
            }
            else {
            	//Error while registering user
            }
    }
    
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
    
    void StartSession() {
    	DataspinManager.Instance.StartSession() { (error) in
            if(error == nil) {
                // Session started!
            }
            else {
                
            }
        }
    }
}
```