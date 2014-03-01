### Overview

The `WPDKListTableViewController` is an extension of WordPress `WP_List_Table`. In the WPDK environment the view is separated by the data model. In WordPress `WP_List_Table` combine view and data.

![schermata 2014-03-01 alle 14 44 05](https://f.cloud.github.com/assets/432181/2301488/dad6dfa0-a147-11e3-989f-7c5aed09e5fc.png)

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

  // TODO implement a static init method to improve instance performance
}
```

Your `WPDKListTableViewController` provides all view/output method. All logic and model data are in the `WPDKListTableModel`.

The `WPDKListTableViewController` class also provides

```php
<?php

  // Load and admin head
  public function load() {}
  public function admin_head() {}

  // Extra table nav, inherith by WP_List_Table
  public function extra_tablenav() {}

  // Column contain
  public function column_default() {}

  // Actions view - this method is called after process_bulk_action() in model
  public function process_bulk_action() {}

```

### WPDKListTableModel

A list table model describe the data show by view controller. Your class have to subclass a generic `WPDKListTableModel` class and provides a set of method to descrive your data. A typical model is

```php
<?php

class MyModel extends WPDKListTableModel {

  // Columns
  const COLUMN_ID = 'id';

  // Actions
  const ACTION_NEW = 'new';

  // Statuses
  const STATUS_PENDING = 'pending';

  // Your custom

  /**
   * Create an instance of MyModel class
   *
   * @brief Construct
   *
   * @return MyModel
   */
  public function __construct()
  {
    // Your init

    // Init the model and process action before wp is loaded
    parent::__construct();
  }
}
```

The model provides several method for data as

```php
<?php

  // Retrive items
  public function select() {}

  // Statuses
  public function statuses() {}

  // Process actions - called before process_bulk_action() of the view controller
  public function process_bulk_action() {}

  // Optional CRUD
  public function create() {}   // or insert()
  public function read() {}     // or name of item
  public function update() {}
  public function delete() {}

  // Columns
  public function get_columns() {}
  public function get_sortable_columns() {}

  // Statuses, Count and Actions
  public function get_statuses() {}
  public function get_status() {}
  public function get_actions_with_status() {}
  public function get_bulk_actions_with_status() {}

```


### WPDKListTableItemStatuses

This is a utility class that provides a guide line and the default common statues

```php
<?php

  // Default standard statuses
  const ALL     = 'all';
  const PUBLISH = 'publish';
  const DRAFT   = 'draft';
  const TRASH   = 'trash';
```

### Typical scheme

Usually you'll have

1. Single class item
2. Model data class
3. List table view controller
4. Single new/edit view

For example, if you have manage a books you'll have

1. Class `Book` - file `book.php`
2. Class `BooksModel` - file `books-model.php`
3. Class `BooksListTableViewController` - file `books-listtable-viewcontroller.php`
4. Class `BookEditView` - file `book-edit-view.php`


