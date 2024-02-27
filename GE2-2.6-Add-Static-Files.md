# Ryan Fuller
# Adding Static Files

## Static File Directory
* Make a directory called "static" in the portfolio folder. 
* Create a folder called "images" inside the static folder. 
* Add the UCCS logo image found here: [UCCS Logo](https://brand.uccs.edu/sites/g/files/kjihxj1416/files/inline-images/uccs-signature-email.gif) 
* Name this file "uccs_logo.gif"

Upon completion the directory should look like the following image: 

![2 6 part 1 add uccs image](https://github.com/CS3300-codeTeam6/CodeBase/assets/143020119/5f6902ee-73b5-4a6e-a141-ef3e0dec30a2)

## Ensuring Django can find these Static files
* Update the "settings.py" file at the top with the following code: 

```python
import os 
from pathlib import Path
```

### Near the bottom of the settings file, we need to tell Django where to find the folder path. 

* We will change the "STATICFILES_DIRS" variable to contain the following code: 
 
![2 6 settings changes static path](https://github.com/CS3300-codeTeam6/CodeBase/assets/143020119/93957adf-20da-4513-b741-98da473e9ee5)

## Add the UCCS image to the base template
* In the base_template.html file replace the line:  
``` html
<a class="navbar-brand" href="#">Navbar</a>
```

* with the following code:  
``` html
<img src="{% static 'images/uccs_logo.gif' %}"> 
```

## Check your work
* reopen the http://127.0.0.1:8000/ to check for the logo image. 
* The image should display like this: 
![2 6 image output](https://github.com/CS3300-codeTeam6/CodeBase/assets/143020119/fb57f32d-c8e6-4074-8e3a-37188ae5acdd)


## Version to new sprint01 branch on Github
use the commands:   
```bash
 git checkout -b sprint01  
 git add .  
 git commit -m "2.6 Added Static Files"  
 git push origin sprint01  
```

## Merge the sprint01 to the main branch
```bash
git checkout master  \  
git merge sprint01  \  
git push origin master  
```

## Tag the new commit
```bash
git tag GE02 \  
git push origin GE02  
```

****