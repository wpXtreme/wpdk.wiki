The WPDK Components are extensions Javascript/CSS.

The PHP class `WPDKUIComponents` manage the Javascript and CSS style under the `assets` folder of WPDK. You can load a specified components by using:

```php
<?php

// Load a single components
WPDKUIComponents::init()->enqueue( WPDKUIComponents::TOOLTIP );

// Load one or more components
WPDKUIComponents::init()->enqueue( array( WPDKUIComponents::MODAL, WPDKUIComponents::TOOLTIP ) );

// Or... like kind of magic
WPDKUIComponents::init()->enqueue( WPDKUIComponents::MODAL, WPDKUIComponents::TOOLTIP );
```

Usually the WPDK components support a refresh by event as:

```js
$( document ).trigger( WPDKUIComponents.REFRESH_ALERT );
```

### Subclassing

You can subclass the `WPDKUIComponents` in your plugin

```php
<?php

class MyComponents extends WPDKUIComponents {           
                                                        
    const MY_COMPONENT_ID = 'my-component-id';       

    // Implement your init (php < 5.3)
    public static function init()
    {
      static $instance = null;
      if ( is_null( $instance ) ) {
        $instance = new self;
      }
      return $instance;
    }   
                                                        
    public function components()                        
    {                                                    
      $components = array(                              
        'url_js'        => 'your url javascript',       
        'url_css'       => 'your url css',              
        'version'       => 'your plugin version',       
                                                        
        'components'    => array(                       
           self::MY_COMPONENT_ID => array(              
             'has_js'  => array( // deps ),             
             'has_css' => array( // deps ),             
           ),                                           
           // Other components                          
         ),                                             
      );                                                
   }                                                    
}                                                       
```

### <a name="TOC">WPDK Components</a>

* [Alert](#alert)
* [Button](#button)
* [Controls](#controls)
* [Dynamic Table](#dynamic-table)
* [Modal](#modal)
* [Popover](#popover)
* [Preferences](#preferences)
* [Progress](#progress)
* [Ribbonize](#ribbonize)
* [Tooltip](#tooltip)
* [Transition](#transition)

## <a name="alert">Alert</a>

> Interactive Alert

![image](https://f.cloud.github.com/assets/432181/2125256/24303920-924e-11e3-97dd-59416da9b291.png)

#### Dependences

    Controls, Transition

#### Refresh

```js
$( document ).trigger( WPDKUIComponents.REFRESH_ALERT );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="button">Button</a>

> Manage button group

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="controls">Controls</a>

> The WPDK core controls for swipe, locked controls, clear input, ...

##### Lock controls
![image](https://f.cloud.github.com/assets/432181/2125223/796b9958-924d-11e3-94aa-6c998d2d2787.png)

##### Clear
![image](https://f.cloud.github.com/assets/432181/2125239/bb7ed116-924d-11e3-8cbf-1b1646c44365.png)

#### Refresh

No refresh needed

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="dynamic-table">Dynamic Table</a>

#### Dependences

    Controls

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="modal">Modal</a>

#### Dependences

    Controls, Button, Transition

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="popover">Popover</a>

#### Dependences

    Controls, Tooltip, Transition

#### Refresh

```js
$( document ).trigger( WPDKUIComponents.REFRESH_POPOVER );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="preferences">Preferences</a>

> Autoload by `WPDKPreferencesViewController` for import/export process
> At this time no `wpdk-preferences.css` is supported, see `wpdk-controls.css` for one line for preferences

#### Dependences

    Controls

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="progress">Progress</a>

> Provide up-to-date feedback on the progress of a workflow or action with simple yet flexible progress bars.


#### Cross-browser compatibility

<div style="padding:16px;background-color:#FDF7F7;border-left:4px solid #D9534F">Progress bars use CSS3 transitions and animations to achieve some of their effects. These features are not supported in Internet Explorer 9 and below or older versions of Firefox. Opera 12 does not support animations.</div>

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="ribbonize">Ribbonize</a>

> Experimental: display a tooltip on the right of textbox to notify something

![image](https://f.cloud.github.com/assets/432181/2124228/40687f76-923a-11e3-9241-3ff038bd61c2.png)

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="tooltip">Tooltip</a>

#### Refresh

```js
$( document ).trigger( WPDKUIComponents.REFRESH_TOOLTIP );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="transition">Transition</a>

> For simple transition effects, include wpdk-transition.js once alongside the other JS files.
> wpdk-transition.js is a basic helper for transitionEnd events as well as a CSS transition emulator. It's used by the other plugins to check for CSS transition support and to catch hanging transitions.

**Back top [⬆](#TOC)**

-----------------------------------------------------------


