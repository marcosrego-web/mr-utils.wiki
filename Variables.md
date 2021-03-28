## Overview
Mr.Utils preset variables allow to change the default values of the properties that are used on each utility class.

## How to do
Add the below code on a css loaded **before** Mr.Utils and change the values to your own.

The values you see below are the **preset ones**.

> :root {  
>   --padding: 0.75rem;  
>   --margin: 1.5rem;  
>   --container: 75rem;  
>   --transition-duration: 0.5s;  
>   --size1: 8.333333333333333%;  
>   --size2: 9.090909090909091%;  
>   --size3: 10%;  
>   --size4: 11.11111111111111%;  
>   --size5: 12.5%;  
>   --size6: 14.28571428571429%;  
>   --size7: 16.66666666666667%;  
>   --size8: 20%;  
>   --size9: 25%;  
>   --size10: 33.33333333333333%;  
>   --size11: 50%;  
>   --size12: 75%;  
>   --size13: 100%;  
>   --offcanvas-background-color: #FFF;  
>   --offcanvas-text-color: #000;  
>   --offcanvas-toggle-color: #000;  
> }

### Compatibility
CSS variables [are not supported](https://caniuse.com/css-variables) on Internet Explorer. By default that browser will show the preset values shown above but you can use [this ponyfill](https://github.com/jhildenbiddle/css-vars-ponyfill) to make it compatible *(This ponyfill is already an included option on Mr.Dev.'s Framework GUI)*.