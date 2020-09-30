`Bean Validation 2.0` is popular validation framework of `Java Bean`, we don't have to reinvent it, integrate it is the best way to make progress. [See more...](https://docs.jboss.org/hibernate/stable/validator/reference/en-US/html_single/)

#### Basic usage:

```java
@DomainModel
public static class Member {
  @Size(min = 5, max = 20)
  private String no;

  @NotNull
  @Queryable
  private String name;
  private Integer gender;
  
  @NotNull
  private String mobile;
}
```

```java
// Validating Java Bean before saving it
Member dirtyMember = new Member()
  .setNo("100")
  .setName("Pamela")
  .setMobile("15011112222");

Member.create(dirtyMember, true); // the second parameter indicates whether to validate.
```

```java
Member[] dirtyMembers = ... // from web or others
Validator.Violation[] violations = Tables.validate(dirtyMembers);
```

#### Validation customized:

```java
@Target({ ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = GenderConstraintValidator.class)
public @interface Gender {

    String message() default "Invalid gender";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```

```java
public class GenderConstraintValidator implements ConstraintValidator<Gender, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value != null && (value.equals("male") || value.equals("female"));
    }
}
```

```java
@DomainModel 
public static class Member { 
    @Size(min = 5, max = 20) 
    private String no; 
    @Gender
    private String gender;
    @NotNull 
    private String name; 
}
```

> The simplest sampe for customizing the validation, validating the `Member` with `Tables.validate` method same as above example.