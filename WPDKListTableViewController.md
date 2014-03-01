### Overview

The `WPDKListTableViewController` is an extension of WordPress `WP_List_Table`. In the WPDK environment the view is separated by the data model. In WordPress `WP_List_Table` combine view and data.

### Subclass WP_List_Table

So, the `WPDKListTableViewController` starts subclassing the `WP_List_Table` WordPress class. A simple skeleton for your own List Table view controller is

```php
<?php

class MyListTableViewController extends WPDKListTableViewController {

   // Used to store the items per page
   const OPTION = 'my_list_per_page';

  /**
   * Override the model property with your model
   *
   * @brief Model
   *
   * @var MyListTableModel $model
   */
  public $model;

/**
   * Create an instance of WPXShortcodesManagerShortcodesViewController class
   *
   * @brief Construct
   *
   * @return WPXShortcodesManagerShortcodesViewController
   */
  public function __construct()
  {
    // Get your model
    $this->model = MyListTableModel::init();

    // Standard List Table args
    $args = array(
      'singular' => MyListTableModel::COLUMN_ID,
      'plural'   => 'my_items',
      'ajax'     => false,
    );
    parent::__construct( 'my-id', __( 'My Title' ), $args );
  }

}
```

### WPDKListTableModel

### WPDKListTableItemStatuses
