## Overview

(...) All classes were made to be easy to understand and therefore easier to explain. They are structured in a concise way with clear names for the breakpoints.

You'll find classes to show/hide elements, to align and position them, to remove or apply margins and paddings *(with a css variable to customize their values if needed)*, to change font-size, to create flexible columns, to visually reorder the elements, to scroll or not scroll containers and more...

## Structure

|prefix-breakpoint-action|
|:---:|
|example: `mr-phone-hide`          |

### Prefix

All classes have a small prefix to be sure to not conflict with other toolkits:

| prefix |
|:---------:|
| **mr-** |

### Breakpoint / State

Optionally include a breakpoint or state name on the class. Classes without it will apply to all media. Please note that you must include the specific breakpoint/state file on your project for the classes to work, [here you can find more details on how to do it](https://github.com/marcosrego-web/mr-utils/wiki/Breakpoints).

| default breakpoint name | suggested media query |
|:-----------------------:|:--------------------:|
| **phone-**   | (max-width: 767px)    |
| **tablet-**   |(min-width: 768px) and (max-width: 959px)  |
| **laptop-**   |(min-width: 960px) and (max-width: 1199px) |
| **desktop-**   |(min-width: 1200px) |
| **landscape-** | (orientation: landscape) |
| **portrait-**  |(orientation: portrait) |
| **hover-**  |(hover: hover) |

### Action

Here is a list and short description of the actions that you can include on each class.

#### **Layout**

| action | description |
|:-----------------------:| :--------------------|
| **{0/12}perline** | Add it on a parent element to apply a type of "grid system" called *perliner*. It will fit the set number of child elements on each line *(0perline means all on the same line)*. This will keep the same width between all child items except when using *size* or *[width](https://github.com/marcosrego-web/mr-utils/wiki/Variables#extra-classes-for-sizes)* classes. |
| **size{1/13}** | Changes the width of a perliner/flex item to one of 13 values *(The default values can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state.)*.|
| **order{-1/12}** | Changes the visual order of the perliner/flex item. |
| **orderfirst** | Changes the perliner/flex item to first place on the visual order |
| **orderlast** | Changes the perliner/flex item to last place on the visual order |

#### **Display**

| action | description |
|:-----------------------:| :--------------------|
|**hide**| A set of properties that forces an element to be hidden. (This action is compatible with the hover state.) |
|**show**| A set of properties to show an element that was hidden. (This action is compatible with the hover state.) |
| **flex / block / none** | Forces the display type of the element. (This action is compatible with the hover state.) |
| **visible / hidden** | Forces the visibility type and opacity of the element. (This action is compatible with the hover state.) |
| **wrap** | Allows flex items to wrap into multiple lines. |
| **nowrap** | Forces a flex item to not wrap into multiple lines. |

#### **Spacing**
| action | description |
|:-----------------------:| :--------------------|
| **margin** | Adds margin to all sides with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state.)*. |
| **margintop** | Adds margin to top with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state.)*. |
| **marginright** | Adds margin to right with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state. )*. |
| **marginbottom** | Adds margin to bottom with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state.)*. |
| **marginleft** | Adds margin to left with customizable default values are *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state.)*. |
| **nomargin** | Forces removal of margin on all sides (This action is compatible with the hover state.). |
| **nomargintop** | Forces removal of top margin (This action is compatible with the hover state.). |
| **nomarginright** | Forces removal of right margin (This action is compatible with the hover state.). |
| **nomarginbottom** | Forces removal of bottom margin (This action is compatible with the hover state.). |
| **nomarginleft** | Forces removal of left margin (This action is compatible with the hover state.). |
|||
| **padding** | Adds padding to all sides with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state.)*. |
| **paddingtop** | Adds padding to top with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state. )*. |
| **paddingright** | Adds padding to right with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state. )*. |
| **paddingbottom** | Adds padding to bottom with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state. )*. |
| **paddingleft** | Adds padding to left with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state. )*. |
| **nopadding** | Forces removal of padding on all sides (This action is compatible with the hover state.). |
| **nopaddingtop** | Forces removal of top margin (This action is compatible with the hover state.). |
| **nopaddingright** | Forces removal of right padding (This action is compatible with the hover state.). |
| **nopaddingbottom** | Forces removal of bottom padding (This action is compatible with the hover state.). |
| **nopaddingleft** | Forces removal of left padding (This action is compatible with the hover state.). |

