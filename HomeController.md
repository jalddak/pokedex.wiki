# HomeController
- LoginUserInjectInterceptor 에서 request에 넣은 session을 꺼내서 활용.
- 게스트면 "home" view, 로그인 유저면 "login-home" view

## home
### 2025/05/19
```java
@Slf4j
@Controller
public class HomeController {

    @GetMapping
    public String home(HttpServletRequest request) {
        SessionUserDTO sessionUserDTO = (SessionUserDTO) request.getAttribute(SessionConst.SESSION_USER_DTO);
        if (sessionUserDTO == null) {
            log.debug("Guest user visited home, ipAddress: {}", request.getRemoteAddr());
            return "home";
        }
        log.debug("Login user visited home, loginId: {}", sessionUserDTO.getLoginId());
        return "login-home";
    }
}

```