## Overview

CSS animations such as fade, slide, scale and zoom that you can use inside your own stylesheets.

## **How to use**

### **With utility classes**

If you are looking to use the animations from HTML, check the [animations section of the utility classes](https://github.com/marcosrego-web/mr-utils/wiki/Utility-Classes#animations) instead.

### **With CSS**

You construct the following on a CSS Stylesheet:

**animation:** animation-name animation-duration animation-delay animation-fill-mode; 

Replacing 'animation-name' with [one of the animations indicated below](https://github.com/marcosrego-web/mr-utils/wiki/Animations/_edit#animations]).

**Example:**
> .yourElementClass {  
>    animation: mrFadeIn var(--transition-duration, 0.5s) 0s forwards;  
> }  

## **Animations**

| name | description |
|:-----------------------:| :--------------------|
| **mrFadeOut** | Fades the element out. |
| **mrFadeIn** | Fades the element in. |
| **mrSlideInTop** | Slide in from the top. |
| **mrSlideOutTop** | Slide out to the top. |
| **mrSlideInRight** | Slide in from the right. |
| **mrSlideOutRight** | Slide out to the right. |
| **mrSlideInBottom** | Slide in from the bottom. |
| **mrSlideOutBottom** | Slide out to the bottom. |
| **mrSlideInLeft** | Slide in from the left. |
| **mrSlideOutLeft** | Slide out to the left. |
| **mrScaleIn** | Scales the element in from the center *(can be changed with transform-origin)*. |
| **mrScaleOut** | Scales the element out to the center *(can be changed with transform-origin)*. |
| **mrZoomIn** | Zooms the element in from the center *(can be changed with transform-origin)*. |
| **mrZoomOut** | Zooms the element out from the center *(can be changed with transform-origin)*. |