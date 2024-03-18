# Tandon Jenkins
# Home Page
## Step 1: Query Active Portfolios
- We start by creating a query to fetch all active portfolios. We use Django's select_related method on the Student model to perform an SQL join on the related Portfolio model. 
- We then chain the filter method to our query to filter the results. We only want portfolios where portfolio__is_active is True, meaning the portfolio is active. The result of this query is a QuerySet, which is Django's representation of a database query. 
- At this point, the SQL query has not been executed. Django uses lazy evaluation for QuerySets, meaning the query is only executed once the data is needed.
- We print the student_active_portfolios QuerySet to the console for debugging purposes. When a QuerySet is printed or iterated over, Django executes the SQL query and fetches the data.

- Finally, we render the index.html template and pass the student_active_portfolios QuerySet to the template context. This allows us to access the active portfolios in our template. The QuerySet is passed as a dictionary where the key is the context variable name, and the value is the QuerySet. When the template is rendered, any reference to student_active_portfolios in the template will cause the SQL query to be executed and the data to be fetched.

### index.py
```python
# Create your views here.
def index(request):
    # Render index.html
    student_active_portfolios = Student.objects.select_related('portfolio').filter(portfolio__is_active=True)
    print("active portfolio query set", student_active_portfolios)
    return render(request, 'portfolio_app/index.html', {'student_active_portfolios': student_active_portfolios})
```

## Step 2: Add Content block
- The `{% block content %}` tag defines a block that child templates can override. This allows you to define a common structure in your base template, but fill in the details in child templates. For example, you might have a child template for a specific page in your application that provides the content for this block.

### Base_template.html
```html
   </nav>

       <div class="col-sm-10">
         <!-- add block content from html template -->
         {% block content %}

         {% endblock %}
       </div>
```

## Step 3: Update index with new data
- We start by creating a List. The `<ul class="list-group">` tag creates an unordered list. Each item in this list will represent a student with an active portfolio.

- Then, we loop Over the QuerySet. The `{% for i in student_active_portfolios %}` tag loops over the student_active_portfolios QuerySet.
- Next, we add the list item: Inside the loop, the `<li class="list-group-item">` tag is used to create a new list item for each student. This list item will contain the variables defined in our Portfolio Model in models.py.

- Display Portfolio fields: The `{{i.name}}` tag displays the student's name. The `{{ i.portfolio.title }}` tag is used to display the title of the student's portfolio.

- Finally, add the view link with `<a href="{% url 'portfolio-detail' i.id %}" class="btn btn-info"><strong>View</strong></a>`. The `{% url 'portfolio-detail' i.id %}` tag generates the URL for this view, passing the student's ID as an argument.

### index.html
```html
{% block content %}
    <h1> Computer Science Student Portfolios</h1>
    <h2> List of Students with Active Portfolios</h2>
    <ul class="list-group">
        {% for i in student_active_portfolios %}
        <li class="list-group-item">
            <span class="fas fa-user"></span> Name: {{i.name}}
            <p><strong><span class="fas fa-briefcase"></span> Portfolio: {{ i.portfolio.title }}   
            </strong></p>
            <!-- Add a button that links to the student-detail page for this student -->
            <a href="{% url 'portfolio-detail' i.id %}" class="btn btn-info"><strong>View</strong></a>
        </li>
        {% endfor %}
    </ul>
{% endblock %}
```

## Step 4: Add the URL
- Add the URL to the portfolio details navigated through the view button

### urls.py
```python
# view for viewing portfolio
path('portfolio/<int:pk>/', views.PortfolioDetailView.as_view(), name='portfolio-detail'),
```

## Finished product
### The Update button comes at a later step. The cards and icons are optional.
<img src="https://github.com/CS3300-codeTeam6/Wiki/assets/92405484/eea23487-bd36-4aa6-8ad4-eae9a6d25a54" width="700">

# Portfolio Details
## Step 1: Create the forms.py
- Import Project, Portfolio, and Student models from the current directory's models.py file.

- Define PortfolioForm to inherit from ModelForm. This form will be used to create and update Portfolio instances.

- Set PortfolioForm Meta Options by defining a nested Meta class where we specify the model to use (Portfolio) and the fields to include in the form (title, contact_email, is_active, and about).

### forms.py
```python
class PortfolioForm(ModelForm):
    class Meta:
        model = Portfolio
        fields = ('title', 'contact_email', 'is_active', 'about',)
```

## Add the view for Portfolio Details

- Define PortfolioDetailView Class that inherits from Django's DetailView. This view will display a detailed view of a single Portfolio instance.

- We set the template_name attribute to 'portfolio_app/portfolio_detail.html'. This tells Django to use this template when rendering the view.

