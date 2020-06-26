In this tutorial, we will discuss Thymeleaf conditionals if, unless, and switch-case statements with an example.

# If – Unless (th:if, th:unless Attributes)
In some situations, you want a certain snippet of the Thymeleaf template to appear in the result if a certain condition is evaluated as true. To do this you can use the attribute th:if. 

## Syntax for th:if Attribute
```html
<div th:if="condition">  
    <!-- Other code -->
</div>
```
## Syntax for th:unless Attribute

The th:unless attribute is negativeness of th:if attribute:
```html
<button th:unless = "condition"> ... </button> 
<!-- Same as --> 
<button th:if = "!condition"> ... </button>
```
## Thymeleaf th:if, th:unless Attributes Example with Spring boot
In this example, the User with "Admin" role can only see the Update and Delete buttons. The User who don't have "Admin" role can see only View button.

Let's add below dependency to integrate thymeleaf with Spring boot:
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```
Let's create a User class:

```java
package net.javaguides.springboot;

public class User {
    private String userName;
    private String email;
    private String role;
    public User(String userName, String email, String role) {
        super();
        this.userName = userName;
        this.email = email;
        this.role = role;
    }
    public String getUserName() {
        return userName;
    }
    public void setUserName(String userName) {
        this.userName = userName;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public String getRole() {
        return role;
    }
    public void setRole(String role) {
        this.role = role;
    }
}
```
Now, let's create Spring MVC controller with handler method to return thymeleaf template like:
```java
import java.util.ArrayList;
import java.util.List;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class UserController {

    @GetMapping("/if-unless")
    public String users(Model model) {
        List < User > users = new ArrayList < > ();
        users.add(new User("Ramesh", "ramesh@gmail.com", "ADMIN"));
        users.add(new User("Tom", "tom@gmail.com", "USER"));
        users.add(new User("John", "john@gmail.com", "USER"));
        model.addAttribute("users", users);
        return "if-unless";
    }
}
```
Let's create Thymeleaf template called "if-unless.html". In below thymeleaf template, the user with "Admin" role can only see the Update and Delete buttons.The User who don't have "Admin" role can see only View button:
```html
<a class="btn btn-primary" th:if="${user.role} == 'ADMIN'">Update</a> 
<a class="btn btn-danger" th:if="${user.role} == 'ADMIN'">Delete</a>
<a class="btn btn-primary" th:unless="${user.role} == 'ADMIN'">View</a>
``` 
Here is the complete Thymeleaf HTML template:
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="ISO-8859-1">
    <title>if and unless attribute Demo</title>

    <link th:href="@{/css/bootstrap.min.css}" rel="stylesheet" />
</head>

<body>
    <div class="container">
        <div class="row">
            <h1>Employees</h1>

            <table class="table">
                <thead>
                    <tr>
                        <th>User Name</th>
                        <th>User Email</th>
                    </tr>
                </thead>
                <tbody>
                    <tr th:each="user : ${users}">
                        <td th:text="${user.userName}"></td>
                        <td th:text="${user.email}"></td>
                        <td><a class="btn btn-primary" th:if="${user.role} == 'ADMIN'">Update</a>
                            <a class="btn btn-danger" th:if="${user.role} == 'ADMIN'">Delete</a>
                            <a class="btn btn-primary" th:unless="${user.role} == 'ADMIN'">View</a>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

    </div>
</body>

</html>
```
# Thymeleaf th:switch, th:case Attributes
In Java, you are familiar with switch/case structure. Thymeleaf also has a similar structure that is th:swith/th:case.

If there're more than two possible results of an expression, we can use the th:switch and th:case attributes for conditional rendering of the HTML elements.
## Thymeleaf th:switch, th:case Attributes Example with Spring boot
In this example, we will demonstrate the usage of th:switch, th:case attributes.

Let's add below dependency to integrate thymeleaf with Spring boot:
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```
Let's create a User class:

```java
package net.javaguides.springboot;

public class User {
    private String userName;
    private String email;
    private String role;
    public User(String userName, String email, String role) {
        super();
        this.userName = userName;
        this.email = email;
        this.role = role;
    }
    public String getUserName() {
        return userName;
    }
    public void setUserName(String userName) {
        this.userName = userName;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public String getRole() {
        return role;
    }
    public void setRole(String role) {
        this.role = role;
    }
}
```
Now, let's create Spring MVC controller with handler method to return Thymeleaf template like:
```java
package net.javaguides.springboot;

import java.util.ArrayList;
import java.util.List;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class UserController {

    @GetMapping("/switch-case")
    public String switchExample(Model model) {
        User user = new User("Ramesh", "ramesh@gmail.com", "ADMIN");
        model.addAttribute("user", user);
        return "switch-case";
    }
}
```
Here is the Thymeleaf template to demonstrates the use of a switch case statement:
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="ISO-8859-1">
    <title>Thymeleaf switch case Demo</title>

    <link th:href="@{/css/bootstrap.min.css}" rel="stylesheet" />
</head>

<body>
    <div class="container">
        <div class="row">
            <h1>Thymeleaf swith case demo</h1>
            <h4 th:utext="${user.userName}"></h4>
            <div th:switch="${user.role}">
                <p th:case="'ADMIN'">User is an administrator</p>
                <p th:case="'MANAGER'">User is a manager</p>
                <p th:case="'GUEST'">User is a guest</p>
                <!-- * for default case -->
                <p th:case="*">User is some other thing</p>
            </div>
        </div>

    </div>
</body>

</html>
```
If the User role is "Admin" then "User is an administrator" text prints on the web page.

th:case = "*" is the default case of the  th:swith/th:case structure. If all above cases are evaluated as false the code of default case will be  "rendered".
