## Tandon Jenkins
## Step 1: Create Virtual Environment
- Create a virtual Enviorment in the terminal
```bash
python3 -m venv djvenv
```
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/3c7427f4-57f1-4fc7-b4b2-6d615893703f" width="400">

### Output: 
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/eac09312-a3f8-4cd7-bfea-97fdfc385699" width="300">

## Step 2: Activate the Environment
- activates the virtual environment
```bash
source djvenv/bin/activate
```
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/216a3cb9-c7ae-4e00-9fe9-c05ddcb25043" width="600">

### Output: 
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/eac09312-a3f8-4cd7-bfea-97fdfc385699" width="300">

## Step 3: Install Django
- Install Django in the venv
```bash
pip install django
```
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/785db7ce-fe31-49e8-8755-a1a45a91853b" width="600">

## Step 4: Create the Django Project
- create a new directory named django_project in your current directory.
```bash
django-admin startproject django_project
```
### Output: 
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/2e5151fc-7cd5-445d-a4cb-4591d154c1de" width="300">

## Step 5: Remove nested Directory
- Remove Django_project so there is only one level of file path for the project
- Command to remove Directory
```bash
mv django_project/manage.py ./ &&
mv django_project/django_project/* django_project &&
rm -r django_project/django_project/

```
### Output: 
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/e56a74b2-f7c8-4d8d-a8c8-b144b3c1456c" width="300">

## Step 6: Run the Server
- Command to start and run the django server
```bash
python manage.py runserver
```
### Output: 
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/c3e38550-3398-482a-80a9-27e1311064b8" width="700">

# (Optional)
## Create a requirements.txt
- A requirements.txt file is a file that contains a list of items to be installed using pip install. Its a common way to help ensure that all developers working on a project are using the same versions of the same packages.
- Command to start and run the django server
```bash
pip freeze > requirements.txt
```
### Output:
<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/92405484/c3e38550-3398-482a-80a9-27e1311064b8" width="400">