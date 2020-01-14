# SHA 1 fingerprint of Keystore

If you are using android studio use simple step:
1. Run your project
1. Click on Gradle menu
1. Expand Gradle Tasks tree
1. Double click on android -> signingReport and see the magic
1. It will tell you everything on the Run tab


When doing this for Mylog project, we get this:

```bash
10:54:08 AM: Executing task 'signingReport'...

Executing tasks: [signingReport] in project /home/anadi/AndroidStudioProjects/MyApp/app


> Task :app:signingReport
Variant: debugUnitTest
Config: debug
Store: /home/anadi/.android/debug.keystore
Alias: AndroidDebugKey
MD5: CF:75:69:84:8C:FB:44:67:10:E1:54:9C:41:F1:FE:AB
SHA1: A7:B2:3B:DA:70:5F:8A:2C:5B:BB:90:4E:06:0A:E9:31:62:54:ED:BE
SHA-256: 09:C4:82:62:0C:69:17:92:67:D1:0D:3B:55:10:CF:34:ED:2C:B4:47:AC:AB:79:48:68:A5:D1:58:6C:4E:B8:DF
Valid until: Wednesday, May 15, 2047
----------
Variant: debug
Config: debug
Store: /home/anadi/.android/debug.keystore
Alias: AndroidDebugKey
MD5: CF:75:69:84:8C:FB:44:67:10:E1:54:9C:41:F1:FE:AB
SHA1: A7:B2:3B:DA:70:5F:8A:2C:5B:BB:90:4E:06:0A:E9:31:62:54:ED:BE
SHA-256: 09:C4:82:62:0C:69:17:92:67:D1:0D:3B:55:10:CF:34:ED:2C:B4:47:AC:AB:79:48:68:A5:D1:58:6C:4E:B8:DF
Valid until: Wednesday, May 15, 2047
----------
Variant: releaseUnitTest
Config: none
----------
Variant: debugAndroidTest
Config: debug
Store: /home/anadi/.android/debug.keystore
Alias: AndroidDebugKey
MD5: CF:75:69:84:8C:FB:44:67:10:E1:54:9C:41:F1:FE:AB
SHA1: A7:B2:3B:DA:70:5F:8A:2C:5B:BB:90:4E:06:0A:E9:31:62:54:ED:BE
SHA-256: 09:C4:82:62:0C:69:17:92:67:D1:0D:3B:55:10:CF:34:ED:2C:B4:47:AC:AB:79:48:68:A5:D1:58:6C:4E:B8:DF
Valid until: Wednesday, May 15, 2047
----------
Variant: release
Config: none
----------

BUILD SUCCESSFUL in 0s
1 actionable task: 1 executed
10:54:08 AM: Task execution finished 'signingReport'.

```
