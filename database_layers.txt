 class ShopDB {
    function init ()
    function begin ()
    function commit ()
    function rollback ()
    function lock ($name, $time = 30)
    function unlock ($name)

    function query($query)
    function insert_id()
    function affected_rows()
    
    function query_one_row ($query)
    function fetch_array($result) 
    function fetch_assoc($result)
    function fetch_object($result)
    function fetch_row($result)
    function num_rows($result)
    
    function error()
    function errno()
    
    function quote ($s)
    function escape_string($escapestr )
    
    function freeResult($result) 
    function close($result)
    
    function FieldList ($TableName, $prefix = '')
    function FieldExists ($tablename, $Fieldname)
    function TableList ($prefix = '')
    function TableExists ($tablename)
    function DatabaseUpgrade($Struction)
    function Upgrade_Autoincrements()
    }
