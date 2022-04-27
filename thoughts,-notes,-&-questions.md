user has many items through roles?

if @user.item.nil?

Models need foreign keys

Users
> user has_many items
> user has_one account_history, through items
> user has_and_belongs_to_many 

Items
> items belongs_to user
> items has_one item_history, through user?

Roles
> roles has_and_belongs_to_many users

user_histories
> user_histories belongs_to user


????????????????????????????????????????????

item_histories
> item_histories belings_to items
> > return_date:date

> > rented_date:date

