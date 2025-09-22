Welcome to the StarLib  wiki!  
If there is not a wiki page for a utility or class, please see the [JavaDocs](https://repo.stardevllc.com/javadoc/releases/com/stardevllc/StarLib/0.15.0) for usage

# Installation
## Repository
### Maven
```
<repository>
    <id>stardev-releases</id>
    <url>https://repo.stardevllc.com/releases</url>
</repository>
```
### Gradle
```
maven { url 'https://repo.stardevllc.com/releases' }
```
## Dependency
### Maven
```
<dependency>
    <groupId>com.stardevllc</groupId>
    <artifactId>StarLib</artifactId>
    <version>{VERSION}</version>
    <scope>provided</scope>
</dependency>
```
### Gradle
```
compileOnly 'com.stardevllc:StarLib:{VERSION}'
```