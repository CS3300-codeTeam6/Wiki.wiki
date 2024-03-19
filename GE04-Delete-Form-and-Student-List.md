# Cole Hajde

# Delete Form (Deleting a Project)

This step will show how to delete a project using a button, and a confirmation screen.

Depending on what you are showing within your project detail screen, your project_detail.html might look something like this:

![image](https://github.com/CS3300-codeTeam6/Wiki/assets/111904645/19df2917-c364-436e-afb3-6d6862109a80)

Note the two lines beginning with "<a href=...", those our the buttons that will be used to perform the desired action.

The "**Delete**" button is linked to the ProjectDeleteView through Django's URL dispatcher, using {% url 'project-delete' project.id %} to dynamically generate the URL based on the project's ID.

If you do not have one already, create an html file called something like project_confirm_delete.html.


## Confirming Deletion Intent
Clicking the "**Delete**" button directs the user to a confirmation page (project_confirm_delete.html). This page is rendered by the ProjectDeleteView and includes a form with a CSRF token for security and a submit button that confirms the deletion action.

Your project_confirm_delete.html might look something like this:
![image](https://github.com/CS3300-codeTeam6/Wiki/assets/111904645/3d0b3057-53e5-4b28-91e4-bc6826a7f764)

Now, in your views.py, we need to add a new class to handle this deletion process. This class, 'ProjectDeleteView' will look something like this:

![image](https://github.com/CS3300-codeTeam6/Wiki/assets/111904645/ac07cb5a-0271-4a5d-9e96-1afd42c5a262)

## Processing the Deletion
Upon submitting the confirmation form (clicking, 'yes, delete it'), a POST request is sent to the server. The ProjectDeleteView processes this request. As a subclass of Django's DeleteView, it's configured to handle the deletion of the specified Project instance, identified by its primary key (passed via the URL).

The view utilizes the model attribute to determine which Django model instance to delete and the success_url attribute to redirect the user after successful deletion, providing feedback that the action has been completed.

## Redirecting After Deletion
After the Project instance is deleted, the user is redirected to the success_url, which, in this case, is defined as **reverse_lazy('index')**. This brings the user back to the home page (or another relevant page), indicating the deletion process is complete.

Note that this process will still not behave correctly until we update urls.py to have the following pattern:

`**path('project/<int:pk>/delete/', views.ProjectDeleteView.as_view(), name='project-delete'),**`

This is crucial for a couple reasons:
- **URL Pattern Matching**: This line in urls.py tells Django how to match the URL used when the "Delete" button is clicked in the project_detail.html template. It defines a URL pattern that Django uses to recognize incoming requests meant to delete a project.

- **URL Name Usage**: By naming the URL pattern project-delete, it allows for the use of the {% url 'project-delete' project.id %} template tag to dynamically generate the correct URL for the "Delete" button in the templates. This tag creates URLs based on the name of the URL pattern, ensuring that the links remain correct even if the actual path pattern changes.

- **Parameter Passing**: The <int:pk> part of the path pattern captures the project's primary key (ID) from the URL and passes it to the view. _**This parameter is essential for identifying which project instance should be deleted.**_


# Student List

The student list for the portfolio app will end up looking like this:

![image](https://github.com/CS3300-codeTeam6/Wiki/assets/111904645/1d510ce1-b0c2-443b-a6ec-6f1f286b0262)

Note the nav-bar at the top of the page is how we will access this feature.

Our first step is to navigate to **base_template.html** where we will modify the names of the buttons on the nav-bar.

Find where it creates the 'menu2' and 'menu3' options and change 'menu2' to to say 'students' so it looks like the following:
![image](https://github.com/CS3300-codeTeam6/Wiki/assets/111904645/d2a3f11e-93cd-4a14-a11f-5ed9310b89e2)

Note that the line has also been changed to include `{% url 'students' %}', this has been added to dynamically generate the URL for this link based on the named URL pattern students, ensuring the link remains correct even if the URL pattern changes in the future.

Now we're going to need a template for the list itself, something like '**student_list.html**' that might look something like this:

![image](https://github.com/CS3300-codeTeam6/Wiki/assets/111904645/cf7377d1-b6e4-4ccd-b0d7-c3ecef50faab)


Here's what's going on with this code:

Inside the {% block content %}, the template checks if there is any student in student_list (automatically provided by StudentListView). It iterates over student_list and creates a list item for each student, making the student's name clickable. The {{ student.get_absolute_url }} method dynamically generates the URL to the detail view of each student.

Now, in **views.py**, we need to add a new class for this page:

![image](https://github.com/CS3300-codeTeam6/Wiki/assets/111904645/f982b9bc-3da5-4d29-a4d2-bbfb596a32c5)

StudentListView is a Django generic ListView that automates the process of querying the database for all Student instances and passing them to the template. It defaults to using a template named <app_name>/<model_name>_list.html, which corresponds to portfolio_app/student_list.html in this case.

The final step for our student list is making sure urls.py has a pattern fit for this page:

`path('students/', views.StudentListView.as_view(), name='students'),`