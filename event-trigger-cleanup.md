# Social
socialActivitySet
> 		$this->eventTrigger('socialActivity', 'socialActivitySet', array('id_socialactivity' => $id_act));

# SocialClean
socialCleanUser
>		$this->eventTrigger('socialClean', 'socialCleanUser', $opt);

# SocialSandBox
socialSandboxRoot
>	$hook = $this->eventTrigger('socialSandbox', 'socialSandboxRoot', array(
		'type'	=> $type,
		'id'	=> $id
	));


# Content

contenset  
>
	@$this->eventTrigger('content', 'contentSet', array(
		'opt'        => $opt,
		'id_content' => $this->id_content,
	));

# Core
userLogin
>
	if($eventTrigger){
		$this->hookAction('userLogin', $user['id_user']);

		$this->userLoginSuccess = true;
		@$this->eventTrigger('user', 'userLogin', array('id_user' => $user['id_user']));
	}

# User

userSet
>   @$this->eventTrigger('user', $hook, array('id_user' => $this->id_user));

userRemove
>	@$this->eventTrigger('user', 'userRemove', array('id_user' => $id_user));

userAddressBookSet
>	@$this->eventTrigger('user', 'userAddressBookSet', array('id_addressbook' => $this->id_addressbook));


# Business
businessCartTTL
> @$this->eventTrigger('business', 'businessCartTTL');

businessCartUserSet
> 	    $billingName_  = @$this->eventTrigger('user', 'userAddressBookFormat', array('data' => $billing, 'opt' => array('name' => true)));
        $deliveryName_ = @$this->eventTrigger('user', 'userAddressBookFormat', array('data' => $delivery, 'opt' => array('name' => true)));

>	    $adBilling_  = @$this->eventTrigger('user', 'userAddressBookFormat', array('data' => $billing));
	    $adDelivery_ = @$this->eventTrigger('user', 'userAddressBookFormat', array('data' => $delivery));

businessCmdNew
>	
	@$this->eventTrigger('business', 'businessCmdNew', array(
		'id_cart'	=> $opt['id_cart'],
		'id_cmd'	=> $opt['id_cart']
	));
	
businessCmdIncrement
>   $result = @$this->eventTrigger('business', 'businessCmdIncrement', array(
        'id_cart'   => $opt['id_cart']
    ));

businessCmdMail
> $custom = @$this->eventTrigger('business', 'businessCmdMail', array(
		'id_cart'		=> $opt['id_cart'],
		'id_cmd'		=> $opt['id_cart'],
		'mailTo'		=> $mailtTo,
		'mailTitle'		=> $mail->Subject,
		'mailBody'		=> $message
	));

businessStatusGet
>     $custom = $this->eventTrigger('business', 'businessStatusGet', array('data' => $data));

PAGE EDIT.PHP (ADMIN)
>
		$mailSent = $app->eventTrigger('business', 'businessCmdPaymentMail', array(
			'id_cart'		=> $_POST['id_cart'],
			'cartStatus'	=> $myCmd['cartStatus'],
			'newStatus'     => $_POST['cartStatus']
		));
