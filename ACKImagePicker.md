# ACKImagePicker

View controller that enables users to select image from the user's media library

``` swift
open class ACKImagePicker: UINavigationController 
```

## Inheritance

`UINavigationController`

## Properties

### `onImagesPicked`

Called when user finished selecting images

``` swift
open var onImagesPicked: (([UIImage]) -> Void)? 
```

### `maximumNumberOfImages`

Maximum number of images that user can select

``` swift
open var maximumNumberOfImages: Int? 
```

### `tintColor`

Tint color used in navigation bar, check mark and progress

``` swift
open var tintColor: UIColor? 
```
