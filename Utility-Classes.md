## Overview

(...) All classes were made to be easy to understand and therefore, easier to explain to the end-user. They are structured in a concise way with clear names for the devices/breakpoints. You'll find classes to show/hide elements, to align and position them, classes to remove or apply margins and paddings *(with a css variable to customize their values if needed)*, classes to create flexible columns, to visually reorder the elements, to scroll or not scroll containers and more...

## Structure

| structure | example |
| :---------:| :-------------------------:|
|  prefix-breakpoint-property  | **mr-phone-hide**          |

### Prefix

All classes have a small prefix to be sure to not conflict with other toolkits:

| prefix |
|:---------:|
| **mr-** |

### Breakpoint

Optionally include a breakpoint name on the class. Please note that you must include the specific breakpoint file on your project for the classes to work, more details on how and why will be added on this documentation soon. Classes without a breakpoint name will apply to all media. 

| default breakpoint name | suggested media query |
|:-----------------------:| :--------------------:|
| **phone**   | (min-width: 0px) and (max-width: 767px)    |
| **tablet**   | (min-width: 768px) and (max-width: 959px)  |
| **laptop**   | (min-width: 960px) and (max-width: 1199px) |
| **desktop**   | (min-width: 1200px) and (max-width: 100vw) |
| **landscape** | (orientation: landscape) |
| **portrait**  | (orientation: portrait) |

### Property

Here is a list and short description of the properties that you can include on each class. The most common ones will be described more in depth on the documentation.

| property | description |
|:-----------------------:| :--------------------|
| **container** | This adds all needed properties to create a container with customizable default values. |
| | |
| **(0/12)perline** | A property to add on a parent element, to put a set number of direct child elements on one line (0 results on all one the same line). |
| **item** | Indicates a element better controlled by the perline class above *(classes with this property don't need a breakpoint name)*. |
| **size(1/12)** | Changes the width of an element to one of twelve specific percentages. Can be handy with the perline class above. |
| | |
| **margin** | Adds margin to all sides with customizable default values. |
| **margintop** | Adds margin to top with customizable default values. |
| **marginright** | Adds margin to right with customizable default values. |
| **marginbottom** | Adds margin to bottom with customizable default values. |
| **marginleft** | Adds margin to left with customizable default values. |
| | |
| **nomargin** | Forces removal of margin on all sides. |
| **nomargintop** | Forces removal of top margin. |
| **nomarginright** | Forces removal of right margin. |
| **nomarginbottom** | Forces removal of bottom margin. |
| **nomarginleft** | Forces removal of left margin. |
| | |
| **padding** | Adds padding to all sides with customizable default values. |
| **paddingtop** | Adds padding to top with customizable default values. |
| **paddingright** | Adds padding to right with customizable default values. |
| **paddingbottom** | Adds padding to bottom with customizable default values. |
| **paddingleft** | Adds padding to left with customizable default values. |
| | |
| **nopadding** | Forces removal of padding on all sides. |
| **nopaddingtop** | Forces removal of top margin. |
| **nopaddingright** | Forces removal of right padding. |
| **nopaddingbottom** | Forces removal of bottom padding. |
| **nopaddingleft** | Forces removal of left padding. |