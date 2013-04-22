## Core

kodeineInit()
> Executé à la fin de la séquence d'INIT de kodeine


## User

userLogin($id_user)
> Le hook est déclenché que lorsque l'on a une identification (hors session/cookie)

userInsert($id_user)  
> IN $id_user le USER qu'on vient de créé  

userUpdate($id_user)
> IN $id_user le USER qu'on vient de mettre à jour  

userRemove($id_user)
> Déclenché quand on kill un user (en fait set is_deleted=1 — Plus de DELETE)


## Business

businessCartTTL()  
> OUT un nouveau TTL


userAddressBookFormat($addressBook, [$opt])  
> IN $addressBook : userAddressBookGet()  
> IN $opt: name=>true // ne retourn que le nom

businessCmdNew($id_cart)  
> IN $id_cart

businessCmdIncrement($id_cart)  
> IN $id_cart

businessCmdMail($id_cart, $mailTo, $subject, $message);  
> IN   $mailTo = array d'email  
> OUT  array('mailTitle', 'mailBody')  

businessStatusGet($data);  
> IN  $data = array de la liste des status  
> OUT nouvelle array de la liste des $IN  (doit comprendre $IN, pas de merge)

businessModePaymentGet($data)  
> IN  $data = array de la liste des type de réglement   
> OUT nouvelle array de la liste des $IN  (doit comprendre $IN, pas de merge)

businessCartDeliveryStatus($data)  
> IN  $data = array de la liste des status  
> OUT nouvelle array de la liste des $IN  (doit comprendre $IN, pas de merge)

businessCmdPaymentMail($id_cart, $oldStatus, $newStatus)
> $oldStatus <> $newStatus


## Content

contentSet($id_content, $opt)
> IN $opt est l'array $OPT envoyé à la fonction contentSet
> IN $id_content est l'ID updaté/créé


## Social

socialActivitySet($id_socialactivity);
> Déclenché quand une nouvelle activité est créée

socialCleanUser($opt)
> Déclenché dans socialClean::socialCleanUser()
> IN $opt correspond à $OPT de la fonction ci-dessus

socialSandboxRoot($type, $id);  
> IN $type (le type d'objet content, forum etc...)  
> IN $id de l'object  
> OUT array si la sortie est un array la fonction socialSandboxRoot() retourne cette aarray 
