From experience we would like to see a fully OOP system, based on other popular frameworks but cut down a lot for our needs.

How I see this:
<code>
 User Request:  http[s]://site[/module[/Controler[/action[/params]]]]
 The system looks up the right controller
 In the controller we have the action function with the logic.
 After that the page is rendered the view shows the information.
</code>

  *'''site'''   = the used domain like <nowiki>www.lumensoft.nl or www.fusionticket.org</nowiki>
  *'''module''' = Can be one of the next four names:
    **''shop''    = the main fusion ticket front end (default)
    **''pos''     = The POS front end of Fusion Ticket
    **''control'' = The front end for the ticket taker
    **''admin''   = The back end of the system
    **''install'' = Helps you install and configure the program.
  *'''Controller'''  = This tells the system which controller needs to be loaded within the chosen section.
  *'''action''' = The method within the section thats needs to be called
  *'''params''' = Are the values needed to execute the action. 

----
The modules will be four script files named shp.php, posconfiguredprogram.php, control.php and admin.php. The only thing these scripts will do is include the corresponding initialization script init_*.php inside the /includes folder.

Those initialization script are not only for this but will also do the routing or dispatching of the actions through the chosen controller. Because the current way the shop and posconfiguredprogram sectimodulesshopon works there will be a different way to handle those actions and well through the templates like it is now. The Control section also needs to be adapted this way, I think.

By the admin section the controller will be responsible for calling the right action method inside itself. Templates will be used for displaying what the controller ask. 

By the other section the control is totally directed through the templates and the Controller name will be used as template file name.

----

Like I wrote before the init_*.phppos configured program scripts will be the brain or start point of Fusion Ticket. 

After setting the needed auth-level, this script will first load the init.php script, which is responsible for loading the init_config.php, init_common.php and the selected language file; init.php will also handle the authorization before returning.

After loading the basic stuff the init_*.php will load the chosen admin controller or execute the code that is now in the template.php scripts.

----
There will be 3 levels of Controller classes. 

  -The root class (Controller) does nothing more than handling the action. There will be no GUI management inside. It has 2 abstract methods named header and footer and a execute method. This last one will call header first than handle the action and after that the footer method is called. 
    -There are 2 sorts of actions one without a IDnumber and does with this will found by the name of the action. Actions without a IDNumber need to have the prefix "act_" and the others "actID_". The controller will refuse actions that are not correctly used.
  -The next level of controller class (TWeb_Controller) implements a basic GUI control through smarty. When the Header method is called this class will load then header template into smarty and loads the footer template when the method footer is called. The actions can now use the smarty-viewer to display data. All class values will can be executed by the smart template and can be assign by using $this['variable'] = value.
  -The TAdmin_controller class adds the possibility to add a left menu with all the possible admin controller in the the includes/admin folder. By filling a menu array so we can sort this menu list ourselves.
    -The extended classes from TAdmin_control need to load the necessary models to work with it.

