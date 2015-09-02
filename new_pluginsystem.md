====== Using FusionTicket plugins ======
In Beta6 we started implementing our own real plugin system. Before that we already had plugins for payment and shipment handlers and for creating reports, imports and exports.
The pluginsystem that we are explain here is a new method of extending the administration sections, frond-end (smarty based pages) or just extend some functionalities.
===== What tasks can it do =====
The following task can now be execute by our plugin system. More tasks are being added when needed.
  * extending admin system with new tabs.
  * adding new configuration options
  * database structure extending
  * administration access control
  * event publication control
  * extending smarty with new blocks and functions
  * allow access trough json calls
  
  * manipulate how the barcodes are shown
  * changing the order description for payment handlers
===== Calling plugin functions from within PHP =====
The only function you need to know is:
<php>Plugin::call('functionname',[arguments . . .] );</php>

Depending on the information you want the plugin function to return you need to prefix the functionname with the following prefixes: \\

  * ''update'' or short code '_' \\ This call will expect at least on argument that will be updated and returned.
  * ''is'' or short code '%' \\ Will return true or false (default is false); loops trough all the enabled plugins. 
  * ''check'' or short code '!' \\ Will return true or false (default is true); returns directly as soon as on of the called plugin-functions returns false.
  * ''list'' or short code '?' \\ Returns an array with all results from the called plugin-functions.
  * ''read'' or short code '*' \\ Returns the result back from the first called plugin-function that does not give a empty result.
  * ''do'', short code '_' or none \\ Returns a string based on the returning strings of the calling plugin-functions.
===== Calling plugins in the smarty templates =====
You can call plugins-functions as smarty-function or smarty-block. The way how the plugin-function is prefixed will determind of it is a smarty-block or smarty function. Read below for the explanations.\\ 
To use them use:\\
<html>{plugin->functionname [parameters]}</html> for normal functions.\\
or \\
<html>{plugin->functionname [parameters]}
   . . . 
{/plugin->functionname}</html> for block calls.\\
====== Building a new plugin ======
Our plugins are stored in the folder //includes/plugins/ // and need to have the prefix ''plugin.'' and the name of the plugin. The pluginname can exist only of alfanumberic chars or _. \\ This name is also used in the classname of the plugin together with the prefix ''plugin_''. 

===== basic plugin class structure =====
every plugin is based of the class **baseplugin** this class has the basic functions and variables defined to be setup a basic plugin. You can override those in your own plugin for your own purpose.

