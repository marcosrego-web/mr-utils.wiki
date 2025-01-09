## Overview

(...) All classes were made to be easy to understand and therefore easier to explain. They are [structured in a concise way](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes#structure) with clear names for the breakpoints.

You'll find classes to show/hide elements, to align and position them, to remove or apply margins and paddings *(with a css variable to customize their values if needed)*, to change font-size, to create flexible columns, to visually reorder the elements, to scroll or not scroll containers and more...

And you can also add your own [custom utility classes](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes#custom-utility-classes) to Mr.Utils.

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

Optionally include a breakpoint name or state name on the class. Please note that you must include the specific breakpoint/state file on your project for the classes to work, [here you can find more details on how to do it](https://github.com/marcosrego-web/mr-utils/wiki/Breakpoints). Classes without it will apply to all media. 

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
| **{0/12}perline** | Add it on a parent element to apply a type of "grid system" called *perliner*. It will fit the set number of child elements on each line *(0perline means all on the same line)*. This will keep the same width between all direct child items except when using *size* classes. |
| **size{1/13}** | Changes the width of a perliner/flex item to one of 13 values *(The default values can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state.)*.|
| **order{-1/12}** | Changes the visual order of the perliner/flex item. |
| **orderfirst** | Changes the perliner/flex item to first place on the visual order |
| **orderlast** | Changes the perliner/flex item to last place on the visual order |
| **wrap** | Forces a perliner/flex item to wrap into multiple lines. |
| **nowrap** | Forces a perliner/flex item to not wrap into multiple lines. |

#### **Display**
| action | description |
|:-----------------------:| :--------------------|
|**hide**| A set of properties that forces an element to be hidden. |
|**show**| A set of properties to show an element that was hidden. |
| **flex / block / none** | Forces the display type of the element. |
| **visible / hidden** | Forces the visibility type and opacity of the element. |
| **transparent** | Adds 0 of opacity without forcing it. |
| **semiopaque** | Adds a semi opacity without forcing it *(The semi opacity value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **opaque** | Adds 1 of opacity without forcing it. |

#### **Appearance**
Not compatible with breakpoints:
| action | description |
|:-----------------------:| :--------------------|
|**backgroundcolor**| Change the background color to a customizable default value *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables).)*. |
|**textcolor**| Change the text color to a customizable default value *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables).)*. |
| **container** | A set of properties to create a container, with customizable [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables) to change the default values for max-width and paddings. (not compatible with states) |
|**unset**| Inherits all styles of the element. (not compatible with states) |
|**nobullets**| Removes default bullets, paddings and margins from a list. |
|**boxsize**| Sets the element and all child elements to a border-box box size. (not compatible with states) |
|**overlay**| Set of properties that positions the element fixed on the screen on top of all other elements. (not compatible with states) |
|**nolines**| Set of properties that remove borders and text underlines. |
|**nounderline**| Forces remove of text underlines. |
|**noborders**| Removes element borders. |
|**borderradius**| Adds a border-radius to all sides with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**borderradiustop / bordertopleftradius**| Adds a border-radius to the top-left side with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**borderradiusright / bordertoprightradius**| Adds a border-radius to the top-right side with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**borderradiusbottom / borderbottomrightradius**| Adds a border-radius to the bottom-right side with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**borderradiusleft / borderbottomleftradius**| Adds a border-radius to the bottom-left side with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**noborderradius**| Forces removal of border-radius on all sides. |
|**noborderradiustop / nobordertopleftradius**| Forces removal of border-radius on the top-left side. |
|**noborderradiusright / nobordertoprightradius**| Forces removal of border-radius on the top-right side. |
|**noborderradiusbottom / noborderbottomrightradius**| Forces removal of border-radius on the bottom-right side. |
|**noborderradiusleft / noborderbottomleftradius**| Forces removal of border-radius on the bottom-left side. |

