###Models

[[images/class-diagram.png]]

#### GRASP Standards

##### High Cohesion and Low Couplin:

We tried design our class diagram to be as separated as possible, with new entities for almost all substantives that we found. Doing this we keep our objects focused, manageable and understandable.

This helps with low coupling standard as well, even though our design has some coupling due to the semantics of the system.

Examples are the class "Company", that could be an attribute of a Busline, but we decided to make it an entity, the class "ReviewType" that could be an attribute of the review and etc.

##### Indirection:

Examples of indirection standard can be seen in the relations between "BusinemeUser" - Review - Review type and "BusinemeUser" - "Favorite" - "Busline". Delegating an responsibility mediator also helps to support low coupling and cohesion.

##### Information Expert:

Our biggest example of Information Expert is the class Post that handles the information and methods related to posts made by an User about an Busline. Its information and methods could be inside the Busline class but that would lower the cohesion and increase coupling.

##### Polymorphism:

Since all the models inherit the methods of the "BusinemeModel", some of them will stay the same (like save or delete), but some will change implementation for each class context. With this polymorphic operations, we can delegate specific behavior to classes, and even though inheritance will increase coupling, polymorphism  will lower it.   

