# SSCheckMark

``` swift
open class SSCheckMark: UIView
```

## Inheritance

`UIView`

## Initializers

### `init?(coder:)`

``` swift
public required init?(coder aDecoder: NSCoder)
```

### `init(frame:)`

``` swift
public override init(frame: CGRect)
```

## Properties

### `isChecked`

``` swift
var isChecked: Bool
```

### `checkMarkStyle`

``` swift
var checkMarkStyle: SSCheckMarkStyle
```

### `checkMarkColor`

``` swift
var checkMarkColor: UIColor
```

## Methods

### `commonInit()`

``` swift
private func commonInit()
```

### `draw(_:)`

``` swift
open override func draw(_ rect: CGRect)
```

### `drawRectChecked(rect:)`

``` swift
func drawRectChecked(rect: CGRect)
```

### `drawRectGrayedOut(rect:)`

``` swift
func drawRectGrayedOut(rect: CGRect)
```

### `drawRectOpenCircle(rect:)`

``` swift
func drawRectOpenCircle(rect: CGRect)
```
