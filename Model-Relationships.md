
if @user.item.nil?

Models need foreign keys

Users
> user has_many rentals
> has_many items :through rentals
> user has_one account_history, through items
> user has_and_belongs_to_many 

Items
> items belongs_to user

Roles
> roles has_and_belongs_to_many users

Rentals
> belongs_to user
> belongs to item