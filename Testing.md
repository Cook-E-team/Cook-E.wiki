The Cook-E tests include local JUnit tests, which can be run on a computer, and Android tests, which must be run on an Android device or in an emulator.

### Local tests ###

To run the local tests from Android Studio, select the Local Tests configuration and press the run button in the toolbar.

To run the local tests from the command line:

    $ ./gradlew test

Test reports will be placed in the `app/build/reports/tests/debug` and `app/build/reports/tests/release` folders.

### Android tests ###

To run the Android tests from Android Studio, select the Android Tests configuration and press the run button in the toolbar.

To run the Android tests from the command line, a device must already be connected or an emulator must already be running. Use the command:

    ./gradlew connectedAndroidTest

Test reports will be placed in the `app/build/reports/androidTests/connected` folder.