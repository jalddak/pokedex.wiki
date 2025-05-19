## 2025/05/19
- 인터페이스는 preHandle, postHandle, afterCompletion으로 나뉘어져 있어서 한 메서드안에서 계층을 끝낼 수 없음.
- 만약 한 메서드안에서 끝내려고 하면 문제가 발생함 (TraceId의 level이 0이 되면 MDC와 TraceId를 해제해줘서 요청 UUID가 바뀜)
- 따라서 인터셉터는 preHandle로 시작해서 afterCompletion이 끝날때 계층이 끝나도록 설계함
- 그러려면 TraceStatus를 공유해야해서 타겟 메서드의 HttpServletRequest 인자를 가져와서 request attribute로 TraceStatus를 추가해줌
- 하지만 인터셉터는 여러개일수도 있으므로, stack 형식으로 추가해줌.
- 만약에 preHandle에서 false 즉, 더 이상 인터셉터 체인이 발생하지 않으면, 바로 요청이 끝나기 때문에 이 경우엔 바로 스택에서 pop을 해주고, preHandle aop가 끝날 때, logTrace.end를 불러오면서 계층을 다시 낮추도록 설계함.
- postHandle은 결과가 어떻든 결국 afterCompletion을 불러오기 때문에 그냥 시작과 끝나는 로그만 찍어줌.

```java
    private static final String INTERCEPTOR_TRACE_STATUS = "interceptorTraceStatus";

    @Around("myProject() && interceptor() && execution(* preHandle(..)) && args(request, ..)")
    public Object interceptorPreHandle(ProceedingJoinPoint joinPoint, HttpServletRequest request) throws Throwable {
        TraceStatus status = null;
        try {
            String message = joinPoint.getTarget().getClass().getSimpleName();
            status = logTrace.begin(message);

            log.info("{}", joinPoint.getSignature().toShortString());
            // 인터페이스 계층별로 requestAttribute에 넣어줘야함
            if (request.getAttribute(INTERCEPTOR_TRACE_STATUS) == null) {
                request.setAttribute(INTERCEPTOR_TRACE_STATUS, new Stack<TraceStatus>());
            }
            Stack<TraceStatus> stack = (Stack<TraceStatus>) request.getAttribute(INTERCEPTOR_TRACE_STATUS);
            stack.push(status);

            Object result = joinPoint.proceed();
            // 만약 preHandle에서 false 반환하면 afterCompletion을 불러오지 않으므로 stack에서 status를 바로 빼줘야함
            if (!(boolean) result) stack.pop();

            long resultTimeMs = System.currentTimeMillis() - status.getStartTimeMs();
            log.info("{} time={}ms", joinPoint.getSignature().toShortString(), resultTimeMs);

            boolean checkResult = (boolean) result;
            if (!checkResult) logTrace.end(status);

            return result;
        } catch (Exception e) {
            long resultTimeMs = System.currentTimeMillis() - status.getStartTimeMs();
            log.info("{} time={}ms ex={}", joinPoint.getSignature().toShortString(), resultTimeMs, e.toString());
            throw e;
        }
    }

    @Around("myProject() && interceptor() && execution(* postHandle(..)) && args(request, ..)")
    public Object interceptorPostHandle(ProceedingJoinPoint joinPoint, HttpServletRequest request) throws Throwable {
        Long methodStartTimeMs = System.currentTimeMillis();
        try {
            log.info("{}", joinPoint.getSignature().toShortString());

            Object result = joinPoint.proceed();

            long resultTimeMs = System.currentTimeMillis() - methodStartTimeMs;
            log.info("{} time={}ms", joinPoint.getSignature().toShortString(), resultTimeMs);

            return result;
        } catch (Exception e) {
            long resultTimeMs = System.currentTimeMillis() - methodStartTimeMs;
            log.info("{} time={}ms ex={}", joinPoint.getSignature().toShortString(), resultTimeMs, e.toString());
            throw e;
        }
    }

    @Around("myProject() && interceptor() && execution(* afterCompletion(..)) && args(request, ..)")
    public Object interceptorAfterCompletion(ProceedingJoinPoint joinPoint, HttpServletRequest request) throws Throwable {
        Stack<TraceStatus> stack = (Stack<TraceStatus>) request.getAttribute(INTERCEPTOR_TRACE_STATUS);
        TraceStatus status = stack.pop();
        Long methodStartTimeMs = System.currentTimeMillis();
        try {
            log.info("{}", joinPoint.getSignature().toShortString());

            Object result = joinPoint.proceed();

            long resultTimeMs = System.currentTimeMillis() - methodStartTimeMs;
            log.info("{} time={}ms", joinPoint.getSignature().toShortString(), resultTimeMs);
            logTrace.end(status);

            return result;
        } catch (Exception e) {
            long resultTimeMs = System.currentTimeMillis() - methodStartTimeMs;
            log.info("{} time={}ms", joinPoint.getSignature().toShortString(), resultTimeMs);
            logTrace.exception(status, e);
            throw e;
        }
    }
```