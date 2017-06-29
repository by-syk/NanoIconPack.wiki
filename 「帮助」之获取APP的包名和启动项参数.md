### 如何获取APP的<u>包名（Package name）</u>和 <u>启动项（Launcher activity）</u> 这两个参数？

+ NanoIconPack 在 APP 内已经提供了这个功能，用于快速获取已安装APP的代码。在「未适配」页面长按列表项会出现复制选项。
  
  ![Nano](https://github.com/by-syk/NanoIconPack/raw/master/art/screenshot_nano_page_lost_1.png)
  
+ 另外，您也可以使用 Android SDK 提供的`aapt`工具来获取。
  
  ```
  aapt dump badging NanoIconPackSample.apk
  ```
  
  ![Nano](https://github.com/by-syk/NanoIconPack/raw/master/art/aapt.png)

+ 再者，您还可以使用我基于`aapt`封装的Java命令行工具。[试试](https://github.com/by-syk/NanoIconPack/tree/master/tools/java/out)

  ![tool-demo](https://github.com/by-syk/NanoIconPack/raw/master/tools/java/out/AppCodeGetter.png)

+ NanoIconPack APP代码速查接口已开放。[试试 http://nano.by-syk.com](http://nano.by-syk.com)
  
  这个是我基于 Nodejs 编写的小程序，带学带练，有待完善，仅供测试。数据源为来自各个图标包的图标申请。

  ![NanoQuery](https://github.com/by-syk/NanoIconPack/raw/master/art/nano_query.png)


### XML资源注入工具

  这是一款针对 NanoIconPack 编写的Java命令行工具，方便快速添加图标及其配置。[试试](https://github.com/by-syk/NanoIconPack/tree/master/tools/java/out)
  
  手动添加参数：
  
  ![tool-demo](https://github.com/by-syk/NanoIconPack/raw/master/tools/java/out/ResInjection_manually.png)
  
  自动解析参数：
  
  ![tool-demo](https://github.com/by-syk/NanoIconPack/raw/master/tools/java/out/ResInjection_automatically.png)