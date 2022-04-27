
if @user.item.nil?


Users
> has_many rentals
> 
> has_many items :through rentals
> 
> has_and_belongs_to_many roles

Items
> has_many rentals
>
> has_many users :through rentals

Roles
> has_and_belongs_to_many users

Rentals
> belongs_to user
> 
> belongs to item