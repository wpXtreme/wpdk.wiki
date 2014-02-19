WPDK provides a set of tools to manage Ajax process. 

## PHP subclass

The main class is `WPDKAjax`. You can subclass this class following the skeleton below

```php
<?php
if ( wpdk_is_ajax() ) {

  /**
   * My Ajax Class
   *
   * @class              MyAjaxClass
   * @author             =undo= <info@wpxtre.me>
   * @copyright          Copyright (C) 2012-2013 wpXtreme Inc. All Rights Reserved.
   * @date               2013-09-17
   * @version            1.0.2
   *
   */
  class MyAjaxClass extends WPDKAjax {

    /**
     * Create or return a singleton instance of MyAjaxClass
     *
     * @brief Create or return a singleton instance of MyAjaxClass
     *
     * @return MyAjaxClass
     */
    public static function getInstance()
    {
      $instance = null;
      if ( is_null( $instance ) ) {
        $instance = new MyAjaxClass();
      }
      return $instance;
    }

    /**
     * Alias of getInstance();
     *
     * @brief Init the ajax register
     *
     * @return MyAjaxClass
     */
    public static function init()
    {
      return self::getInstance();
    }

    /**
     * Return the array with the list of ajax allowed methods
     *
     * @breief Allow ajax action
     *
     * @return array
     */
    protected function actions()
    {
      $actionsMethods = array(
        'my_ajax_action' => true,
      );
      return $actionsMethods;
    }

    /**
     * Description
     *
     * @brief Brief
     *
     * @return string
     */
    public function my_ajax_action()
    {
      // Prepare response
      $response = new WPDKAjaxResponse();
      $response->json();
    }
  }
}
```