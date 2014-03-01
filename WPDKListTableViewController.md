### Overview

The `WPDKListTableViewController` is an extension of WordPress `WP_List_Table`. In the WPDK environment the view is separated by the data model. In WordPress `WP_List_Table` combine view and data.

### Subclass WP_List_Table

So, the `WPDKListTableViewController` starts subclassing the `WP_List_Table` WordPress class. A simple skeleton for your own List Table view controller is

```php
<?php

class MyListTable extends WPDKListTableViewController {

### WPDKListTableModel

### WPDKListTableItemStatuses
