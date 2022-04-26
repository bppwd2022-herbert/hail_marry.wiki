user has many items through roles?

if @user.item.nil?

Models need foreign keys

Users
> user has_many items
> user has_one account_history, through items

Items
> items belongs_to user
> items has_one item_history, through user?

user_histories
> user_histories belongs_to user
> > return_date:date
> > rented_date:date

item_histories?
> item_histories belings_to items?
> > return_date:date?
> > rented_date:date?
