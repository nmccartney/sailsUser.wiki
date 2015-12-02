Sails is a Real-time MVC framework built on Node.

The Sails framework was developed by Mike McNeil with the support of Treeline and Balderdash.

Convention-over-configuration philosophy. 

Purposely made to use similar methodologies as other MVC web application frameworks like...
Zend, Laravel, CodeIgniter, Cake, Grails, Django, ASP.NET MVC, or Rails

####Express & Socket.IO
- Express for handling HTTP requests
- Socket.IO for managing WebSockets.
- low-level access to these are available.

#### Waterline - powerful ORM.
- support includes MySQL, MongoDB, PostgreSQL, Redis, and local disk.
- relational model - one-to-many, many-to-many
- multiple associations per-model even across different databases

#### Asset pipeline - Grunt is included in Sails. 
- support includes LESS, SASS, Stylus, CoffeeScript, JST, Jade, Handlebars
- development and production tasks are already configured.
- Gulp instead? Overriding Grunt is possible through sails-hooks.

#### Flexibility
- Generators - adding and overriding in Sails CLI. exp: sails generate model User
- Adapters - for integrating into Waterline. exp: sails-postgres, sails-mysql, sails-mongo
- Hooks - overriding and injecting new functionality

#### Other
- includes CLI tools
- includes Internationalization 
- includes Mocka as test suite