This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-java-client#readme). The README is the full guide and is always the most current.

## Install

```xml
<dependency>
  <groupId>com.hotkv</groupId>
  <artifactId>hotkv-client</artifactId>
  <version>1.0.0</version>
</dependency>
```

Building from source (produces `target/hotkv-client-1.0.0.jar`):

```bash
mvn -B package
```

## Quick start

```java
import com.hotkv.HotKV;

try (HotKV client = HotKV.create("hotkv://localhost:6379")) {
    client.set("greeting", "hello, HotKV");
    System.out.println(client.get("greeting"));

    client.hset("user:1", Map.of("name", "Ada", "role", "engineer"));
    System.out.println(client.hgetAll("user:1"));
}
```

`HotKV` is thread safe: share one instance across your application and let its internal
connection pool handle concurrency.
