# Traduction du Back Office

1. On code comme ça dans le PHP pour aller vite.  
><?php echo $i18n->_('Mon Label') ?>

2. On parse le fichier avec un script depuis le Back Office  
><?php echo $i18n->_('Mon Label') ?>  
> devient  
><?php echo $i18n->__('MODULE_MY_LABEL') ?>  

on stock dans la base de donnée le LABEL + TRADUCTION


3. On prevoit un scritp qui DUMP tout dans un XML pour chaque module + chaque langue