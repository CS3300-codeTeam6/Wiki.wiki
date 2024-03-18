# Style By Craig Lillemon
## Four Possible Style Methods
![image](https://github.com/CS3300-codeTeam6/Wiki/assets/112033736/43416f6c-6e22-4bfd-be5d-2aa406c754fd)
### Buttons
<p> buttons are a great use for designing links, as it creates a unique interface of where you may go</p> 
<p></p>
 href = "{% url 'update-portfolio' student.portfolio.id %}" class = "btn btn-primary" >Update Portfolio  
<p> </p>
<p> This code here creates a unique button that may lead to anoter url of your choosing, by using the url tag </p>



### Headers
<p> Headers are great ways to change the size of the letters, so that way information like titles may be shown more effectively 
h1 /h1</p>
 <p> By using strong commands between the information you want to bold, it may create and easier time understanding the differences of information </p>

### Active links to information to specific information you wish to see
<p> By displaying the list of information you wish to see, as well as a link this may be able to guide people to relevant information of a specified item </p>
href = "{% url 'portfolio-detail' student.portfolio.id %}">{{student.portfolio.title}}

### Containers
<p> Containers are a great way to Itemize items into categories, for both code, and display. By using containers, its possible to change of how the information may be displayed, or show that the information is separate for each case of it, like creating a box around it </p>
div class="container pt-5 my-5 border"