- The get_context_data method is provided by Django's class-based views and allows us to add additional context data to the template. This method is called when the view is rendering the template.
- Inside get_context_data, we first call the super method to get the existing context data. This data includes the Portfolio instance that the view is displaying.
- We add a new context variable, Projects, that contains all Project instances associated with the current Portfolio instance. We use the filter method on `Project.objects` to only get Project instances where the portfolio attribute is the current Portfolio instance `(self.object)`.
### views.py
```python
class PortfolioDetailView(DetailView):  # new line
    model = Portfolio  # new line
    template_name = 'portfolio_app/portfolio_detail.html'

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['Projects'] = Project.objects.filter(portfolio=self.object)
        return context
```
## Create the portfolio details page
- The `{% extends 'portfolio_app/base_template.html' %}` tag is used to inherit the structure of the base template.

- The `{% block content %}` tag defines a block that will contain the unique content for this page.

- The `{{ portfolio.title }}`, `{{ portfolio.is_active }}`, `{{ portfolio.about }}`, and `{{ portfolio.email }}` tags are used to display the details of the portfolio.

- The `{% for project in Projects %}` tag is used to loop over the Projects context variable. A card is created with the project's title and description for each project.

- The `{% else %}` tag displays a message if no projects are in the Projects context variable.

### Note: The cards and icons are optional.
### portfolio_detail.html
```html
{% extends 'portfolio_app/base_template.html' %}

{% block content %}
<h1>Portfolio Title: {{ portfolio.title }}</h1>
<p><strong>Portfolio Active:</strong> {{ portfolio.is_active }}</p>
<p><strong>About:</strong> {{ portfolio.about }}</p>
<p><strong>Contact Email:</strong> {{ portfolio.email }}</p>

<h2><i class="fas fa-clipboard"></i> Projects</h2>
<!-- Add a for loop for Projects-->
{% if Projects %}
    {% for project in Projects %}
        <div class="card"  style="width: 25rem;">
            <div class="card-header">
                {{ project.title }}
            </div>
            <div class="card-body">
                <h5>Description:</h5> <br>
                {{project.description}}
            </div>
        </div>
    {% endfor %}
{% else %}
<p>There are no projects.</p>
{% endif %}
<!-- Add more fields as needed -->
{% endblock %}
```
## Finished Product
### The New Project Form is made in another step.
<img src="https://github.com/CS3300-codeTeam6/Wiki/assets/92405484/f08fcc63-b919-4299-8584-b6341a15b816" width="500">

# Create/Update Project Form
## Step 1: Create the View
- We define a ProjectUpdateView class that inherits from Django's UpdateView. This view will display a form to update an existing Project instance.
- We set the model attribute to Project, the form_class attribute to ProjectForm, and the template_name attribute to `'portfolio_app/project_form.html'`.

- We override the get_context_data method to add additional context data to the template. We add an action context variable with the value 'Update' and an object_type context variable with the value `'Project'`. This is to have a dynamic header on our page.

- We override the get_success_url method to specify the URL to redirect to after the form is successfully submitted. We redirect to the detail view of the portfolio associated with the project.
### views.py
```python
class ProjectUpdateView(UpdateView):
    model = Project
    form_class = ProjectForm
    template_name = 'portfolio_app/project_form.html'  # replace with your actual template
    context_object_name = 'project'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['action'] = 'Update'
        context['object_type'] = 'Project'
        return context
    
    def get_success_url(self):
        return reverse('portfolio-detail', kwargs={'pk': self.object.portfolio.id})
```

## Step 2: Add the CreateProject Function
- We define a createProject function that will be used to handle requests to create a new project. This function takes two arguments: the request object and the portfolio's primary key (pk).

- If the request method is 'POST', we create a new project with the form data and the portfolio id, save the project, and redirect to the portfolio detail page.

- If the request method is not 'POST', we render the form. We add an action context variable with the value 'Add' and an object_type context variable with the value 'Project'.
### views.py
```python
def createProject(request, pk):
    form = ProjectForm()
    portfolio = Portfolio.objects.get(pk=pk)

    if request.method == 'POST':
        # Create a new directory with form data and portfolio_id
        project_data = request.POST.copy()
        project_data['portfolio_id'] = pk
        form = ProjectForm(project_data)
        if form.is_valid():
            # Save the form without committing to the database
            project = form.save(commit=False)
            # Set  the portfolio relationship
            project.portfolio = portfolio
            project.save()
            
            # Redirect back to the portfolio detail page
            return redirect('portfolio-detail', pk)
    context = {'form': form, 'action': 'Add', 'object_type': 'Project'}
    return render(request, 'portfolio_app/project_form.html', context)
```
## Step 3: 


