### Overview

This is a utility class that provides a guide line and the default common statues, usually db record.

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

