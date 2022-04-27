USER
* id_number:integer
* name:string
* e-mail:string
* phone:integer

ITEM
* name:string
* description:text
* notes:text
* condition:string

ROLES
* name:string
* description:text

ROLE_USER
* user_id:integer
* role_id:integer

RENTALS
* return_date:date
* estimate_return_date:date
* rented_date:date
* user_id:integer
* item_id:integer
