# Student Detail Page
Need to display Name, Email, Major, and ability to view portfolio or update portfolio. 
Starting out with the creation of the HTML template for the student detail page, we must display a few key items. 
We can access the student attributes easily using the dot (.) operator. 
### For name:
```
<h2 class="card-title">{{ student.name }}</h2>
```
### For Email:
```
<p class="card-text"><strong>Contact Email:</strong> {{ student.email }}</p>
```
### And for Major:
```
<p class="card-text"><strong>Major:</strong> {{ student.get_major_display }}</p>
```
Here is our new page!

![Student Details page](https://github.com/CS3300-codeTeam6/Wiki/assets/143020119/bdc14377-f0ac-4978-a127-71836ae6e3c3)

To view the portfolio, we follow a similar pattern, with a few changes. The portfolio title should be a link leading to the portfolio detail page. For this, we can use this href line:  

```
<strong>Portfolio: </strong> 
                <a href="{% url 'portfolio-detail' student.portfolio.id %}">
                    {{ student.portfolio.title }}
```

We must remember to pass the “student.portfolio.id” parameter to ensure we land on this particular student’s portfolio. 
Lastly, we must follow the same pattern, but utilize a button function to take us to the portfolio update page. 

```
<a href="{% url 'portfolio-update' student.portfolio.id %}" class="btn btn-primary">Update Portfolio</a>
```

Here, we can see that by changing the url parameter and providing a button, we’ve added a similar functionality, but this time, as a button. 
The complete code for this template looks like this: 

```
{% extends "portfolio_app/base_template.html" %}

{% block content %}
<div class="container mt-4">
    <h1>Student Details</h1>
    <div class="card">
        <div class="card-body">
            <h2 class="card-title">{{ student.name }}</h2>
            <p class="card-text"><strong>Contact Email:</strong> {{ student.email }}</p>
            <p class="card-text"><strong>Major:</strong> {{ student.get_major_display }}</p>
            <p class="card-text">
                <strong>Portfolio: </strong> 
                <a href="{% url 'portfolio-detail' student.portfolio.id %}">
                    {{ student.portfolio.title }}
                </a>
            </p>            
        </div>
    </div>
</div>
{% endblock %}
```

The view function is already operational since we have a portfolio detail template from earlier. However, the update function will need a corresponding template when the user selects the update portfolio button. 
We need to define some key information in this form, but it should be relatively simple. 
Here is what we need: 

```
{% extends "portfolio_app/base_template.html" %}

{% block content %}
<div class="container">
    <h2>Update Portfolio</h2>
    <form method="post">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit" class="btn btn-primary">Update</button>
        <a href="{% url 'students' %}" class="btn btn-secondary">Cancel</a>

    </form>
</div>
{% endblock %}
```
Here is our portfolio details page!

![Portfolio Details page](https://github.com/CS3300-codeTeam6/Wiki/assets/143020119/7a2e2a9d-14b2-45b2-a793-184c6e23ae52)


# Next, we should edit our urls.py to link these pages together! 
We should have url for the portfolio detail already created from earlier, but we need to add the portfolio update view and the student detail view urls. Here is how it should look:

```
path('portfolios/<int:pk>/update/', views.PortfolioUpdateView.as_view(), name='portfolio-update'),
    path('students/<int:pk>/', views.StudentDetailView.as_view(), name='student-detail'),
```

# Lastly, let’s tie it all in with the views.py file. We need to create the function for these pages.
We should have the student detail view already defined like this:

```
class StudentDetailView(generic.DetailView):
    model = Student
```

But the portfolio detail view will require a little more information:

```
class PortfolioDetailView(generic.DetailView):
    model = Portfolio
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['student'] = self.object.student
        return context
```

We need to add the portfolio update view as well like so:

```
class PortfolioUpdateView(UpdateView):
    model = Portfolio
    fields = ['title', 'contact_email', 'is_active', 'about']
    template_name = 'portfolio_app/portfolio_update.html'
```

Here, we specify the fields the user will be able to edit which are directly linked to the attributes for the portfolio object as defined in forms.py

And here is our portfolio update page!

![Portfolio Update page](https://github.com/CS3300-codeTeam6/Wiki/assets/143020119/82aaacca-5ac1-4420-ab99-e1280602851d)


# Now that we’ve completed all the steps, we should push! 
To check the changes we’ve made:
```
Git status
```
Then add these new changes to the repo:
```
Git add . 
```
Finally, commit and push:
```
Git commit -m “new student details and portfolio update!”
Git push origin 
```
