## License Maven Plugin 

The code is using [this](http://code.mycila.com/license-maven-plugin/) plugin. Inside the CI we check whether all files have the proper copyright msgs: 

```
mvn license:check
```

To add the license header when missing. If a header is existing, it is updated to the new one.

```
license:format
```
