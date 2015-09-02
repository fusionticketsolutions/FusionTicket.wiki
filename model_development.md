Fields can have the following type flags:

'#' (Model::MDL_IDENTIFY); Tell's the model class that the value is a Identifier variable and should not be in the update query.

'$' (Model::MDL_SERIALIZE); The content of the variable is being serialized before the value is stored into the db. This is used to store the configuration settings.

'*' (Model::MDL_MANDATORY); The value is required.

'=' (Event::MDL_SUBREQUIRD); this is used in the Event and Handle model to set requirement after an spacial action. 

'~' (Model::MDL_NOQOUTE); To prevent adding quotes before saving a value to the database. This can be handy when you add SQL statements inside the value. like setting a date or so.

'-' (Model::MDL_SKIPSAVE); This value will never saved to the database. You should do something useful your self.

'^' (Model::MDL_FILE); this value is a value coming from an file input type. (Not sure of it is working)

'@' (Model::MDL_ARRAY); A String  should be conformed to an array before saving. This should be together used with a 'MDL_MANDATORY' to save it.

'+' (Event::MDL_MAINSYNC); the values with this flag should be synced with other sub event records of a main event record.