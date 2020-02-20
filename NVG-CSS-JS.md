# NVG CSS.JS
Class - nvgs(_element_, _triggerY_, _vector_, _animation_, _trigger2Y_)  
**element** - is a JQuery selector. _[string]_  
**triggerY** - is a Y coordinate to trigger. _[int]_  
**vector** - is a vector direction sign. _[bool]_  
**animation** - do fadeIn animation or not? _[bool]_  
**trigger2Y** - if you'd like to trigger between 2 coordinates. _[int]_  __default__

## Functions List
* new nvgs() - Smooth showing of element in relative to scroll position
* nvgs.setFix() - Set fixed position for element

## Functions
* new nvgs()

* nvgs.setFix(_element_, _pos_, _offsetX_, _offsetY_)  
**element** - is a JQuery selector. _[string]_  
**pos** - **tl**: top left, **tr**: top right, **bl**: bottom left, **br**: bottom right, **tc**: top сenter, **bc**: bottom сenter _[string]_  
**offsetX** - margin offset for X _[int]_  
**offsetY** - margin offset for Y _[int]_

## Examples
**new nvgs()**

**HTML** `<button id="scrbtn" class="btn">Scroll</button>`

**JS** `var scrbtn = new nvgs("#scrbtn",90,1);` _// This button is showen when scroll page is below offset variable_

**JS** `var scrbtn = new nvgs("#scrbtn",90,0);` _// This button is showen when scroll page is above offset variable_

**JS** `var scrbtn = new nvgs("#scrbtn",150,2,250);` _// This button is showen when scroll page is above 150, but below 250._

***
**nvgs.setFix(element, pos, offsetX, offsetY)**

**HTML** `<button id="scrbtn" class="btn">Scroll</button>`

**JS** `nvgs.setFix("#scrbtn", "br", 20, 20);`
