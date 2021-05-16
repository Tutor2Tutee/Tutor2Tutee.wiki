
|**Name**|**Type**|**Description**|**ETC**|
|----|----|-----------|---|
|id|ObjectId|id|Unique|
|email|String|email address|unique, required, lowercase|
|password|String|password|required, trim|
|nickname|String|nickname|required, unique|
|birth|Date|birthday|default:now|
|point|Number|point|default: 0, min: 0|
|listening|Array|classes that this user LISTENING||
|teaching|Array|classes that this user TEACHING||

