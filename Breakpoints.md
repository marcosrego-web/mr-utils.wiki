## Overview
Mr.Utils brings 6 optional CSS files allowing you to use the [utility classes](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes) at different breakpoints. Using extra files makes it possible to choose when and how to use those files **without needing a CSS preprocessor** and it also makes it easier to create new custom breakpoints.

### Default breakpoints
The 6 optional files have the following default names. The media queries are also a suggestion, check the "How to use" section below to know more.

| default breakpoint name | suggested media query |
|:-----------------------:| :--------------------:|
| **phone-**   | (max-width: 767px)    |
| **tablet-**   | (min-width: 768px) and (max-width: 959px)  |
| **laptop-**   | (min-width: 960px) and (max-width: 1199px) |
| **desktop-**   | (min-width: 1200px) |
| **landscape-** | (orientation: landscape) |
| **portrait-**  | (orientation: portrait) |

## How to use

### Using Mr.Dev.'s Framework

#### Breakpoints Utility Classes
* On the "Configuration" tab of the framework, you'll find "CSS Utils".
* Select the breakpoints that you want and start using the [utility classes](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes) *(Other features/plugins might already use some of those breakpoints on specific pages)*.

#### Changing breakpoints media queries values
* Go to the settings page of the framework and find the "Styles" tab at the top *(If you can't find it, you might need to enable the option first on the configuration tab)*.
* Find the breakpoints section at the end and change the values to your own.

#### Adding custom breakpoints
* Go to the settings page of the framework and find the "Styles" tab at the top *(If you can't find it, you might need to enable the option first on the configuration tab)*.
* Find the breakpoints section at the end and increase the number of breakpoints.
* Save and change the new created fields to your own values. The new breakpoints will now appear as options including the "CSS Utils" mentioned above.

### Manual usage
*Documentation for this part is on the works...*

#### Adding Custom Breakpoints

With more files you can add more breakpoint names and media queries:
1. Start by copying one of the given breakpoint files, 'utils_desktop.css' for this example.
2. Change the file name to the name of your breakpoint, 'utils_notmobile.css' for this example.
2. Use your favorite code editor to find and replace all instances of '-desktop-' with '-notmobile-'.
3. Save the file and load it with your own media queries, by following one of the methods given above.