### Overview

The jQuery is manage by `WPDKjQuery` class in `wpdk.js` core Javascript.

### Autocomplete

WPDK provides a several method to make an autocomplete input text.

#### Autocomplete users

```html
<input type="text"
       name="name_of_control"
       data-autocomplete="users"
       data-query="email, user_login"
       data-avatar="true"
       data-target="#my_control_id"
/>
<input type="hidden" id="my_control_id" />
```


## How to refresh components

### Autocomplete

```js
$( document ).trigger( 'wpdk-jquery-autocomplete' );
```


### Data (time) picker

```js
$( document ).trigger( 'wpdk-jquery-data-picker' );
```


### Tabs

```js
$( document ).trigger( 'wpdk-jquery-tabs' );
```