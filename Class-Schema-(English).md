|**Name**|**Type**|**Description**|**ETC**|
|--------|--------|---------------|-------|
|id|ObjectId|id||
|name|String|class name|required, unique|
|created|Date|createdTime|default:Now|
|teacher|ObjectId|teacher's id|ref:"UserSchema"|
|listener|Array[ObjectId]|listener's array||
|point|Number|points to take a class|min:0, max:50|
|classType|String|type of class|required|