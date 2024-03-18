# Tandon Jenkins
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
