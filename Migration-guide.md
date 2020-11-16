Any Version:
* Match Three's version with the one set on the core's `package.json` 

v4.6.2 > v4.8

* `CSSAnimator.finished_callback` Sends the animator itselt instead of the html element.

v4.1.2 > v4.2

* `Configuration.is_mobile` Moved to OS class
* `Configuration.is_ios` Moved to OS class
* `Configuration.is_ipad` Moved to OS class 

* Moved `Components.Grid` to `Grid`
* Moved `Components.UIElement` to `UIElement`
* Moved `Components.Text2D` to `Text2D`
* Moved `Components.Line` to `Line`

* `Graphics.init(canvas, msaa, context_attributes)`
  
  changed to 

  `Graphics.init(canvas, context_attributes)`


* `Graphics.on_resize` called internally


v3 > v4

* Removed three from index. Now loaded as module

v3.1.0
* `Screen.dpr` moved to `Configuration.dpr`

v3.0
* Zingtouch lib has ben removed
