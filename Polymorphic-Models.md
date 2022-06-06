USER
* id_number:integer
* name:string
* e-mail:string
* phone:string

ITEM
* name:string
* description:text
* notes:text

VAN
* year:integer
* vmake:string
* vmodel:text
* notes:text

BOOK
* isbn_number:integer
* title:string
* notes:text
* teacher:string

ROLE
* name:string
* description:text

ROLE_USER
* user_id:integer
* role_id:integer

RENTAL
* condition:string
* return_date:date
* estimate_return_date:date
* rented_date:date
* user_id:integer
* rentable_id:integer
* rentable_type:string

RENTABLE
* rental_id:integer
* rentable_id:integer
* rentable_type:string