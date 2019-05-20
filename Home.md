# Dependencies
## Dependency - RC version  
```xml
<dependency>
  <groupId>me.xethh.utils</groupId>
  <artifactId>DateUtils</artifactId>
  <version>6.0.0.RC2-RELASE</version>
</dependency>
```

## Base Operation
### Architecture
The overall lib aimed for providing encapsulating to a date time operation wrapper object.
The library's base operation focusing on encapsulate **java.util.Calendar** to different operation flow stage.

#### Create Date Wrapper
The date creation are basically provide by **DateFactory** and **DatetimeFactory**.
The first factory method provide creation of date without time.
The second factory method provide creation of date with time.

##### DatetimeFactory
```java
//Create datetime factory with default time zone
DatetimeFactory df = DateDateFactory.instance();

//Create datetime factory with specific time zone
DatetimeFactory df = DateDateFactory.instance(Timezone.getDefault());

```
