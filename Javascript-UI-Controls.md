### Overview

...

<a name="TOC"></a>
* [Swipe](#swipe)


#### Swipe

##### PHP

##### Javascript event

* swipe
* change
* changed

The `swipe` event is an alias of `click`. It is trigged before the state change, similar to `change`

```js
$( '#myswipe' ).on( 'swipe', function(e, knob, status )
  {
    console.log( status );  // 'on' or 'off'
  }
);
```

> **NOTE** you can use the `wpdk_is_bool()` global function to improved any "bool" check, as `on`, `off`, `yes`, `no`, ...

```js
$( '#myswipe' ).on( 'change', function(e, knob, status )
  {
    return confirm( 'Are you sure?' );
  }
);
```

**[Back top ⬆](#TOC)**

---
