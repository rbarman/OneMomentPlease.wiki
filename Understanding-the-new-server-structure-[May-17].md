This guide will encompass : 
* New Server Structure
* Config file
* Express routing
* How to add new Endpoints with express routing
* Restricted Endpoints

### New Server Structure
* All server related files will remain in the ```api/``` folder. We are ultimately making a restful api so it would make sense to put all related files in an ```api/``` folder
* ```server.js``` is located in ```api/``` 

 --> Start the server with ```node api/server.js``` or ```npm start``` (I have created this npm script in ```package.json```)
* This folder also contains ```config.js``` and ```routes/``` which are critical elements of our api.

### Config file
* ```config.js``` will contain all of our passwords or accounts names.
* ```config.username= "Rohan";``` sets a username field to 'Rohan'.
* To let other files get access to the config file and all of the properties we set, we must ```require``` it. 

   --> On ```server.js``` I do ```var config = require('./config');``` 

   --> Make sure to set the right file path to ```config.js``` in relation to the file we are working on. 
* Eventually ```config.js``` will have very confidential information. So we have to just add ```config.js``` to our ```.gitignore``` but make sure we have the same content in our own ```config.js```. This way we can keep this repo public while keeping our personal information private

### Express Routing
* ```api/``` has ```route/```
* Each file in ```route/``` will contain a file that represents an api endpoint. The folder is called route because we are essentially routing the server to an endpoint.

 For example ....
* ```users.js``` will represent the user endpoint. 
* ```server.js``` has ```routes.users = require('./route/users');```
 
   --> This is exposing the actual code that routes to the users endpoint on ```server.js```
* ```server.js``` has ```app.get('/User/Profile', routes.users.getProfile);```

   --> When server gets a GET request to /User/Profile, it will call ```routes.users.getProfile()``` which is ```getProfile()``` method in ```route/users.js```. 

Once again we are routing the the request from server to the endpoint code. This way our ```server.js``` file is sleeker and easier to maintain.

### How to add new endpoints and methods via express routing?
* Let's say we want to add a new endpoint for groups of people and we want a method to simply get a group's information

1. Create a file for the endpoint : 

   --> Create  ```group.js``` in ```apis/route```. This file will now store all methods related to the group endpoint.

2. Write the methods for the endpoint : 

   -->In ```group.js``` write a method getInfo() like so : ```exports.getInfo = function(req,res) {}```

3. Server needs access to our newly created file  : 

   --> In ```server.js``` do ```routes.group = require('./route/group');```

4. Add the routing on server side when server gets the appropriate request. : 

   --> In ```server.js``` do ```app.get('/Group/Info', routes.group.getInfo);``` (We are assuming that client sends a GET /Group/Info to get info on a group)

**Ultimately express routing means that when the server receives a request, it will route or direct that request to an appropriate  file to handle that request**

### Restricted Endpoints
* There will be some endpoints that are restricted. One must need proper authentication for access. 
* For example, we will not allow a user to execute ```GET /User/Profile``` unless he is authenticated / logged in.
* My current way of authentication is with json web tokens. 
* ```server.js``` restricts it by ```app.get('/User/Profile',expressJwt({secret : secret}), routes.users.getProfile);``` 
* the actual implementation of a json web token is not important to know as expressJwt abstracts it away for us. Ultimately it will let us know if the user is sending a request with a valid or invalid token. 
* So something like ```DELETE /Group/Person``` which would delete a person from a group would need to be restricted and we would have to do ```app.delete('/Group/Person', expressJwt({secret : secret}),routes.group.deletePerson);```