#### **Placement**
| action | description |
|:-----------------------:| :--------------------|
|**relative / absolute / fixed / sticky** | Sets the position type of the element. |
|**top**| Set of properties to position an element on the top. |
|**middle**| Set of properties to position an element vertically on the middle. |
|**center / marginauto**| Positions an element horizontally on the center. |
|**bottom**| Set of properties to position an element on the bottom. |
|**baseline**| Set of properties to position an element on the baseline. |
|**offsettop**| Offsets the element to the top relative to it's height. |
|**offsetright**| Offsets the element to the right relative to it's width. |
|**offsetbottom**| Offsets the element to the bottom relative to it's height. |
|**offsetleft**| Offsets the element to the left relative to it's width. |

#### **Text**
| action | description |
|:-----------------------:| :--------------------|
|**alignleft**| Sets the text alignment to the left. |
|**aligncenter**| Sets the text alignment to the center. |
|**alignright**| Sets the text alignment to the right. |
|**fontsize{1/7}**| Changes the font-size of an element to one of 7 default values *(The default values can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state. )*. |
|**smallfontsize**| Changes the font-size of an element to the value defined by the variable --font-size-1 (This action is compatible with the hover state.). |
|**mediumfontsize**| Changes the font-size of an element to the value defined by the variable --font-size-5 (This action is compatible with the hover state.). |
|**largefontsize**| Changes the font-size of an element to the value defined by the variable --font-size-7 (This action is compatible with the hover state.). |

#### **Misc.**
| action | description |
|:-----------------------:| :--------------------|
| **noscroll** | Forces overflow of an element to be hidden (This action is compatible with the hover state.). |
| **hidescroll** | Hide the scroll bar without removing the ability to scroll (This action is compatible with the hover state.). |
| **horizontalscroll** | A set of properties that allows horizontal scrolling. |
| **horizontalscrollcontent** | Same as above but applied on the child elements. |
| **swipe** | Combines the properties of *horizontalscroll*, *hidescroll* and *drag*. *(Include utils.js to allow swipe on non-touch devices)* |
| **swipecontent** | Same as above but applied on the child elements. |
|**scroll**| Allows overflow of an element (It includes support with iOS smooth scrolling. This action is compatible with the hover state.). |

#### **Other actions *(without breakpoints compatibility)***
| action | description |
|:-----------------------:| :--------------------|
| **container** | A set of properties to create a container, with customizable [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables) to change the default values for max-width and paddings. |
|**unset**| Inherits all styles of the element. |
|**nobullets**| Removes default bullets, paddings and margins from a list. |
|**boxsize**| Sets the element and all child elements to a border-box box size. |
|||
|**overlay**| Set of properties that positions the element fixed on the screen on top of all other elements. |

## How to use

### Plugins

Mr.Utils plugin, Mr.Dev.'s framework/widget/module automatically form some of the classes, depending of the selected options throughout the interface.

### Manual implementation

Form a class by joining the prefix, an optional breakpoint and the action.

Combine multiple classes to easily make powerful responsive layouts.

## Examples

|classes                | description   |
|:---------------------:|:--------------|
| **mr-hide mr-phone-show** | Show element only on the phone breakpoint. |
| **mr-desktop-6perline mr-laptop-4perline mr-tablet-3perline mr-phone-1perline** | Changes the number of child elements per line depending of the breakpoint. |
| **mr-item mr-padding mr-size10 mr-phone-size11** | Overrides the size of a specific item on a "perline" class, changes it on the phone breakpoint and adds a padding to it. |
