---
icon: sparkle
---

# ADB CMD 常用指南

* 它是安卓高级调试命令，用来直接调用手机底层的 系统服务 (System Services)
* 常见用法:

```bash
adb shell cmd package   #控制控制软件安装、查询包名
adb shell cmd battery   #修改手机电量状态（常用于测试）
adb shell cmd wifi      #管理手机的 Wi-Fi 连接
```

### 使用appfunction写入到datastore
```bash
adb shell cmd app_function execute-app-function \
              --package com.google.android.factory.factory \
              --function "com.google.android.factory.factory.ui.appfunctions.CliAppFunctions#updateDeviceData" \
              --parameters '{\"dataJson\":\"{\\\"serials.mlb_serial_number\\\":\\\"TEST_MLB_12345\\\"}\"}'
```
### 使用appfunction移除datastore
```bash
cmd app_function execute-app-function \
        --package com.google.android.factory.factory \
        --function "com.google.android.factory.factory.ui.appfunctions.CliAppFunctions#removeDeviceData" \
        --parameters 
```

