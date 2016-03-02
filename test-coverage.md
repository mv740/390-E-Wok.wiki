### Build.gradle

add this code to your buildType

```
debug {
         testCoverageEnabled = true
        }
```

### terminal command-line

*  `gradlew.bat createDebugCoverageReport`

### coverage output

* index.html file with visual coverage report is generated in /build/outputs/reports/coverage/debug/ directory

### Errors

* Code coverage cannot be created if you have failling tests!
* [more information](http://blog.wittchen.biz.pl/test-coverage-report-for-android-application/)