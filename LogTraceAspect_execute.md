## 2025/05/19
- 핵심 로직은 LogTrace에 있음
- 실제 aop 타겟의 로직 수행 전과 후로 계층 로그를 찍어냄.
- 전 후 로그 계층과 메세지를 잇기 위해 TraceStatus 이용함.

```java
    @Around("myProject() && core()")
    public Object execute(ProceedingJoinPoint joinPoint) throws Throwable {
        TraceStatus status = null;
        try {
            String message = joinPoint.getSignature().toShortString();
            status = logTrace.begin(message);

            //로직 호출
            Object result = joinPoint.proceed();

            logTrace.end(status);
            return result;
        } catch (Exception e) {
            logTrace.exception(status, e);
            throw e;
        }
    }
```