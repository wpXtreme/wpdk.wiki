### Overview

```html
<button class="wpdk-ui-button-toggle"
        data-toggle="Start">Pause</button>
```

#### Javascript Events

```js
$( document ).on( 'toggle.wpdk.button', function( e, $control, state) {

  // "true" or "false"
  console.log( state );
 }
);
```
