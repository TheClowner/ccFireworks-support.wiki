## ccFireworks Developer API

> Added in 1.2.0-Beta-2

ccFireworks includes a basic developer API allowing you to trigger Shots, Effects and Sequences through your own code/other plugins. 

> ### Early Access API
> This API is early in developmnt, and may chang with future updates. If you encounter any issues, or require access to additional features 
> please create an issue on [ccFireworks-Support](https://github.com/TheClowner/ccFireworks-support/issues) 

### Links
- [Javadocs](https://docs.clownercraft.net/ccFireworks-API)
- [API Source](https://github.com/TheClowner/ccFireworks-API/)

### Adding to your project
You can add the API to your project as a Maven repo with [jitpack.io](https://jitpack.io/#TheClowner/ccFireworks-API/1.0)
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
```xml
<dependencies>
    <dependency>
        <groupId>com.github.TheClowner</groupId>
        <artifactId>ccFireworks-API</artifactId>
        <version>1.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Usage
Get the API class
```java
ccFireworksAPI api = ccFireworksAPI.getAPI();
if (api==null) getLogger().warn("Failed to link ccFireworks API!");
```

With that API class you can then use methods to get shots, effects, sequences and mortars from their paths.

> **Please note**    
> Some firework data is not loaded until after world load - so API methods may not return expected results if called during onEnable
