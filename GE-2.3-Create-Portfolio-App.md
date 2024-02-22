# Craig Lillemon
## Step 1 create a branch called Sprint01 with these commands
```bash
git branch Sprint01
git checkout Sprint01
git status
git branch
```

## Step 2 go into directory and start virtual environment
```bash
cd cs3300
cd portfolio
```
### Windows
```powershell
djvenv\Scripts\Activate.ps1
```
## Step 3 run the following command to create the portfolio app.
```bash 
django-admin startapp portfolio_app
```
## Edit your django_project's settings.py file, add your app to the INSTALLED_APPS list and add support for authenticating users:
>  INSTALLED_APPS = [
>  # ...
>  'django.contrib.auth',
>  'django.contrib.contenttypes',
>  'django.contrib.sessions',
>  'django.contrib.messages',
>  'django.contrib.staticfiles',
>  'django.contrib.admin',
>  # Add your app name here
>  'portfolio_app', 
>  ]
>  # Add support for authenticating users
>  AUTHENTICATION_BACKENDS = [
>  'django.contrib.auth.backends.ModelBackend',
>  ]
## Step 4 exit virtual environment and push branch
```git bash  
git add --all
git commit -m “description”
git push --set-upstream origin Sprint01
git status
git log
```
