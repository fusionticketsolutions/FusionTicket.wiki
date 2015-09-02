Fusion Ticket uses, at the moment, 2 ways to show this information to the user. 

  -The administration and Control section uses a PHP based views
  -The shop and POS section uses Smarty based views. 

Both are also different in the way they get the information from the system. With Smarty the templates are asking the needed information from the fusion ticket system and with the PHP based views the system tells which information is available and shows the view.
  
We need to decide if this is the correct way for all the sections we have. 
  
Basically I think that only the administration section needs to have a PHP-based system. But it makes it different from the other. 
  
The Control section needs to be converted to the Smarty system 
