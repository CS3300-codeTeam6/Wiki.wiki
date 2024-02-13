# Cole Hajde
# Section 2.4 of GE02

## Open Django_project > urls.py

Add the following:

<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/111904645/500fb9dc-bae1-4e07-9eac-3a6cd6480a21" width="500">

Now navigate to **portfolio_app > views.py** and modify it to match the following:

<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/111904645/fb9f8c27-e9ce-495f-b966-4bffd91fbd2c" width="1000">

Now, **create** a new .py file called “urls.py” in your **portfolio_app** directory and add the following code:

![Screenshot 2024-02-07 101650](https://github.com/CS3300-codeTeam6/CodeBase/assets/111904645/92eb480d-dcb9-40f3-baed-7c941116d19a)

## Running the server

If your server fails to run when using the command:
```bash
python manage.py runserver
```

Verify your file hierarchy is set up correctly. It should look something like this:

![Screenshot 2024-02-07 095807](https://github.com/CS3300-codeTeam6/CodeBase/assets/111904645/52be782d-8f11-4210-bf78-ef489ae97f82)

Go to: http://127.0.0.1:8000/

And you should see an empty page with the words “home page” in the top left.

## **Final Step:**

Return to your **views.py** file in the **portfolio_app directory** and update the code to reflect the following: 

![Screenshot 2024-02-07 102009](https://github.com/CS3300-codeTeam6/CodeBase/assets/111904645/42a2e60e-a384-402b-81e5-af0a5a51c250)

### Note: 
- For now, this will intentionally break your website, so when you return to your page using: http://127.0.0.1:8000

You will now see:

<img src="https://github.com/CS3300-codeTeam6/CodeBase/assets/111904645/f288681b-b144-45af-abbe-7ddd1d60d44b" width="800">

- This will be fixed in section 2.5
