# 1. Android 5.0以下设备


adb shell "run-as package.name chmod 666 /data/data/package.name/databases/file"

adb pull /data/data/package.name/databases/file .

adb shell "run-as package.name chmod 600 /data/data/package.name/databases/file"



# 2. Android 5.0+ 设备

adb exec-out run-as package.name cat databases/file > file