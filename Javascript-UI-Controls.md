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
    console.log( status );
  }
);

```


**[Back top ⬆](#TOC)**

---
