# Displaying Enums in a Dropdown Menu

Let's first define our Color enum class:
```java
public enum Color {
    BLACK, BLUE, RED, YELLOW, GREEN, ORANGE, PURPLE, WHITE
}
```
Let's use select and option to create a dropdown that uses our Color enum:

```html
<select name="color">
    <option th:each="colorOpt : ${T(com.baeldung.thymeleaf.model.Color).values()}"
        th:value="${colorOpt}" th:text="${colorOpt}"></option>
</select>
```

# Use Enum in If Statements
We can use a Thymeleaf if statement with our Color enum to conditionally display text:

```html
<div th:if="${tomato.color == T(com.example.thymeleaf.model.Color).RED}">
    Tomato color.
</div>
```
Another option is to use a String comparison:
```html
<div th:if="${tree.color.name() == 'GREEN'}">
    Green is for go.
</div>
```

# Use Enum in Switch-Case Statements
In addition to if statements, Thymeleaf supports a switch-case statement.

Let's consider we have the following enum structure that contains days of the week:

```java

public enum DayOfTheWeek {
    MONDAY,
    TUESDAY,
    WEDNESDAY,
    THURSDAY,
    FRIDAY,
    SATURDAY,
    SUNDAY;
}
```



The below example shows how to use enum values in th:switch-th:case statements:

```html
<th:block th:switch="${day}">
    <span th:case="${T(com.example.thymeleaf.enums.model.DayOfTheWeek).MONDAY}">weekday</span>
    <span th:case="${T(com.example.thymeleaf.enums.model.DayOfTheWeek).TUESDAY}">weekday</span>
    <span th:case="${T(com.example.thymeleaf.enums.model.DayOfTheWeek).WEDNESDAY}">weekday</span>
    <span th:case="${T(com.example.thymeleaf.enums.model.DayOfTheWeek).THURSDAY}">weekday</span>
    <span th:case="${T(com.example.thymeleaf.enums.model.DayOfTheWeek).FRIDAY}">weekday</span>
    <span th:case="${T(com.example.thymeleaf.enums.model.DayOfTheWeek).SATURDAY}">weekend</span>
    <span th:case="${T(com.example.thymeleaf.enums.model.DayOfTheWeek).SUNDAY}">weekend</span>
</th:block>
```
We are using use T() syntax to get the static fields from enum object. 