# MobileReverseCommonTools

Update: `20260604`

## Repo

https://github.com/crifan/MobileReverseCommonTools

https://github.com/crifan/MobileReverseCommonTools.git

## Function

Collect Mobile (iOS/Android) reverse related common tools

收集和整理移动端（iOS/安卓）逆向开发相关通用的工具

## Structure

* [Charles](./Charles/) - 抓包工具
  * `charles-proxy-5.0b16.dmg` - Charles Proxy macOS 安装包
  * [ssl_certificate/Mobile_iPhone](./Charles/ssl_certificate/Mobile_iPhone/) - iPhone SSL 证书
* [Frida](./Frida/) - 动态插桩工具集
  * [BypassAntiFrida](./Frida/BypassAntiFrida/) - 绕过反 Frida 检测
    * [Ylarod_Florida](./Frida/BypassAntiFrida/Ylarod_Florida/) - Florida 魔改版 frida-server
    * [hluda-server](./Frida/BypassAntiFrida/hluda-server/) - 隐藏 Frida 特征的魔改版
  * [Trace](./Frida/Trace/) - 动态执行追踪
    * [GumTrace](./Frida/Trace/GumTrace/) - 基于 Frida Gum (Stalker) 引擎的 ARM64 真机指令追踪
    * [trace-ui](./Frida/Trace/trace-ui/) - 高性能 ARM64 trace 可视化分析工具（Tauri + React）
  * [frida_Android](./Frida/frida_Android/) - Android 平台 Frida
    * [frida-server](./Frida/frida_Android/frida-server/) - 官方 Android frida-server
    * [MagiskFrida](./Frida/frida_Android/MagiskFrida/) - Magisk 模块化 Frida
    * [ZygiskFrida](./Frida/frida_Android/ZygiskFrida/) - Zygisk 模块化 Frida
    * [tools/AutoGenAndroidHookCode](./Frida/frida_Android/tools/AutoGenAndroidHookCode/) - 自动生成 Android Frida hook 代码
  * [frida_iOS](./Frida/frida_iOS/) - iOS 平台 Frida
    * [Frida](./Frida/frida_iOS/Frida/) - iOS frida 主程序
      * [frida-gadget](./Frida/frida_iOS/Frida/frida-gadget/) - 免越狱注入用 frida-gadget
    * [frida-ios-dump](./Frida/frida_iOS/frida-ios-dump/) - 越狱 iOS 砸壳工具
* [Ghidra](./Ghidra/) - NSA 开源逆向分析工具
* [IDA](./IDA/) - IDA Pro 反编译器（含 9.0 / 9.1 / 9.2 资源）
* [Penetration](./Penetration/) - 渗透相关工具
  * `nmap-7.91.dmg` - Nmap 网络扫描器 macOS 安装包
* [Reqable](./Reqable/) - 新一代抓包/调试工具（Charles 替代品）
  * [Android](./Reqable/Android/) - Android 版本 APK 与 CA 证书
  * [Mac](./Reqable/Mac/) - macOS 版本 DMG
* [lldb/android](./lldb/android/) - Android 平台 LLDB 调试器（darwin / linux / windows）
* [protobuf](./protobuf/) - Protocol Buffers 编译器 protoc（macOS arm64）

## Related

* Android
  * [安卓应用的安全和破解](https://book.crifan.org/books/android_app_security_crack/website)
    * [Android逆向开发](https://book.crifan.org/books/android_reverse_dev/website/)
* iOS
  * 防=iOS正向：[iOS安全与防护](https://book.crifan.org/books/ios_security_protect/website/)
  * 攻=iOS逆向：[iOS逆向开发](https://book.crifan.org/books/ios_reverse_dev/website/)
