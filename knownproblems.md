====== Known Problems ======
These listed problems are known to us but you can change them yourself by following the answers below:

===== PHP Configuration =====
Some known problems can occur due to various PHP configurations.
<note tip>
  * The solution to most of them is renaming **_.htaccess** file to **.htaccess**.
  * Some web servers will not read **.htaccess**; in this case, edit the config file:
    *//.../includes/config/init_common.php//
</note>
            

===== Register globals =====
For security reasons this php flag should be off.
<note tip>\\ 
  * Install will produce a warning if it detects it is on.
  * If renaming **_.htacess** did not solve the problem then remove these two lines: 
<code>echo "Set register_globals to OFF please.  Bye."; 
exit;</code>
</note>

===== Blank screen =====
If you see a blank screen instead of the install page, your php is an older version and is not displaying the errors. 
<note tip>
  *Update to a newer php version.
</note>

===== Headers already sent =====
This error displays because you have entered an extra whitespace in a file, usually in //…/init_common.php//.
<note tip>

  * Edit this file and remove everything before the <?php at the beginning and after ?> at the end.
  * Some editors will insert a blank line even if you do not, in this case try another editor.
</note>

=====  Service is temporarily unavailable =====
This may be an installation bug.
<note tip>
  *Check the database table "ShopConfig". The field "status" must be set to **ON**. 
</note> 

===== Variables not found / Windows Apache =====
Some problems with "EasyPHP" have been noticed, missing variable errors are noticed sometimes.
<note tip>
  *We recommend you use "XAMPP" instead over "EasyPHP" or "mowes".
</note>

----
 
[[install|[<< Back to Installation]]]

[[start|[<< Back to Main Page]]] 