Users
> has_many rentals
> 
> has_many :things :through rentals
> 
> has_and_belongs_to_many roles

Vans
> has_many :rentals, as :thing

Items
> has_many :rentals, as :thing

Books
> has_many :rentals, as :thing

Roles
> has_and_belongs_to_many users

Rentals
> belongs_to :user 
> 
> belongs to :thing, polymorphic: true