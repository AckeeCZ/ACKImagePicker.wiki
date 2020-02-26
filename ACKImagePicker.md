# ACKImagePicker

View controller that enables users to select image from the user's media library

``` swift
open class ACKImagePicker: UINavigationController
```

## Inheritance

`UINavigationController`

## Properties

## maximumNumberOfImages

Maximum number of images that user can select

``` swift
var maximumNumberOfImages: Int?
```

## onImagesPicked

Called when user finished selecting images

``` swift
var onImagesPicked: (([UIImage]) -> Void)?
```
