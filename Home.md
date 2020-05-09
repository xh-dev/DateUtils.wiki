# Javadoc
[Link](https://apidocs.xethh.me/date-utils/6.0.0.RC5/) to javadoc

# Dependencies
## Dependency - RC version  
```xml
<dependency>
  <groupId>me.xethh.utils</groupId>
  <artifactId>DateUtils</artifactId>
  <version>6.0.0.RC5-RELEASE</version>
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

First we have to create a datetime factory.
##### BaseTimeZone
Enum of general timezone commonly used by author.
```java
//Create timezone with BaseTimeZone Object.
TimeZone tz = BaseTimeZone.Asia_Hong_Kong.timeZone();
```

##### DatetimeFactory
DatetimeFactory provide DatetimeBuilder which operating including date, time and timezone.
```java
import me.xethh.utils.dateUtils.D;

//Create datetime factory with default time zone
DatetimeFactory df = D.dt();

//Create datetime factory with specific time zone
DatetimeFactory df = DatetimeFactory.instance(Timezone.getDefault());

//Create datetime factory with BaseTimeZone Object
DatetimeFactory df = DatetimeFactory.instance(BaseTimeZone.Asia_Hong_Kong);
```

#### DatetimeBuilder
After we get the datetime factory, we could occurred datetime builder.
```java
//Create datetime builder of date 1970-01-01 00:00:00.000 with the factory timezone
DatetimeBuilder db = df.raw();

//Create datetime builder of current datetime with the factory timezone
DatetimeBuilder db = df.now();

//Create datetime builder of date from Date, Calendar,Long, DatetimeBuilder format with the factory timezone
DatetimeBuilder db = df.from(Date date);
DatetimeBuilder db = df.from(Calendar cal);
DatetimeBuilder db = df.from(Long longDate);
DatetimeBuilder db = df.from(DatetimeBuilder datetimeBuilder);

//Create datetime builder of date from DateBuilder format with the factory timezone
DatetimeBuilder db = df.from(DateBuilder dateBuilder);
```

##### DateFactory
DateFactory provide DateBuilder which operating including date and timezone.
```java
//Create date factory with default time zone
DateFactory df = DateFactory.instance();

//Create date factory with specific time zone
DateFactory df = DateFactory.instance(Timezone.getDefault());

//Create date factory with specific time zone
DateFactory df = DateFactory.instance(BaseTimeZone.Asia_Hong_Kong);
```

