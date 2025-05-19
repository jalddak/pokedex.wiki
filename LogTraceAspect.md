# LogTraceAspect
- 로그를 계층별로 추적하기 위한 aspect
- 적용 범위(포인트컷): 내가 만든 프로젝트의 Controller, Service, Repository, Registry, Listener, Filter, Interceptor
- 특이사항: 인터셉터는 preHandle, postHandle, afterCompletion 으로 나뉘어져 있어서 계층 분리하려면 다른 메서드들과는 다르게 로그 적용 로직을 만들어야함.
- 관련 빈: [LogTrace](LogTrace)
- ### [pointcut](LogTraceAspect_pointcut)
- ### [advice](LogTraceAspect_advice)
