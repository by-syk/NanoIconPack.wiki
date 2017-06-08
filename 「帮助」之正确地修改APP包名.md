很多用户对修改包名的做法存在一个误区，认为是修改`AndroidManifest.xml`文件的`package`值，这是无效的。

NanoIconPack 是 Android Studio 构建的 Gradle 管理项目，而不同于 Eclipse 构建的传统的项目，所以修改包名的正确做法是**仅仅**修改[`build.gradle`](https://github.com/by-syk/NanoIconPack/blob/master/app/build.gradle)配置文件中的`applicationId`值即可：

```
android {
    defaultConfig {
        // Package name format: com.[your_name].iconpack.[name_of_your_icon_pack]
        applicationId "com.by_syk.iconpack.sample"
    }
}
```