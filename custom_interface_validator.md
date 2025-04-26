## 📎 이슈링크

[#1](https://github.com/jalddak/pokedex/issues/1)

## 🧐 커스텀 인터페이스 검증기 만들기

- ### ex) Username
```java
@Target({ElementType.FIELD, ElementType.PARAMETER})        // 검증 대상이 사용되는 위치
@Retention(RetentionPolicy.RUNTIME)                        // 어느 시점에 사용될지
@Constraint(validatedBy = UsernameValidator.class)         // ConstraintValidator 클래스를 지정
public @interface Username {
    String message() default "한글, 영문, 한글+숫자 또는 영문+숫자 조합만 가능합니다.";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}

```

- ### ex) UsernameValidator
```java
@Component //싱글톤으로 사용되도 문제 없음
public class UsernameValidator implements ConstraintValidator<Username, String> { // ConstraintValidator<어노테이션 이름, 검증 대상 클래스>
    private static final Pattern KOREAN_ONLY = Pattern.compile("^[가-힣]+$");
    private static final Pattern ENGLISH_ONLY = Pattern.compile("^[a-zA-Z]+$");
    private static final Pattern KOREAN_NUMERIC = Pattern.compile("^(?=.*[가-힣])[가-힣0-9]+$");
    private static final Pattern ENGLISH_NUMERIC = Pattern.compile("^(?=.*[a-zA-Z])[a-zA-Z0-9]+$");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null || value.isBlank()) return true;

        // 한글만 or 영어만 or 한글+숫자 or 영어+숫자
        return KOREAN_ONLY.matcher(value).matches()
                || ENGLISH_ONLY.matcher(value).matches()
                || KOREAN_NUMERIC.matcher(value).matches()
                || ENGLISH_NUMERIC.matcher(value).matches();
    }
}
```

- 만드는 방법이 어렵진 않은데, 문자열 비교는 정규식을 써야해서 chat GPT를 이용하는게 편하다고 생각됨.

