### Overview

The `WPDKListTableViewController` is an extension of WordPress `WP_List_Table`. In the WPDK environment the view is separated by the data model. In WordPress `WP_List_Table` combine view and data.

![Graph](https://cloud.githubusercontent.com/assets/432181/2539227/129ab122-b5c6-11e3-8770-6de77d1eef51.png)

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

![Interface](https://cloud.githubusercontent.com/assets/432181/2539684/79f3ead8-b5ca-11e3-8f8d-2951afbe8660.png)

### Process data

You'll use the `process_bulk_action` method to process the post data. The process result can be handle by `action_result` property as show below

```php
<?php
...
$this->action_result = WPXSmartShopStats::init()->insert( $_REQUEST );
```

After this, in `process_bulk_action` of view controller, you can check the `action_result` property and display the right alert (success or error). For example

```php
<?php
...
  // Insert
  case WPXSmartShopStats::ACTION_INSERT:

    // Successfully
    if( false === WPXSmartShopStats::init()->action_result ) {
      ...
    }
...
```



### WPDKDBListTableModel

If your model is a database table you can use the `WPDKDBListTableModel` class. This class is an extends of `WPDKListTableModel`. In practice `WPDKDBListTableModel` is a merge of `WPDKDBTableModel` and `WPDKListTableModel`.

---

> **NOTE WELL** PHP does not allow to inherit from more than one class. So one way to solve the problem is to provide a pointer to the class that you want to inherit. This class, therefore, is as if it were understood in this way: `class WPDKDBListTableModel extends WPDKListTableModel, WPDKDBTableModel {}`

---
                                                                                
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
