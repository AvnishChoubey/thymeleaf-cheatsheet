# Thymeleaf Cheat Sheet

## Basic Template

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Example</title>
</head>
<body>
</body>
</html>
```

---

# Expressions

| Expression | Purpose |
|------------|---------|
| `${...}` | Variable expression |
| `*{...}` | Selection expression |
| `#{...}` | Message/i18n lookup |
| `@{...}` | URL expression |
| `~{...}` | Fragment expression |

Examples:

```html
<span th:text="${user.name}"></span>
<input th:field="*{email}">
<h1 th:text="#{app.title}"></h1>
<a th:href="@{/home}">Home</a>
<div th:replace="~{layout :: header}"></div>
```

---

# Display Variables

## Text Output

```html
<p th:text="${name}">Default Text</p>
```

## Unescaped HTML

```html
<div th:utext="${htmlContent}"></div>
```

---

# Variable Access

```html
${user.name}
${user.email}
${users[0]}
${map['key']}
${session.username}
${param.id}
```

---

# Conditionals

## if

```html
<div th:if="${user != null}">
    User exists
</div>
```

## unless

```html
<div th:unless="${user != null}">
    User not found
</div>
```

## Ternary

```html
<span th:text="${age >= 18 ? 'Adult' : 'Minor'}"></span>
```

---

# Switch / Case

```html
<div th:switch="${role}">
    <p th:case="'ADMIN'">Admin</p>
    <p th:case="'USER'">User</p>
    <p th:case="*">Unknown</p>
</div>
```

---

# Loops

## Basic Loop

```html
<tr th:each="user : ${users}">
    <td th:text="${user.name}"></td>
</tr>
```

## Loop Status

```html
<tr th:each="user, stat : ${users}">
    <td th:text="${stat.index}"></td>
    <td th:text="${stat.count}"></td>
</tr>
```

### Status Variables

| Property | Meaning |
|-----------|----------|
| index | Zero-based index |
| count | One-based count |
| size | Collection size |
| even | Is even |
| odd | Is odd |
| first | First item |
| last | Last item |

---

# URL Handling

## Static URL

```html
<a th:href="@{/home}">Home</a>
```

## Path Variable

```html
<a th:href="@{/users/{id}(id=${user.id})}">
    Profile
</a>
```

Generated:

```text
/users/123
```

## Query Parameters

```html
<a th:href="@{/search(q=${keyword},page=1)}">
    Search
</a>
```

Generated:

```text
/search?q=java&page=1
```

---

# Attributes

## Set Attribute

```html
<img th:src="@{/images/logo.png}">
```

## Multiple Attributes

```html
<input th:attr="value=${name},title=${tooltip}">
```

## CSS Class

```html
<div th:class="${active} ? 'active' : 'inactive'"></div>
```

## Append CSS Class

```html
<div class="btn"
     th:classappend="${primary} ? 'btn-primary'">
</div>
```

---

# Forms

## Bind Object

```html
<form th:action="@{/users/save}"
      th:object="${user}"
      method="post">

    <input type="text" th:field="*{name}">
    <input type="email" th:field="*{email}">

    <button type="submit">Save</button>
</form>
```

## Field Binding

```html
<input th:field="*{name}">
```

Equivalent:

```html
<input th:value="${user.name}">
```

---

# Validation

## Field Error

```html
<div th:if="${#fields.hasErrors('email')}"
     th:errors="*{email}">
</div>
```

## All Errors

```html
<ul th:if="${#fields.hasAnyErrors()}">
    <li th:each="err : ${#fields.errors('*')}"
        th:text="${err}">
    </li>
</ul>
```

---

# Fragments

## Define Fragment

```html
<div th:fragment="header">
    Header Content
</div>
```

## Insert Fragment

```html
<div th:insert="~{fragments/header :: header}"></div>
```

## Replace Fragment

```html
<div th:replace="~{fragments/header :: header}"></div>
```

## Fragment with Parameters

```html
<div th:fragment="greeting(name)">
    Hello <span th:text="${name}"></span>
</div>
```

Usage:

```html
<div th:replace="~{fragments :: greeting('John')}"></div>
```

---

# Local Variables

```html
<div th:with="
    fullName=${user.firstName + ' ' + user.lastName}">
    <span th:text="${fullName}"></span>
</div>
```

---

# Utility Objects

## Strings

```html
${#strings.toUpperCase(name)}
${#strings.capitalize(name)}
${#strings.isEmpty(name)}
```

## Numbers

```html
${#numbers.formatDecimal(price,1,2)}
```

## Dates

```html
${#dates.format(date,'dd-MM-yyyy')}
```

## Lists

```html
${#lists.size(users)}
${#lists.isEmpty(users)}
```

---

# JavaScript Integration

```html
<script th:inline="javascript">
    let username = [[${user.name}]];
    let age = [[${user.age}]];
</script>
```

Generated:

```javascript
let username = "John";
let age = 25;
```

---

# Internationalization (i18n)

## messages.properties

```properties
welcome.message=Welcome
welcome.user=Welcome {0}
```

## Usage

```html
<h1 th:text="#{welcome.message}"></h1>

<span th:text="#{welcome.user(${user.name})}"></span>
```

---

# Spring Security Dialect

## Authenticated User

```html
<div sec:authorize="isAuthenticated()">
    Welcome User
</div>
```

## Role-Based Access

```html
<div sec:authorize="hasRole('ADMIN')">
    Admin Panel
</div>
```

## Current Username

```html
<span sec:authentication="name"></span>
```

---

# Common Production Snippets

## Print Variable

```html
<span th:text="${obj.name}"></span>
```

## Loop

```html
<div th:each="item : ${items}"></div>
```

## Condition

```html
<div th:if="${condition}"></div>
```

## Dynamic URL

```html
<a th:href="@{/users/{id}(id=${id})}"></a>
```

## Form Binding

```html
<form th:object="${user}">
    <input th:field="*{name}">
</form>
```

## Fragment Include

```html
<div th:replace="~{common/header :: header}"></div>
```

## Validation Error

```html
<div th:errors="*{email}"></div>
```

## Pass Data to JavaScript

```html
<script th:inline="javascript">
    let data = [[${data}]];
</script>
```

---

# Quick Reference

```html
<!-- Output text -->
th:text="${value}"

<!-- Unescaped HTML -->
th:utext="${html}"

<!-- Condition -->
th:if="${condition}"

<!-- Negated condition -->
th:unless="${condition}"

<!-- Loop -->
th:each="item : ${items}"

<!-- URL -->
th:href="@{/path}"

<!-- Form object -->
th:object="${user}"

<!-- Form field -->
th:field="*{name}"

<!-- Fragment -->
th:replace="~{layout :: header}"

<!-- Local variable -->
th:with="x=${value}"

<!-- CSS class -->
th:class="${condition} ? 'a' : 'b'"

<!-- Message -->
th:text="#{message.key}"
```

---
**Version:** Thymeleaf 3.x + Spring Boot
