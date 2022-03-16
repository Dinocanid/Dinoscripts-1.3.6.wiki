Requires: Database Math

## Step 1
Go to phpMyAdmin, (prefix)_users, and create a new column with this info:

* **Name:** bank
* **Type:** int
* **Length/Values:** 11
* **Default:** As defined 0
* Check the null box

## Step 2
Create a file named bankcontroller.php in ".../controller/main/" and add the following contents:
```php
<?php

namespace Controller\Main;
use Resource\Core\AppController;
use Resource\Core\Registry;

class BankController extends AppController{

    public function __construct(){
        parent::__construct();	
    }
	
	public function index(){
        $mysidia = Registry::get("mysidia");
	}
}
```

Next, make a new file called bankview.php in ".../view/main/" with the following contents:
```php
<?php

namespace View\Main;
use Resource\Core\Registry;
use Resource\Core\View;

class BankView extends View{
	
	public function index(){
	    $mysidia = Registry::get("mysidia");
		$document = $this->document;
	}
}
```