<php> abstract class basePlugin { </php> \\
  * <php>public $plugin;</php> \\ - will store the main model.plugin object. \\ 

  * <php>public $plugin_info = null;</php> \\ - Your plugin's full name. Required value. \\ 

  * <php>public $plugin_description = null;</php> \\ - A full description of your plugin.\\
  
  * <php>public $plugin_myversion = null;</php> \\ - Your plugin's version string. Required value.

  * <php>public $plugin_author = null;</php> \\ - Your name.


  * <php>public $plugin_email = null;</php> \\ - An email address where you can be contacted.

  * <php>public $plugin_url = null;</php> \\ - A web address for your plugin.

  * <php>public $plugin_actions = array('install', 'uninstall', 'upgrade', 'priority', 'smarty', 'named');</php> \\ - This property tells the plugin manager (model.plugin class) what to do/allow with this plugin. //See below for a discription of those actions.//

  * <php>public $plugin_enabled = true; </php> \\ - This value tells the plugin manager of this plugin can be used or not.

  * <php>public $isInit = false;</php> \\ - This flag will be set by the plugin manager when the plugin is initialized.

  The following functions can be override in your own plugin.

  * <php>public function init() {$this->isInit = true;} </php> \\ -  this function allows your plugin to set itself up, include any necessary API's, declare or hook events, etc. // Please not that the session is not setup when this is called. //

  * <php>public function config(& $config) {return $config;} </php> \\ - returns an array of default configuration name/value pairs. 

  * <php>public function getTables(& $tbls) {} </php> \\ - This method can be override to allow manipulate the database structure to allow new tables and fields.
  
  * <php>public function install() {return true;} </php> \\ - This method will be called when the user click's install in the plugin manager screen. This allows you to config some values etc. or fill the database with basic values etc.

  * <php>public function upgrade( ) {return true;} </php> \\ - This callback is executed after the normal schema upgrade process has executed. \\ This gives your plugin the chance to convert or normalize data after an upgrade.

  * <php>public function uninstall() { return true;} </php> \\ - This callback is executed after the normal uninstallation process, and should handle such operations as reverting database schemas, removing unnecessary data, etc. \\ This callback should be used only if Mantis would break when this plugin is uninstalled without any other actions taken, as users may not want to lose data, or be able to re-install the plugin later.
 
<php>}</php> 
==== Setting the plugin actions ====
You can tell the plugin manager which basic tasks the plugin can execute. The following actions can be used in the array:
  * ''install'' \\ Allows the user to install this plugin manually. When it is not added the plugin will be installed automatically.  
  * ''uninstall''  \\ When added the user can manually remove this plugin. Otherwise it will stay installed. // This will only be enabled when also the ''install'' action is enabled. //
  * ''upgrade'' \\ This gives the user the option to manual upgrade the plugin, otherwise the plugin manager will do it automatically. The plugin will be disabled until the plugin is up-to-date.
  * ''priority'' \\ In some cases you want to enable give the user the option in which sequence the plugins are loaded. // A high value will be loaded first. //
 
  * ''smarty'' \\ When your plugin has smarty template extensions then you need to enable this action. This will scan the plugin for new smarty-functions and -blocks. And make them available to smarty. \\ The prefix for the method for a smarty-function is ''smartyFunction'' and the prefix for the smarty-block method is ''smartyBlock''.  
  
  * ''named'' \\ Do you want to be able to call methods from outside FT using JSON then you need to enable this option. This action enables the json controllor to have access to this plugin. The prefix that is used for this kind of calls are restriceted to ''action''. 
===== Extending FusionTicket =====
The following section will explain how to extend the system.
==== Basic function calls ====
  * <php>function doSessionStarted();</php> \\ This method is called just after the session is started.
  * <php>function doPageload($view);</php> \\ This is called just before the pages are rendered.
  * <php>function doPageFinish($view);</php> \\ This is called just after the page is shown.
  * <php>function updateValutaConversion((array) $value);</php> \\ with this you can change the valuta to an other currency. \\ You should return an array with the currency and the valutacode.

==== Adding administration menu pages ====
  * <php>function UpdateMenuItems($menu_items, $section);</php> \\ This method allows you to add menu items to the left-side menu box. You should add the method below to support the new menu item.
  * <php>function readMenuitemView($MenuName, $section);</php> \\ This method should be added for every new menu item you have created and should return a viewclass extended from the adminview class. Otherwise the user will get an access denied error message. 
 
==== Adding administration tab's ====
Not every menu view can handle this jet. Only the //Index//, //Orders//, //Search//, //statistics//, //Handling//, //Templates// and //Utilities//. Others can be done later.

  * <php>function update[viewClassName]_Items($tabItems);</php> \\ This method allows you to add a new tabpage to one of the main menu views. 
  * <php>function update[viewClassName]_Actions($ACLresources);</php> \\ This method is not yet implemented fully. But should be used to give access control to the used actions.
  * <php>function check[viewClassName]_Draw', $tabIndex, $viewclass);</php> \\ This method is to control your new tabpage. Return true when the action is handled correctly.
  * <php>function check[viewClassName]_Execute', $tab-1, $this);</php> \\ When you need to execute some code without showing something on the screen. Like reports etc. then you need to handle this inside this method. Return true when the action is handled correctly. //Please note that not every view has an execute handler working yet.//
  * <php>function doView[viewClassName]_Form', $view, $data, $model[, $main]);</php> \\ To extend view forms you can use from RC2 this event to enable plugins to extend a form.
