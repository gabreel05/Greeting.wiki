Welcome to the Greeting wiki!

## How to use

### Add package
```xml
<dependency>
  <groupId>br.com.gabriel</groupId>
  <artifactId>greeting</artifactId>
  <version>1.0.0</version>
  <type>pom</type>
</dependency>
```

### Code
```java
import br.com.gabriel.*;

public class Main {
  public static void main(String[] args) {
    Greeting.get("/");
  }
}
```
