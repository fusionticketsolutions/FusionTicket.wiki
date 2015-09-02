 class BaseModel {
   public $id;
   public $searchCols;
   protected $idName;
   protected $tableName;
   protected $columns = array();
   
   function __construct($table_name, $id_name, $columns, $id = '')
   function __get($key)
   function __set($key, $value)
   
   function select($id, $column = '')
   function replace()
   function insert($cmd = 'INSERT INTO')
   function update()
   function delete()
   function postLoad()
   function getLoad()
   
   function load($arr)
   function quoteColumnVals()
   function checkvalues(): array of errors                
   }
