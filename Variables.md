## Overview
Mr.Utils preset variables allow to change the values of the properties that are used on each [utility class](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes).

## How to do
### Using Mr.Dev.'s Framework
- Go to the settings page of the framework and find the "Styles" tab at the top *(If you can't find it, you might need to enable the option first on the configuration tab)*.
- Find the variables that belong to Mr.Utils and change the values to your own *(If you can't find any of them, it means your theme does not support them by default. You can still add them manually by increasing the number of colors/sizes, or by replacing all theme defaults with Mr.Utils defaults on the Styles option in the Configuration tab)*.

### Manual implementation
Add the below code on a css loaded **before** Mr.Utils, select the ones you need and change the values to your own.  
The values you see below are the **preset ones**.

> :root {  
>   --padding: **0.75rem**;  
>   --margin: **0.75rem**;  
>   --gap: **0.75rem**;  
>   --container: **75rem**;  
>   --transition-duration: **0.5s**;  
>   --opacity: **0.5**;  
>   --offset: **0**;  
>   --offsetelement: **100%**;  
>   --perline: **100%**;  
>   --columns: **2**;  
>   --column-width: **auto**;  
>   --size-1: **8.333333333333333%**;  
>   --size-2: **9.090909090909091%**;  
>   --size-3: **10%**;  
>   --size-4: **11.11111111111111%**;  
>   --size-5: **12.5%**;  
>   --size-6: **14.28571428571429%**;  
>   --size-7: **16.66666666666667%**;  
>   --size-8: **20%**;  
>   --size-9: **25%**;  
>   --size-10: **33.33333333333333%**;  
>   --size-11: **50%**;  
>   --size-12: **75%**;  
>   --size-13: **100%**;  
>   --font-1: **"TimesNewRoman,Times New Roman,Times,Baskerville,Georgia,serif"**;  
>   --font-2: **"Arial,Helvetica Neue,Helvetica"**;  
>   --font-size-1: **0.625rem**;  
>   --font-size-2: **0.75rem**;  
>   --font-size-3: **0.875rem**;  
>   --font-size-4: **1rem**;  
>   --font-size-5: **1.17rem**;  
>   --font-size-6: **1.125rem**;  
>   --font-size-7: **2rem**;  
>   --line-height: **1.25**;  
>   --background-color: **rgba(255,255,255,1)**;  
>   --text-color: **rgba(0,0,0,1)**;  
>   --offcanvas-background-color: **rgba(255,255,255,1)**;  
>   --offcanvas-text-color: **rgba(0,0,0,1)**;  
>   --offcanvas-toggle-color: **rgba(0,0,0,1)**;  
>   --offcanvas-size: **100%**;  
>   --border-radius: **1rem**;  
> }

## Extra classes for sizes
Because the original values of the "size" variables are still handy and suitable for columns/perlines, you might want to force the use of those original values. The following extra classes exist for that reason *(also compatible with breakpoints)*:

| mr-width100 |mr-width75|mr-width50|mr-width33|mr-width25|mr-width20|mr-width16|mr-width14|mr-width12|mr-width11|mr-width10|mr-width9 |mr-width8 |
|:-----------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|

*Despite their names the decimals are kept.*

## How to change variables on breakpoints
There are no variables for each breakpoint, instead you can **change their values dynamically**:

### Using Mr.Dev.'s Framework

If you are using *rem* and you want to reduce all sizes proportionally you can do the following:
- Go to the settings page of the framework and find the "Styles" tab at the top (If you can't find it, you might need to enable the option first on the configuration tab).
- On the breakpoints list change the size of the *Base* variable.

If you want to change the value of a specific variable, the process is similar to a manual implementation but here it's easier for the user to use [preset and custom breakpoints](https://github.com/marcosrego-web/mr-utils/wiki/Breakpoints):
- Go to the settings page of the framework and find the "Files / Media" tab at the top (If you can't find it, you might need to enable the option first on the configuration tab).
- Create a *.css* file and choose the breakpoint from the list.
- Edit the file and use the example codes [shown on the *Manual implementation* below](https://github.com/marcosrego-web/mr-utils/wiki/Variables#manual-implementation-1).

### Manual implementation
Add the code examples below into a CSS file and change the values to your own.
Then specify the breakpoint by adding the media attribute to that file or wrap the code with a media query, example: *@media (max-width: 767px)*

>   :root {  
>   --size-1: 100%;  
>   --size-2: 100%;  
>   --size-3: 100%;  
>   --size-4: 100%;  
>   --size-5: 100%;  
>   --size-6: 100%;  
>   --size-7: 100%;  
>   --size-8: 100%;  
>   --size-9: 100%;  
>   --size-10: 100%;  
>   --size-11: 100%;  
>   --size-12: 100%;   
>   --size-13: 100%;   
>   }  

*The example above sets all "sizes" variables to 100%, on the specified breakpoint.*

>   html {  
>      font-size: 80%;  
>   }

*The example above changes proportionally the size of all the elements that have a *rem* unit, on the specified breakpoint.*

## Compatibility fix
By default CSS variables [are not supported](https://caniuse.com/css-variables) by Internet Explorer. That browser uses the preset values [shown above](https://github.com/marcosrego-web/mr-utils/wiki/Variables#manual-implementation) but you can use [this ponyfill](https://github.com/jhildenbiddle/css-vars-ponyfill), to make it fully compatible *(This ponyfill is already an included option on Mr.Dev.'s Framework)*.