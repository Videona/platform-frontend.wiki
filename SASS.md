We use SASS to unleash the CSS power! I mean, the app shall be the same whatever the customization you want to do. The same sizes, breakpoint, color coherence... So, we're currently working with variables and extended stuff. Let's stop jibby jabba, and go to the point.

## Colors

We're defining some colors, who will be accessible to all the app. This will ensure coherence and allow customizations:

### Main Color
 - `mainColor`: The brand main color (blue for facebook or twitter, red for youtube...) _(default: #f14b51)_
 - `mainColorLight`: A lighter version of the main color _(default: #F23260)_
 - `mainColorDark`: A darker version of the main color _(default: #??????)_
 - `mainColorDisabled`: A disabled version of the main color _(default: #fac5c7)_

### Secondary Color
 - `secondaryColor`: Sometimes, your brand might have another important color, for things such as buttons, borders...
 - `secondaryColorLight`: A lighter version of the secondary color
 - `secondaryColorDark`: A darker version of the secondary color
 - `secondaryColorDisabled`: A disabled version of the secondary color

### Background Color
 - `background`: The main background color _(default: #f3f3f3)_
 - `backgroundLight`: A lighter version of the background color _(default: #ffffff)_
 - `backgroundDark`: A darker version of the background color _(default: #cecece)_

### Text Color
 - `text`: The site text color _(default: #626262)_
 - `textLight`: A lighter version of the text color _(default: #5A6978)_
 - `textDark`: A darker version of the text color _(default: #2b2b2b)_

### Status Colors
 - `success`: A success color (usually will be some green) _(default: #??????)_
 - `error`: An error color (usually will be some red) _(default: #??????)_
 - `info`: An information color (usually will be some blue or grey) _(default: #??????)_
 - `warning`: A warning color (usually will be some yellow) _(default: #??????)_

## Sizes

To make sure every single page looks cool, we have defined some breakpoints. We do it using mixins, so style rules keep so clear and easy to understand. Here there are:

### Breakpoints
 - `desktop-width`: The minimal screen width needed to show desktop design _(default: 1024)_
 - `tablet-width`: The minimal screen width needed to show tablet design _(default: 768)_

### Orientation
 - `portrait`: The device is taller than longer (i.e. vertically-oriented phone screen)
 - `landscape`: The device is longer than taller (i.e. horizontally-oriented phone screen, or desktop screen)

### Screen size
 - `desktop`: Defines styles for the desktop. Only applies when width is larger or equal than `desktop-width`
 - `tabletQueryPortrait`: Defines styles for the tablet in portrait mode. Only applies when the width is larger or equal than `tablet-width`, and the device is in vertical mode.
 - `tabletQueryLandscape`: Defines styles for the tablet in landscape mode. Only applies when the width is larger or equal than `tablet-width`, and the device is in horizontal mode.
 - `mobileQueryPortrait`: Defines styles for the mobile in portrait mode. Only applies when the width is lower than `tablet-width`, and the device is in vertical mode.
 - `mobileQueryLandscape`: Defines styles for the mobile in landscape mode. Only applies when the width is lower than `tablet-width`, and the device is in horizontal mode.

