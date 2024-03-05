# Create Student Model by Craig Lillemon
##  Go into models.py within your portfolio_app folder
### Add the following code to the models.py
    
    class Student(models.Model):
    MAJOR = (

    ('CSCI-BS', 'BS in Computer Science'),
    ('CPEN-BS', 'BS in Computer Engineering'),
    ('BIGD-BI', 'BI in Game Design and Development'),
    ('BICS-BI', 'BI in Computer Science'),
    ('BISC-BI', 'BI in Computer Security'),
    ('CSCI-BA', 'BA in Computer Science'),
    ('DASE-BS', 'BS in Data Analytics and Systems Engineering')
    )
    name = models.CharField(max_length=200)
    email = models.CharField("UCCS Email", max_length=200)
    major = models.CharField(max_length=200, choices=MAJOR, blank = False)
This will create a student object within models.py but cannot be accessed within admin until pathed
## Go to portfolio_app admin.py and add the following code
    from django.contrib import admin
    from .models import Student
    admin.site.register(Student)

## Then perform migrations with the following commands
`python manage.py makemigrations`
`python manage.py migrate`
    

![Screenshot 2024-03-01 170142](https://github.com/CS3300-codeTeam6/Wiki/assets/112033736/268c0d25-5b4a-4934-b20d-89ad92ef4bba)
> ignoring the other parts of project and portfolio
>> If you were to add a student it will not put the Student name to make an easier identifier for title
>>>add the following code to change that
> 
def __str__(self):
     return self.name
def get_absolute_url(self):
     return reverse('student-detail', args=[str(self.id)])`
   
     