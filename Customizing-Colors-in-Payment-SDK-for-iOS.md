> Warning: This feature is available in version 5.1.2, but it is still in its early stages. Users may encounter bugs and issues while using it.


The Payment SDK provides a convenient way for developers to customize the color scheme of the payment page to match their application's design. This guide outlines the steps to achieve color customization using the `SDKColors` class.

The `SDKColors` class is designed to hold various color properties that determine the appearance of the payment SDK. Developers can instantiate this class and modify its properties to customize the colors used in the payment page.

### Color Properties

| Property                          | Description                                         | Default Value              |
| --------------------------------- | --------------------------------------------------- | -------------------------- |
| `cardPreviewColor`                | Color of the card preview.                          | `#171618`                  |
| `cardPreviewLabelColor`           | Color of labels in the card preview.                | `UIColor.white`            |
| `payPageBackgroundColor`          | Background color of the payment page.               | `System Background`        |
| `payPageLabelColor`               | Color of labels in the payment page.                | `UIColor.black`            |
| `textFieldLabelColor`             | Color of labels in text fields.                     | `UIColor.black`            |
| `textFieldPlaceholderColor`       | Color of placeholder text in text fields.           | `UIColor.gray`             |
| `payPageDividerColor`             | Color of dividers in the payment page.              | `#dbdbdc`                  |
| `payButtonBackgroundColor`        | Background color of the payment button.             | `Link Color`               |
| `payButtonTitleColor`             | Color of the payment button title.                  | `UIColor.white`            |
| `payButtonTitleColorHighlighted`  | Color of the payment button title when highlighted. | `RGBA(255, 255, 255, 0.6)` |
| `payButtonActivityIndicatorColor` | Color of the payment button's activity indicator.   | `UIColor.white`            |
| `payPageTitleColor`               | Color of the title in the payment page.             | `UIColor.black`            |

### Example Usage

```swift
// Create an instance of NISdkColors
let sdkColors = NISdkColors()

// Customize the payment button background color
sdkColors.payButtonBackgroundColor = UIColor.black

// Customize the payment button title color
sdkColors.payButtonTitleColor = UIColor.blue

// Set the customized colors in the SDK
NISdk.sharedInstance.setSDKColors(sdkColors: sdkColors)
```

Now, the payment SDK will use the customized colors when rendering the payment page.
