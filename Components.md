The WPDK Components are extensions Javascript/CSS

### <a name="TOC">Table of Content</a>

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

#### Load

```php
wp_enqueue_script( WPDKUIComponents::ALERT );
wp_enqueue_style( WPDKUIComponents::ALERT );
```

#### Refresh

```js
$( document ).trigger( 'wpdk-alert' );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="button">Button</a>

> Manage button group

#### Load

```php
wp_enqueue_script( WPDKUIComponents::BUTTON );
wp_enqueue_style( WPDKUIComponents::BUTTON );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="controls">Controls</a>

> The WPDK core controls for swipe, locked controls, clear input, ...

##### Lock controls
![image](https://f.cloud.github.com/assets/432181/2125223/796b9958-924d-11e3-94aa-6c998d2d2787.png)

##### Clear
![image](https://f.cloud.github.com/assets/432181/2125239/bb7ed116-924d-11e3-8cbf-1b1646c44365.png)

#### Load

```php
wp_enqueue_script( WPDKUIComponents::CONTROLS );
wp_enqueue_style( WPDKUIComponents::CONTROLS );
```

#### Refresh

No refresh needed

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="dynamic-table">Dynamic Table</a>

#### Dependences

    Controls

#### Load

```php
wp_enqueue_script( WPDKUIComponents::DYNAMIC_TABLE );
wp_enqueue_style( WPDKUIComponents::DYNAMIC_TABLE );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="modal">Modal</a>

#### Dependences

    Controls, Button, Transition

#### Load

```php
wp_enqueue_script( WPDKUIComponents::MODAL );
wp_enqueue_style( WPDKUIComponents::MODAL );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="popover">Popover</a>

#### Dependences

    Controls, Tooltip, Transition

#### Load

```php
wp_enqueue_script( WPDKUIComponents::POPOVER );
wp_enqueue_style( WPDKUIComponents::POPOVER );
```

#### Refresh

```js
$( document ).trigger( 'wpdk-popover' );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="preferences">Preferences</a>

> Autoload by `WPDKPreferencesViewController` for import/export process
> At this time no `wpdk-preferences.css` is supported, see `wpdk-controls.css` for one line for preferences

#### Dependences

    Controls

#### Load

```php
wp_enqueue_script( WPDKUIComponents::PREFERENCES );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="progress">Progress</a>

> Provide up-to-date feedback on the progress of a workflow or action with simple yet flexible progress bars.


#### Cross-browser compatibility

<div style="padding:16px;background-color:#FDF7F7;border-left:4px solid #D9534F">Progress bars use CSS3 transitions and animations to achieve some of their effects. These features are not supported in Internet Explorer 9 and below or older versions of Firefox. Opera 12 does not support animations.</div>

#### Load

```php
wp_enqueue_style( WPDKUIComponents::PROGRESS );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="ribbonize">Ribbonize</a>

> Experimental: display a tooltip on the right of textbox to notify something

![image](https://f.cloud.github.com/assets/432181/2124228/40687f76-923a-11e3-9241-3ff038bd61c2.png)

#### Load

```php
wp_enqueue_script( WPDKUIComponents::RIBBONIZE );
wp_enqueue_style( WPDKUIComponents::RIBBONIZE );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="tooltip">Tooltip</a>

#### Load

```php
wp_enqueue_script( WPDKUIComponents::TOOLTIP );
wp_enqueue_style( WPDKUIComponents::TOOLTIP );
```

#### Refresh

```js
$( document ).trigger( 'wpdk-tooltip' );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------

## <a name="transition">Transition</a>

> For simple transition effects, include wpdk-transition.js once alongside the other JS files.
> wpdk-transition.js is a basic helper for transitionEnd events as well as a CSS transition emulator. It's used by the other plugins to check for CSS transition support and to catch hanging transitions.

#### Load

```php
wp_enqueue_script( WPDKUIComponents::TRANSITION );
```

**Back top [⬆](#TOC)**

-----------------------------------------------------------


