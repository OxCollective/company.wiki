# Sketch Naming Conventions

## Artboards

Convention:

    [OS][OS Variation (optional)]-[Size Class Width]x[Size Class Height]-[Orientation] - [Descriptive Artboard Name]

    ex:
    iPhone, Portrait  ->  iOS-CxC-P Browsing Step 2


### Operating Systems

| System   | Code |
| -------- | ---- |
| iOS      | IOS  |
| tvOS     | ATV  |
| Android  | AND  |
| Roku     | ROK  |
| Smart TV | SMA  |
| Windows  | WIN  |


### Size Classes

#### iOS

| Class   | Code |
| ------- | ---- |
| Compact | C    |
| Regular | R    |

#### Android

| Class       | Code |
| ----------- | ---- |
| Small       | S    |
| Medium      | M    |
| Large       | L    |
| Extra Large | XL   |

*Note: it may be better to just use Android classes on iOS Artboards as well, because "Compact" and "Regular" are not descriptive of screen size (medium iPad vs. big iPad are both RxR, but one is M and the other is L)*

#### tvOS

*Note: There are no size classes.*


### Orientation

| Orientation | Code |
| ----------- | ---- |
| Portrait    | P    |
| Landscape   | L    |