### Overview

This is a utility class that provides a guide line and the default common statues, usually db record.

![Graph](https://cloud.githubusercontent.com/assets/432181/2539421/e8c1b4f2-b5c7-11e3-8833-74f53017d55b.png)

```php
<?php

  // Default standard statuses
  const ALL     = 'all';
  const PUBLISH = 'publish';
  const DRAFT   = 'draft';
  const TRASH   = 'trash';
```

#### Default inheritance

```php
<?php

/**
 * Server status
 *
 * @class           WPXRESTAPIServerServerStatus
 * @author          =undo= <info@wpxtre.me>
 * @copyright       Copyright (C) 2012-2013 wpXtreme Inc. All Rights Reserved.
 * @date            2013-08-19
 * @version         1.0.0
 *
 */
class WPXRESTAPIServerServerStatus extends WPDKDBTableRowStatuses {

  const IDLE    = 'idle';
  const PAUSE   = 'pause';
  const STARTED = 'started';

  /**
   * Return a key pairs array with the list of available statuses
   *
   * @brief Statuses
   *
   * @return array
   */
  public static function statuses()
  {
    // Get the default statuses
    $statuses = parent::statuses();

    // Add my custom statuses
    $statuses[ self::IDLE ]    = __( 'Idle', WPXRESTAPISERVER_TEXTDOMAIN );
    $statuses[ self::PAUSE ]   = __( 'Pause', WPXRESTAPISERVER_TEXTDOMAIN );
    $statuses[ self::STARTED ] = __( 'Started', WPXRESTAPISERVER_TEXTDOMAIN );

    // Removed used
    unset( $statuses[WPDKDBTableRowStatuses::DRAFT] );

    return apply_filters( 'wpxras_server_statuses', $statuses );
  }

  /**
   * Return a key pairs array with the list of icons for statuses
   *
   * @brief Icons glyph
   *
   * @return array
   */
  public static function icon_statuses()
  {
    // Get the default statuses
    $statuses = parent::icon_statuses();

    // Add my custom statuses
    $statuses[self::IDLE]   = WPDKGlyphIcons::html( WPDKGlyphIcons::SPIN1 );
    $statuses[self::PAUSE]  = WPDKGlyphIcons::html( WPDKGlyphIcons::OK_CIRCLED );
    $statuses[self::STARTED] = WPDKGlyphIcons::html( WPDKGlyphIcons::TRASH );

    // Removed used
    unset( $statuses[WPDKDBTableRowStatuses::DRAFT] );

    return apply_filters( 'wpxras_server_statuses_icon', $statuses );
  }

}

```