==== Creating ACL access control ====
  * <php>function isACL();</php> \\ Checks of the ACL structure is valid loaded.
  * <php>function updateRolesACL($roles);</php> \\ marge the list of valid roles with the given roles.
  * <php>function doAddACLResource($resource, $role );</php> \\ Add right for a special resource to a role. A role can be admin, posuser, tickettaker etc.
  * <php>function isAllowedACL', $role, $resource );</php> \\ This method should test of the given role has the rights to execute the given resource. Returns true or false.

==== Manipulate event publishing ====
  * <php>function checklEventPublishing( (Object) $event, $newStatus);</php> \\ This method is called just before the event status change is saved. Returns true when the change is allowed.
  * <php>function isEventPublishCalc( (Object) $event, $stats);</php> \\ This method is called twice once where $event is false; to calculated the statistics and for every event that is published. Returns true when the event can be published.
  * <php>function readEventPublishShow();</php> \\ When an event can't be published, this method should give a message about why it is not allowed.

==== Extending the model classes ====
From RC2 you can also extend some basic functions of all the model classes. The following functions have now a plugin call before and after it executes:
Insert, Update and Delete.
The first function needs to return true when the insertion is allowed otherwise the function needs to call <php>model::_abort('reason'); </php> and returning false;
The second is called when the action was executed correctly. After doing the task this function should return false; when there was a problem or return the $id;
 
  * <php>function checkModel[classname]BeforeInsert($model, $exclude);</php>
  * <php>function updateModel[classname]AfterInsert($id, $model, $exclude);</php>
Are called before and after a record is inserted into the database. 

  * <php>function checkModel[classname]BeforeUpdate($model, $exclude);</php>
  * <php>function updateModel[classname]AfterUpdate($id, $model, $exclude);</php>
Are called before and after a record is Update is done on the database. 

  * <php>function checkModel[classname]BeforeDelete($model);</php>
  * <php>function updateModel[classname]AfterInsert($result, $model);</php>
This last set of function will be called before and after a record needs to be removed from the database.
==== Manipulate order handling ====
  * <php>function checkOrderCreate($this);</php> \\ This method is called just before an order is saved to see of all data is correctly filled. Returns true when all is correct and the order can be saved.
  * <php>function checkOrderStatusChanged($order, $new_status, $dont_do_update);</php> \\ This method is called everytime a order status is changed.

=== Your own barcodes ===
  * <php>function updateOrderEncodeBarcode($barcode, $order, $ticket);</php> \\ This method allows you to change the way the barcode is generated. You need to have a Decoder method as well to get a valid barcode back. \\ //A valid barcode is a string of 16 chars; 8 for the ticket_id and 8 for a random generated hex code. //
  * <php>function updateOrderDecodeBarcode($codebar);</php> \\ This method will decode back the generated barcode to a valid barcode. \\ //A valid barcode is a string of 16 chars; 8 for the ticket_id and 8 for a random generated hex code.//

=== Config your order discription to the payment handler ===
  * <php>function updateOrderDescription($orderDescription, $order); </php> \\ With this method you can change the payment Description to the payment handler.

==== Extend discount management ====
 plugin::call('doDiscountUsed',$this, count($this->places)); 

==== Json call management ====
From within Javascript you also can access the plugin system directly. Calling //json.php// and use 'page' property to tell the system what action or event should be called. You can only call plugin events in a specific plugin. Therefor in the you need to tell which plugin and action should be executed separated with a slash. \\ For this you need to call something like: \\ \\
''
jQuery.getJSON( "json.php", { page: "Pluginname/ShowPlacemap" }, function(json){ $("#placemap").html(json); } );
''            

In the plugin it self you need to enable the action 'named' to be allow json calls to be executed.

To handle the event you use an different prefix named ''Action''. In the above example the event should be look like: \\ \\
''
function actionShowPlacemap($Controller) {
	  echo json_encode("test string");
          return true;
	}
''
The event that is called by trough json should be return true or false. When false is returned FT will generate an json error message. Otherwise you need to handle the json return echo directly within the event it self, like above.