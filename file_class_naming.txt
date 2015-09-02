Before we start coding we need some common ways to name the extensions of the new MCV files and classes.  

Checking the files now in the beta5 branch, there are different ways of naming the class files.

  -The include/admin section file names are *View.php 
  -The help classes/filenames for smarty are named *_Smarty.php
  -The model files have only the table name as filename.
  -The admin import/export classes are named import_*.php or export_*.php
  -The external payment methods are named PM_*.php
  -The shipment methods are named SM_*.php
  -The classes belonging to pdf creation start with class.*.php.
  -The initialization files are named init_*.php

----

My idea and suggestion is to create one default way of naming the files and classes. I have used the idea from smarty. 

First, all file names will be lowercased this will fix the problem on some Linux servers who automatically lowercase filenames. 
  -The filenames for base classes will start class.*.php
  -The filenames for model will start with model.*.php
  -The filenames for controllers will be named ctrl.*.php
  -The filenames for specific views will be named view.*.php
  -The filenames that are be used to interface with smarty will be named smarty.*.php
  -The init files will be changed to init.*.php
  -All other filenames will be changed as needed.