#### **Spacing**
| action | description |
|:-----------------------:| :--------------------|
| **margin** | Adds margin to all sides with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **margintop** | Adds margin to top with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables).)*. |
| **marginright** | Adds margin to right with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **marginbottom** | Adds margin to bottom with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **marginleft** | Adds margin to left with customizable default values are *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **nomargin** | Forces removal of margin on all sides. |
| **nomargintop** | Forces removal of top margin. |
| **nomarginright** | Forces removal of right margin. |
| **nomarginbottom** | Forces removal of bottom margin. |
| **nomarginleft** | Forces removal of left margin. |
|||
| **padding** | Adds padding to all sides with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **paddingtop** | Adds padding to top with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **paddingright** | Adds padding to right with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **paddingbottom** | Adds padding to bottom with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **paddingleft** | Adds padding to left with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **nopadding** | Forces removal of padding on all sides. |
| **nopaddingtop** | Forces removal of top margin. |
| **nopaddingright** | Forces removal of right padding. |
| **nopaddingbottom** | Forces removal of bottom padding. |
| **nopaddingleft** | Forces removal of left padding. |
| **gap** | Adds row and column gap to direct child elements with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **nogap** | Forces removal of row and column gaps to direct child elements. |
| **rowgap** | Adds row gap to direct child elements with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **norowgap** | Forces removal of row gap to direct child elements. |
| **columngap** | Adds column gap to direct child elements with customizable default values *(The default value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
| **nocolumngap** | Forces removal of column gap to direct child elements. |

#### **Placement**
| action | description |
|:-----------------------:| :--------------------|
|**relative / absolute / fixed / sticky** | Sets the position type of the element. |
|**top**| Set of properties to position an element on the top. |
|**middle**| Set of properties to position an element vertically on the middle. |
|**center / marginauto**| Positions an element horizontally on the center. |
|**bottom**| Set of properties to position an element on the bottom. |
|**baseline**| Set of properties to position an element on the baseline. |
|**offsettop**| Adds an offset value when positioning an element to the top *(The value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**offsetright**| Adds an offset value when positioning an element to the right *(The value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**offsetbottom**| Adds an offset value when positioning an element to the bottom *(The value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**offsetleft**| Adds an offset value when positioning an element to the left *(The value can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**offsettopelement**| By default it offsets the element to the top relative to it's height *(The ammount can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**offsetrightelement**| By default it offsets the element to the right relative to it's width *(The ammount can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**offsetbottomelement**| By default it offsets the element to the bottom relative to it's height *(The ammount can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |
|**offsetleftelement**| By default it offsets the element to the left relative to it's width *(The ammount can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables))*. |

#### **Text**
Compatible with breakpoints:
| action | description |
|:-----------------------:| :--------------------|
|**alignleft**| Sets the text alignment to the left. |
|**aligncenter**| Sets the text alignment to the center. |
|**alignright**| Sets the text alignment to the right. |
|**fontsize{1/7}**| Changes the font-size of an element to one of 7 default values *(The default values can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables). This action is compatible with the hover state. )*. |
|**smallfontsize**| Changes the font-size of an element to the value defined by the variable --font-size-1 (This action is compatible with the hover state.). |
|**mediumfontsize**| Changes the font-size of an element to the value defined by the variable --font-size-5 (This action is compatible with the hover state.). |
|**largefontsize**| Changes the font-size of an element to the value defined by the variable --font-size-7 (This action is compatible with the hover state.). |

Not compatible with breakpoints or hover state:
| action | description |
|:-----------------------:| :--------------------|
|**font{1/2}**| Changes the font-family of an element to one of 2 default values *(The default values can be changed using [variables](https://github.com/marcosrego-web/mr-utils/wiki/Variables)*. |

#### **Animations**
*(compatible with the hover state but not with breakpoints)*

The speed of all the animations depends of the value defined on the [transition-duration variable](https://github.com/marcosrego-web/mr-utils/wiki/Variables).

| action | description |
|:-----------------------:| :--------------------|
| **fadein / fadeout** | Fades the element in or out. |
| **fade** | Fades the element in when adding the 'mr-active' class and fades out when removing it or by adding 'mr-inactive'. *Those classes can be added dynamically, using [dynamic utility classes](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes#dynamic), functions or custom javascript.* |
| **slideintop / slideinright / slideinbottom / slideinleft** | Slides the child elements in from a specific position. |
| **slideouttop / slideoutright / slideoutbottom / slideoutleft** | Slides the child elements out to a specific position. |
| **slidetop / slideright / slidebottom / slideleft** | Slides the child elements in from a specific position when adding the 'mr-active' class and slides out back to the same position when removing it or by adding 'mr-inactive'. *Those classes can be added dynamically, using [dynamic utility classes](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes#dynamic), functions or custom javascript.* |
| **slide** | Same as the one above but the position/direction can be defined and changed dynamically by adding/removing the transition classes "mr-transitiontop, mr-transitionright, mr-transitionbottom, mr-transitionleft". |
| **scalein / scaleinright / scaleinleft** | Scales the element in from a specific position. |
| **scaleout / scaleoutright / scaleoutleft** | Scales the element out to a specific position. |
| **scaleright / scaleleft** | Scales the element in from a specific position when adding the 'mr-active' class and scales out back to the same position when removing it or by adding 'mr-inactive'. *Those classes can be added dynamically, using [dynamic utility classes](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes#dynamic), functions or custom javascript.* |
| **scale** | Same as the one above but the position/direction can be defined and changed dynamically by adding/removing the transition classes "mr-transitionright, mr-transitionleft". |
| **zoomin / zoominright / zoominleft** | Zooms the element in from a specific position. |
| **zoomout / zoomoutright / zoomoutleft** | Zooms the element out to a specific position. |
| **zoomright / zoomleft** | Zooms the element in from a specific position when adding the 'mr-active' class and zooms out back to the same position when removing it or by adding 'mr-inactive'. *Those classes can be added dynamically, using [dynamic utility classes](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes#dynamic), functions or custom javascript.* |
| **zoom** | Same as the one above but the position/direction can be defined and changed dynamically by adding/removing the transition classes "mr-transitionright, mr-transitionleft". |
| **transition / ease / easein / easeout / easeinout / linear** | Changes the transition-timing-function. *This can be useful when using a semi-opaque opacity on hover state.* |

#### **Dynamic**
*(without breakpoints compatibility)*
| action | description |
|:-----------------------:| :--------------------|
| **activeinview** | Adds the class 'mr-active' when the element is in the viewport. |
| **activeonclick** | Adds the class 'mr-active' when clicking on the element. |

#### **Pagination**
*(without breakpoints compatibility)*
| action | description |
|:-----------------------:| :--------------------|
| **{n}perpage** | Add to a parent element to consider each direct child as a page's item. Replace {n} with the number of items you want to see on each page/slide. Combine with animation classes to choose the transition between pages. If no *pagination* is before or after the element, it will be auto generated at the bottom *(or at the top when using paginationtop class)*  |
| **pagination**| Optionally add this class into a parent element that is after the *perpage* element *(or before when using paginationtop class)*. This will indicate that the parent element contains the pagination navigation *(arrows, dropdown select and/or radio buttons)*. |
| **paginationtop / paginationbottom** | Sets the position of the pagination when using the class above. |
| **arrowpagination / selectpagination / radiopagination** | Sets the type(s) of pagination navigation to use with the classes above. |

#### **Components**
*(without breakpoints compatibility)*
| action | description |
|:-----------------------:| :--------------------|
| **tabs** | Add to a parent element to transform it into a Tabs component. Each direct-child will be considered as a tab's item. If no *tabsnav* is before or after the element, it will be auto generated at the top *(or at the bottom when using navbottom class)* and the tab's label will be the first text found inside the item. |
| **tabsnav** | Add to a parent element to transform it into a Tabs Navigation component. Each direct-child will be considered as a tab. If the *tabs* class is not present on the previous or next element, the class will be automatically added to the next element *(or previous when using navbottom class)*. |
| **swipe** | Adds the classes *hidescroll* + *drag* and adds inline properties from the class *horizontalscroll* *(If that class is not in use)*. |
| **swipecontent** | Same as above but applied on the child elements. |
| **search** | Add to a parent element to transform it into a Search component. Each direct-child will be considered as a possible search result. A text input, with the class "searchinput", will be auto generated at the top *(or at the bottom when using navbottom class)*, for the user to type the value to be searched and reveal the proper direct-childs. |
| **showall** | Add this dynamic class to the Search or Datalist components, to show all results when clicking on the "mr-searchinput". |
| **noresults** | Add this class to one of the direct-childs of the Search component, to show it when no elements contain the search value. |
| **minchars** | Add this class to one of the direct-childs of the Search component, to show it when the search value does not have enough characters *(By default the minimum is 0, currently this number is only possible to increase via javascript functions)*. |
| **nomatch** | Add this class to one of the direct-childs of the Search component, to show it when no exact match for the search value is found but there are close matches. |
| **datalist** | Give this class to an HTML datalist, to convert it into a Search component. The datalist will then be replaced with an unordered list, allowing styling. List elements with the classes "noresults", "minchars" and "nomatch" will be added automatically, text can be added to them using pseudo properties in CSS. |
| **scrollnav / verticalscrollnav / horizontalscrollnav** | Adds an arrow navigation that can be used with a scrollable element. |
| **navtop / navbottom** | Sets the position of the component's navigation. The navigation can be tabs, searchinput or scrollnav. |

#### **Misc.**
| action | description |
|:-----------------------:| :--------------------|
| **noscroll** | Forces overflow of an element to be hidden (This action is compatible with the hover state.). |
| **hidescroll** | Hide the scroll bar without removing the ability to scroll (This action is compatible with the hover state.). |
| **horizontalscroll** | A set of properties that allows horizontal scrolling. |
| **horizontalscrollcontent** | Same as above but applied on the child elements. |
|**scroll**| Allows overflow of an element (It includes support with iOS smooth scrolling. This action is compatible with the hover state.). |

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

## Custom utility classes

You can also add your own custom utility classes, for instance "fontsize10".

To do so, you can manually implement them or use Mr.Dev.'s Framework (the latter will keep Mr.Utils updated for you, without losing the custom classes).

[Follow the tutorial here to know more](https://marcosrego.com/blog/custom-utility-classes-breakpoints/)