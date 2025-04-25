# Архитектура проекта 
### Проект основывается на Spring Boot и Spring MVC

Выбор такой архитектуры привносит ограничение на методологию разработки.
Необходимо реализовать для нового функционала: Новую HTML (Thymeleaf) форму, Контроллер, сервис и репозиторий
В качестве примера 
### Контроллер
```java
@PostMapping("/login")  
public String processLogin(@ModelAttribute("loginRequest") LoginDto loginRequest,  
                           HttpSession session,  
                           Model model,  
                           HttpServletResponse responseCookie) {  
    String url = "http://localhost:9090/api/auth/signin";  
    try {  
        ResponseEntity<JwtResponse> response = restTemplate.postForEntity(url, loginRequest, JwtResponse.class);  
        JwtResponse jwtResponse = response.getBody();  
  
        if (jwtResponse != null) {  
            setJwtTokenInCookie(responseCookie, jwtResponse.getAccessToken());  
            session.setAttribute("Authorization", "Bearer " + jwtResponse.getAccessToken());  
            System.out.println("Login successful. Redirecting to /");  
            System.out.println("JWT token: Bearer " + jwtResponse.getAccessToken());  
  
            return "redirect:/";  
        }  
    } catch (Exception e) {  
        model.addAttribute("error", "Invalid username or password");  
        System.err.println("Error during login: " + e.getMessage());  
    }  
    System.out.println("Login failed. Returning to login page.");  
    return "login";  
}
```
### HTML форма (лежит по пути /main/resources/templates)
```html
<!DOCTYPE html>  
<html xmlns:th="http://www.thymeleaf.org">  
<head>  
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/css/bootstrap.min.css" rel="stylesheet">  
    <title>Login</title>  
</head>  
<body class="bg-light">  
<div class="container d-flex justify-content-center align-items-center vh-100">  
    <div class="card shadow-lg p-4" style="width: 100%; max-width: 400px;">  
        <h1 class="text-center mb-4">Авторизация</h1>  
        <form th:action="@{/auth/login}" method="post" th:object="${loginRequest}">  
            <div class="mb-3">  
                <label for="email" class="form-label">Почта</label>  
                <input type="email" th:field="*{email}" id="email" class="form-control" placeholder="Enter your email" required>  
            </div>            <div class="mb-3">  
                <label for="password" class="form-label">Пароль</label>  
                <input type="password" th:field="*{password}" id="password" class="form-control" placeholder="Enter your password" required>  
            </div>            <div th:if="${error}" class="mb-3">  
                <p class="text-danger" th:text="${error}"></p>  
            </div>            <button type="submit" class="btn btn-primary w-100">Авторизоваться</button>  
        </form>    </div></div>  
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/js/bootstrap.bundle.min.js"></script>  
</body>  
</html>
```

Все стили должны лежать по пути `/main/resources/static`

### Сервис
```java
@Service  
public class CommentService {  
  
    @Autowired  
    private CommentRepository commentRepository;  
  
  
    public List<Comment> getCommentsByTaskId(Long taskId) {  
        return commentRepository.findByTaskId(taskId);  
    }  
  
    public void saveComment(Comment comment) {  
        commentRepository.save(comment);  
    }  
}
```

### Репозиторий, можно использовать jdbc template или JPA
```java
@Repository  
public interface CommentRepository extends JpaRepository<Comment, Long> {  
  
  
    List<Comment> findByTaskId(Long taskId);  
}
```