The Android tools can check test coverage when debug tests are executed. The coverage checking does not work on a physical device, so you must run the tests on an emulator to get coverage results.

Coverage reports can be generated with the command `./gradlew createDebugAndroidTestCoverageReport`. The coverage reports will be placed in the `app/build/reports/coverage/debug` folder.

[The test coverage report from 2016-02-26 is available here.](https://cook-e-team.github.io/Cook-E/static/reports/coverage/2016-02-26/)