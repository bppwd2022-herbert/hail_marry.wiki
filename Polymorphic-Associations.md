Users
> has_many rentals
> 
> has_many :rentables :through rentals
> 
> has_and_belongs_to_many roles

Vans
> has_many :rentals, as :rentable

Items
> has_many :rentals, as :rentable

Books
> has_many :rentals, as :rentable

Roles
> has_and_belongs_to_many users

Rentals* thing:string

> belongs_to :user 
> 
> belongs to :rentable, polymorphic: true