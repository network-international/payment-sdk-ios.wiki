> **Warning:** This feature is available in version 5.1.0, but it is still in its early stages. Users may encounter bugs and issues while using it.


### Saved Card payment

#### Creating an order

In order to accept payments in-app, an order needs to be created. To create an order refer our order creation api. This needs to be done securely from the merchant's backend. Ideally, the app needs to create the order based on the user's request and send the order request to the merchants's server. The merchant server then uses N-Genius Online's order API to create the order.

A guide to integrate the order api on your server can be found [here](https://docs.ngenius-payments.com/reference/creating-orders)

For more info on creating an order using the order api, check out our [Create an order](https://docs.ngenius-payments.com/reference/create-an-order-paypage).

#### Saved card order

To facilitate a saved card payment, it is necessary to include the saved card token in the request body when creating an order through the API. You can achieve this by utilizing the SavedCard class to create an instance that will be subsequently passed in the order request body.

```json
{
  "action": "SALE",
  "amount": {
    "currencyCode": "AED",
    "value": 140
  },
  "savedCard": {
    "maskedPan": "230377******0275",
    "expiry": "2025-08",
    "cardholderName": "test",
    "scheme": "MASTERCARD",
    "cardToken": "card token",
    "recaptureCsc": false
  }
}
```

Once you have obtained the order object, you can initiate the payment using the `launchSavedCardPayment` method from the `NISdk`.

```swift
// Import the SDK at the top of your viewcontroller file
import NISdk

...

let sharedSDKInstance = NISdk.sharedInstance

sharedSDKInstance.launchSavedCardPayment(
    cardPaymentDelegate: self,
    overParent: self,
    for: orderResponse,
    with: cvv
)
...
```

the function will accept `cardPaymentDelegate` to receive call back of the payment results. `overParrent` refers to the view where the paypage modal will be displayed,

cardPaymentDelegate is the delegate class that implements the cardPaymentDelegate protocol. This protocol has methods that are called for various events related to card Payment.

parentViewController is the viewcontroller over which the card payment ui should be presented

order is the orderResponse that was received from the order API performed in step 1.

The `cvv` parameter will be the 3-character text entered by the user. It must be passed in the correct format. If passed incorrectly, the SDK will return an Invalid Argument error. In case `recaptureCsc` is set to false, cvv can be passed as nil.

```swift

// Import the SDK at the top of your viewcontroller file
import NISdk

// Implement  CardPaymentDelegate methods to receive events related to card payment
class YourViewController: UIViewController, CardPaymentDelegate {

  func paymentDidComplete(with status: PaymentStatus) {
    if(status == .PaymentSuccess) {
      // Payment was successful
    } else if(status == .PaymentFailed) {
       // Payment failed
    } else if(status == .PaymentCancelled) {
      // Payment was cancelled by user
    }
  }

  func authorizationDidComplete(with status: AuthorizationStatus) {
    if(status == .AuthFailed) {
      // Authentication failed
      return
    }
    // Authentication was successful
  }
}
```
