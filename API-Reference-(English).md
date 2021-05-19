|URI|METHOD|Description|Parameters|Authentication needed|
|------------|:------:|-----------|----------|:-----:|
|/class|GET|SELECT all classes|None|x|
|/class|POST|MAKE a class|name, teacher, point, classType|O|
|/class/:id|GET|SELECT class that matches id|None|X|
|/class/:id|POST|TAKE a class that matches id|UserID|O|
|/class/:id|PUT|UPDATE a class that matches id|UserID|O|
|/class/:id|DELETE|DELETE a class that matches id|UserID|O|
|/user/:id|GET|SELECT a user info that matches id|None|X|
|/user/register|POST|CREATE user account|email, password,nickname, birth|X|
|/user/login|POST|Sign-in user account and response with token|email, password|X|
|/user/auth/:id|GET|authenticate user by sending a email that contains ObjectId|None|X|
||||||


