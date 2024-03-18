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


