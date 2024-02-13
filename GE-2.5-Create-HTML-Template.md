# Ryan Fuller
# Django has configuration options for HTML templates. 
## In this first task we will create templates for our app.
* Create a folder called "templates" in the portfolio app
* you can use the command line or right-click in VS Code or your environment to create new folders and files. 

Here is what the directory should look like after creation:  
![New template and portfolio screenshot](https://github.com/CS3300-codeTeam6/CodeBase/assets/143020119/584c6252-e9c6-4f1e-bb39-0f2da1076236)

* Once the template folder is created, we will create a subfolder named "portfolio_app"
* In this folder we will add two html files. The first will be named "base_template.html" The second will be called "index.html" 

The file "base_template.html" will contain the following html code:  
```{% load static %}

<!DOCTYPE html>
<html lang="en">
 <head>
   <title>UCCS CS Students</title>
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1">
   <title>Bootstrap demo</title>
   <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-4bw+/aepP/YC94hEpVNVgiZdgIC5+VKNBQNGCHeKRQN+PtmoHDEXuppvnDJzQIu9" crossorigin="anonymous">
 </head>

 <body>
   <div class="container-fluid">

     <!-- Navbar-->
     <nav class="navbar navbar-expand-lg bg-body-tertiary">
       <img src="{% static 'images/uccs_logo.gif' %}">
       <div class="container-fluid">
         <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavAltMarkup" aria-controls="navbarNavAltMarkup" aria-expanded="false" aria-label="Toggle navigation">
           <span class="navbar-toggler-icon"></span>
         </button>
         <div class="collapse navbar-collapse" id="navbarNavAltMarkup">
           <div class="navbar-nav">
             <!--  {% url 'index' %}  is defined in url path to dynamically create url -->
             <a class="nav-link active" aria-current="page" href="{% url 'index' %}">Home</a>
             <a class="nav-link" href="#">Menu 2</a>
             <a class="nav-link" href="#">Menu 3</a>
             {% if user.is_authenticated %}
               <a class="nav-link" href="{% url 'logout' %}?next={{ request.path }}">Logout {{user}}</a>
             {% else %}
               <a class="nav-link" href="{% url 'login' %}?next={{ request.path }}">Login</a>
             {% endif %}
           </div>
         </div>
       </div>
     </nav>

       <div class="col-sm-10">
         <!-- add block content from html template -->
         {% block content %}
         {% endblock %}
       </div>
     </div>
   </div>
 </body>
</html>
```

The file "index.html" should contain the following html code:  

![index file creation](https://github.com/CS3300-codeTeam6/CodeBase/assets/143020119/3ba4fff2-2ed3-42fc-95a4-26c7e1e9b493)


## Upon completion we should restart the server to see our changes in effect. 
* Be sure to save these newly created files.
* Restart the server using the "py manage.py runserver" command for Windows machines. 
* Open the server URL at "http://127.0.0.1:8000

In the output, we should see the following:  
![output after templates and server restart](https://github.com/CS3300-codeTeam6/CodeBase/assets/143020119/d78d9b6c-1767-4461-8f4f-2de48652a6d7)

## Reverse Error and Fixes
There was an error resolving the login functionality in the html template. This error was mentioned in 2.4.   
To resolve this issue we need to add the following line to the templates/ portfolio urls.py file right under: path('', views.index, name='index'):   
```html
path('', views.index, name='login'), # Added to fix Reverse error
```
   
The file should now look like this:  
  
![correction to resolve Reverse error](https://github.com/CS3300-codeTeam6/CodeBase/assets/143020119/40dca21b-5eab-43dc-8ad2-ccbd42188c9e)  

## Version your changes!
use the git commands to version these changes.  
```bash
git add .  
git commit -m "2.5 template creation"  
git push origin master
```


