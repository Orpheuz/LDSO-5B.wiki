Technological Architecture

We will build this app using **Ruby on Rails** to access the data, benefiting from the framework's Model-View-Controller architecture, using Rails' Active Record modelling, the layer of the system responsible for representing business data and logic. Active Record facilitates the creation and use of business objects whose data requires persistent storage to a database. It is an implementation of the **Active Record pattern** which itself is a description of an Object Relational Mapping system.
In Rails we can easily generate new controllers, which are responsible for orchestrating the whole process of handling requests in Rails, normally handing off heavy code the **Model**. When it's time to send a response back to the user, the **Controller** hands things off to the **View**.

To manage the view, we will use **Angular.js**, to manipulate and bind the data easily and provide a more dynamic view to the user with RESTful Web API.