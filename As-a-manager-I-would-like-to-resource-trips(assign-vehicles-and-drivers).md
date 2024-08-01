SITUATION

In order ot meet the user needs to view all trips available and add drivers and vehicles to them previously set up architecture needs to be leveraged.
Additonally a view for driver viewing a trip can be reused here to save time.

DESIGN

A page for admin to be able to view all trips was created
![image](https://github.com/user-attachments/assets/48604c9f-d492-4f46-8a21-56d9a454c9bf)

From that page they can access the same trip page that drivers can see, however with extra funcionaliy hidden and unavailable unless the role of user is admin
![image](https://github.com/user-attachments/assets/471c79dc-2cd0-42c0-aae0-d4ec585863b0)

DISSCUSSION

Streamline views for a trip
Streamline Admin and Driver controller classes since they both access trip controller in a similar manner
Probably extracting some common funcionality would be good
Add some unit tests to model classes (this is applicable to all model classes not just related to this one). however at the moment they have very little funcitonaly making it not worthwile