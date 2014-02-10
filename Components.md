The WPDK Components are extensions Javascript/CSS

* [Alert](#alert)
* [Button](#button)
* [Dynamic Table](#dynamic-table)
* [Modal](#modal)
* [Popover](#popover)
* [Tooltip](#tooltip)
* [Preferences](#preferences)


## <a name="alert">Alert</a>

#### Load

```php
wp_enqueue_script( WPDKUIComponents::ALERT );
wp_enqueue_style( WPDKUIComponents::ALERT );
```

#### Refresh

```js
$( document ).trigger( 'wpdk-alert' );
```

## <a name="button">Button</a>

> Manage button group

#### Load

```php
wp_enqueue_script( WPDKUIComponents::BUTTON );
wp_enqueue_style( WPDKUIComponents::BUTTON );
```

## <a name="dynamic-table">Dynamic Table</a>

#### Load

```php
wp_enqueue_script( WPDKUIComponents::DYNAMIC_TABLE );
wp_enqueue_style( WPDKUIComponents::DYNAMIC_TABLE );
```

## <a name="modal">Modal</a>

#### Dependences

    Button

#### Load

```php
wp_enqueue_script( WPDKUIComponents::MODAL );
wp_enqueue_style( WPDKUIComponents::MODAL );
```

## <a name="preferences">Preferences</a>

> Autoload by `WPDKPreferencesViewController` for import/export process

#### Load

```php
wp_enqueue_script( WPDKUIComponents::PREFERENCES );
wp_enqueue_style( WPDKUIComponents::PREFERENCES );
```

## <a name="popover">Popover</a>

#### Dependences

    Tooltip

#### Load

```php
wp_enqueue_script( WPDKUIComponents::POPOVER );
wp_enqueue_style( WPDKUIComponents::POPOVER );
```

#### Refresh

```js
$( document ).trigger( 'wpdk-popover' );
```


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
