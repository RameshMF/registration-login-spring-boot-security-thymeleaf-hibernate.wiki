In this quick article, we will describe how to avoid NullPointerExceptions during the rendering process of the Thymeleaf template. We will show the simple method to handle unexpected null values.

# Safe navigation operator - ?
The Safe Navigation operator (?) is used to avoid an unexpected NullPointerExceptions.

The save navigation operator will simply return null instead of throwing a NullPointerException. We can use this operator in Thymeleaf templates to get rid of null checking conditions using th:if attributes.

In the following example, if the role object in null in User object then throws NullPointerException:
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="ISO-8859-1">
    <title>How to handle null values in Thymeleaf?</title>

    <link th:href="@{/css/bootstrap.min.css}" rel="stylesheet" />
</head>

<body>
    <div class="container">
        <div class="row">
            <p th:text="${user.role.role}"></p>
        </div>
    </div>
</body>

</html>
```
Exception:
```
org.springframework.expression.spel.SpelEvaluationException: EL1007E: Property or field 'role' cannot be found on null
```
##  Fix NullPointerException Issue
In the following example we will use ? operator to handle nullable role object:
```html
<p th:text="${user?.role?.role}"></p>
```
The complete Thymeleaf template:
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="ISO-8859-1">
    <title>How to handle null values in Thymeleaf?</title>

    <link th:href="@{/css/bootstrap.min.css}" rel="stylesheet" />
</head>

<body>
    <div class="container">
        <div class="row">
            <p th:text="${user?.role?.role}"></p>
        </div>
    </div>
</body>

</html>
```
The handler method in the Spring MVC controller:
```java
	@GetMapping("/demo")
	public String demo(Model model) {
		User user = new User("Ramesh", "ramesh@gmail.com", null);
		model.addAttribute("user", user);
		return "switch-case";
	}
```
The User.java model class:
```java
public class User {
	private String userName;
	private String email;
	private Role role;
	public User(String userName, String email, Role role) {
		super();
		this.userName = userName;
		this.email = email;
		this.role = role;
	}
}
```
The Role.java model class:
```java
public class Role {
	
	private String role;

	public Role(String role) {
		super();
		this.role = role;
	}
}
```