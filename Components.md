The WPDK Components are extensions Javascript/CSS

* (Alert)
* [Button]
* [[Modal]]
* Popover
* Tooltip
* Preferences


## Alert

#### Load

```php
wp_enqueue_script( WPDKUIComponents::ALERT );
wp_enqueue_style( WPDKUIComponents::ALERT );
```

#### Refresh

```js
$( document ).trigger( 'wpdk-alert' );
```

## Button

> Manage button group

#### Load

```php
wp_enqueue_script( WPDKUIComponents::BUTTON );
wp_enqueue_style( WPDKUIComponents::BUTTON );
```

## Tooltip

#### Load

```php
wp_enqueue_script( WPDKUIComponents::TOOLTIP );
wp_enqueue_style( WPDKUIComponents::TOOLTIP );
```

#### Refresh

```js
$( document ).trigger( 'wpdk-tooltip' );
```

## Modal

#### Dependences

    Button

#### Load

```php
wp_enqueue_script( WPDKUIComponents::MODAL );
wp_enqueue_style( WPDKUIComponents::MODAL );
```

## Popover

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

## Dynamic Table

#### Load

```php
wp_enqueue_script( WPDKUIComponents::DYNAMIC_TABLE );
wp_enqueue_style( WPDKUIComponents::DYNAMIC_TABLE );
```

## Preferences

> Autoload by `WPDKPreferencesViewController` for import/export process

#### Load

```php
wp_enqueue_script( WPDKUIComponents::PREFERENCES );
wp_enqueue_style( WPDKUIComponents::PREFERENCES );
```