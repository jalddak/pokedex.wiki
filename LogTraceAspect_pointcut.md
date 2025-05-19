## 2025/05/19
- 대부분 bean에 등록된 이름을 기준으로 포인트컷 기준을 잡았고, 범위별로 좁혔고, 공통 로직을 사용할 빈들은 core로 통일했다.
```java
    @Pointcut("execution(* pokemon.pokedex..*(..))")
    public void myProject() {
    }

    @Pointcut("bean(*Controller*))")
    public void controller() {
    }

    @Pointcut("bean(*Service*)")
    public void service() {
    }

    @Pointcut("bean(*Repository*)")
    public void repository() {
    }

    @Pointcut("bean(*Registry*)")
    public void registry() {
    }

    @Pointcut("bean(*Listener*)")
    public void listener() {
    }

    @Pointcut("bean(*Filter*)")
    public void filter() {
    }

    @Pointcut("bean(*Interceptor*)")
    public void interceptor() {
    }

    @Pointcut("controller() || service() || repository() || registry() || listener() || filter()")
    public void core() {
    }
```