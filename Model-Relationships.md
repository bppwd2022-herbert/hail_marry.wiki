
if @user.item.nil?

Models need foreign keys

Users
> user has_many rentals
> 
> has_many items :through rentals

Items
> items belongs_to user

Roles
> roles has_and_belongs_to_many users

Rentals
> belongs_to user
> belongs to item