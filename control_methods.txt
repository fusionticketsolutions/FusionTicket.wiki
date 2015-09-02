As we want everything to be simple and editable to be easier we are looking at making a lot of stuff apart from specific page logic in the necessary controllers.

Controller Logic will work its way out, we start at the top like so:

..........................Controller.php......................................... 
         
AdminController.php........ShopController.php........SalesController.php    

specific_controller.php....specific_controller.php...specific_controller.php   
  
As above global calls go in Controller.php

Calls for all Admin go in AdminController.php etc... and then each Section Controller can have its own more specific calls and functions per action

A controller would look like so:
<code>
 <?php 
 class ThisController extends ShopController {
 function act_index(){
 } 
 function act_logout(){
 //Logout logic here
 } 
 } 
 ?>
</code>
