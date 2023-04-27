## v1.2.3 (Under development)
1. `ExpressionMatchingMap` support ambiguous data type expressions, will try to find the correct one by try-catch, if developer correct the order of expressions, will be better performance. For example Oracle's expressions are ambiguous, NUMBER(*,$scale), NUMBER($precision,$scale), NUMBER($precision)
2. `TapTable` added partitionIndex field to allow Connector to configure their own partition index, normally in this case, Connector need split data into pieces by their own. 
3. PDK function `ConnectorWebsiteFunction`, connector provide the website to show monitor page, introduction page, etc. 
4. PDK function `TableWebsiteFunction`, connector provide the website to show a query page for the table, etc. 

## v1.2.2 (Tapdata v2.15)
1. PDK function `CheckTableNameFunction`, connector provide the capability to check whether the table name is legal or not. 
2. PDK function `GetTableInfoFunction`, connector provide the basic table information, like numOfRows, storageSize. 
3. PDK information in `spec.json`, added `authentication` for Alpha, Beta and GA, `tags` for the types of connector. 
4. Added `Log` field into `ScriptOptions` for `ScriptFactory` to create script engines with specified Log which may come from connector's Log instance, like CustomConnector. 
5. Added function `RunRawCommandFunction` , connector provide the capability to run raw database command during batch read. 

## v1.2.1 (Tapdata v2.14)
1. PDK function `GetReadPartitionsFunction`, to enable partition read during batch read. 
2. Provided static "calculateDatabaseReadPartitions" method from DatabaseReadPartitionSplitter to be used in PDK function `GetReadPartitionsFunction` which provided default read partition algrithm. 
3. PDK function `CountByPartitionFilterFunction`, to count by `TapAdvanceFilter` for partition, but this function is not a must have, if not implemented, `QueryFieldMinMaxValueFunction` will be used for partition, this case is used when database count is too slow. 
4. PDK function `QueryFieldMinMaxValueFunction`, to query min/max value by `TapAdvanceFilter`, this is a must have function for partition. 
5. `TapContext` added `Log` field for connector to print logs into web console. 
6. `TapFileStorage` added `openFileOutputStream` and `supportAppendData` methods. 

## v1.2.0 (Tapdata v2.13 and below)
1. Fundamental version.

