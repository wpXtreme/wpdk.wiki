### Overview

The Switch UI Control button replace the old deprecated Swipe button.
This control is similar to a input checkbox.

```php
<?php

// UI Controls Layout
$fields = array(
  array(
    array(
      'type'  => WPDKUIControlType::SWITCH_BUTTON,
      'id'    => 'swipe-control',
      'label' => 'Swipe me',
      'title' => 'Hello, I am a swipe',
      'value' => true
    ),
  ),
);

$layout = new WPDKUIControlsLayout( fields );
$layout->display();

```

Or directly

```php
<?php

// UI Controls Layout
$item =     array(
 'id'    => 'swipe-control',
 'label' => 'Swipe me',
 'title' => 'Hello, I am a swipe',
 'value' => false
);

$swipe_control = new WPDKUIControlSwitch( item );
$swipe_control->display();

```

#### Javascript

You can get one or more switch ui controls by:

```js

var $switches = wpdkSwitches();

var $switches = $( document ).wpdkSwitches();

var $switches = $( '#my.form' ).wpdkSwitches();

var $switch = $( '#switch-control' );

```

#### Javascript Events

To check "on" or "off" state use `$( this ).is( ':checked' )`

```js
$( '#swipe-control' ).on( 'change', function()
  {
    console.log( $( this ).is( ':checked' ) );  // true/false
  }
);
```

#### Methods

You can read a switch state by

```js
var status = $( '#switch-control' ).wpdkSwitch( 'state' ); // return true or false
```

And you can set (with animate) a switch by

```js
$( '#switch-control' ).wpdkSwitch( 'state', true );  
$( '#switch-control' ).wpdkSwitch( 'state', false ); 
```

> NOTE: if you change the state the `change` event will be fire

And you can toggle (with animate) a switch by

```js
$( '#switch-control' ).wpdkSwitch( 'toggle' );  
```