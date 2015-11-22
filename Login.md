POST /auth.php
==============

 * cookies don't need to be sended
 * but form variables:
 * username
 * password
 * stay_logged_in=true
 * format=json

response: JSON
==============

 * "status":true (if login successful)
 * "id":" ...
 * "myimages":" ...
 * "username":" ...