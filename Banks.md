After some much needed cleanup, here's the bank addon for 1.3.6!

## Step 1
Go to phpMyAdmin, (prefix)_users, and create a new column with this info:

* **Name:** bank
* **Type:** int
* **Length/Values:** 11
* **Default:** As defined 0
* Check the null box


## Step 2
Now we need to create the new functions we'll be using. Navigate to ".../model/domainmodel/member.php" and add this to the list of protected variables:
```php
protected $bank;
```

And then add the following functions:
```php
public function getBank(){
	return $this->bank;
}
	
public function bankDeposit($amount){	  
	if(!is_numeric($amount)) throw new InvalidActionException("Cannot change bank total by a non-numeric value! Click <a href='../bank'>here</a> to return to the bank.");	 
		
	if($amount <= 0) throw new InvalidActionException("Deposited amount must not be empty or a negative number! Click <a href='../bank'>here</a> to return to the bank.");
		
	if($this->money >= $amount){
		$this->money -= $amount;
		$this->bank += $amount;
		$this->save("bank", $this->bank);
		$this->save("money", $this->money);
	}
	else{
		throw new InvalidActionException("It seems that you cannot afford this transaction. Click <a href='../bank'>here</a> to return to the bank.");
		}
}

public function bankWithdraw($amount){	   
	if(!is_numeric($amount)) throw new InvalidActionException("Cannot change bank total by a non-numeric value! Click <a href='../bank'>here</a> to return to the bank.");
		
	if($amount <= 0) throw new InvalidActionException("Deposited amount must not be empty or a negative number! Click <a href='../bank'>here</a> to return to the bank.");
		
	if($this->bank >= $amount){
		$this->bank -= $amount;
		$this->money += $amount;
		$this->save("money", $this->money);
		$this->save("bank", $this->bank);
	}
	else{
		throw new InvalidActionException("Bank total cannot be negative! Click <a href='../bank'>here</a> to return to the bank.");
		}
}
```

## Step 3
Create a file named bankcontroller.php in ".../controller/main/" and add the following contents:
```php
<?php

namespace Controller\Main;
use Resource\Core\AppController;
use Resource\Core\Registry;

class BankController extends AppController{

	public function __construct(){
		parent::__construct("member");	
	}
	
	public function index(){
		$mysidia = Registry::get("mysidia");
		
		if($mysidia->input->post("deposit")){
			$amount = (int)$mysidia->input->post("amount");
			$mysidia->user->bankDeposit($amount);
			return;
		}
		if($mysidia->input->post("withdraw")){
			$amount = (int)$mysidia->input->post("amount");
			$mysidia->user->bankWithdraw($amount);
			return;
		}
	}
}
```

Next, make a new file called bankview.php in ".../view/main/" with the following contents:
```php
<?php

namespace View\Main;
use Model\DomainModel\Member;
use Model\DomainModel\MemberNotfoundException;
use Resource\Core\Registry;
use Resource\Core\View;
use Resource\GUI\Document\Comment;
use Resource\GUI\Document\Paragraph;
use Service\Builder\FormBuilder;

class BankView extends View{
	
	public function index(){
		$mysidia = Registry::get("mysidia");
		$document = $this->document;
		$document->setTitle("The Bank");
		$document->add(new Comment("<hr>"));
		$bank = $mysidia->user->getBank();
		$cash = $mysidia->user->getMoney();
		
		if($mysidia->input->post("deposit")){
			$document->setTitle("Transaction Successful!");			
			$document->add(new Comment("You've just deposited {$mysidia->input->post("amount")} {$mysidia->settings->cost} to your bank account. <br/><br/>"));
			$document->add(new Comment("You'll be redirected back to the bank page within 3 seconds. Click <a href='../bank'>here</a> if your browser does not automatically redirect you."));
			$this->refresh(3);
			return;
		}
		
		if($mysidia->input->post("withdraw")){
			$document->setTitle("Transaction Successful!");
			$document->add(new Comment("You've just withdrawn {$mysidia->input->post("amount")} {$mysidia->settings->cost} from your bank account. <br/><br/>"));
			$document->add(new Comment("You'll be redirected back to the bank page within 3 seconds. Click <a href='../bank'>here</a> if your browser does not automatically redirect you."));
			$this->refresh(3);
			return;
		}
		
		if ($bank == 0){
			$document->add(new Comment("<h2>Current Balance: 0 {$mysidia->settings->cost}</h2>"));
		}
		else{
			$document->add(new Comment("<h2>Current Balance: {$bank} {$mysidia->settings->cost}</h2>", FALSE));
		}
		$document->add(new Paragraph);
		
		$bankForm = new FormBuilder("bankForm", "", "post");
		$bankForm->buildComment("Amount: ", FALSE)
			->buildTextField("amount", FALSE)
			->buildButton("Deposit", "deposit", "submit")
			->buildButton("Withdraw", "withdraw", "submit");
		$document->add($bankForm);
	}
}
```