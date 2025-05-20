- 관리자 페이지나, 로그인 페이지 등에서 뒤로가기로 입력했던 정보를 또 post 보내는 걸 막기위해 만든 건데, 잘 되는건진 의문이다.
- Component는 사용하지 않고 WebMvcConfig 에 등록해도 되지만, AOP를 이용하기 위해 스프링 빈으로 등록함

```java
@Component
public class NoCacheFilter implements Filter {

    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {

        HttpServletRequest request = (HttpServletRequest) servletRequest;
        HttpServletResponse response = (HttpServletResponse) servletResponse;

        response.setHeader("Cache-Control", "no-cache, no-store, must-revalidate");
        response.setHeader("Pragma", "no-cache");
        response.setDateHeader("Expires", 0);
        filterChain.doFilter(request, response);
    }
}
```