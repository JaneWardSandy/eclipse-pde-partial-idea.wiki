This guide gets you started with `Eclipse PDE Partial` with a simple working example.  
本指南通过一个简单的工作示例让您开始使用`Eclipse PDE Partial`。  

## Open in IDEA 在IDEA打开目标

You can get the plugin project from the following sources(Normal JVM project):  
你可以从以下来源获得插件项目（普通JVM项目）：  

  * File > New > Project/Module...  
  * 文件 > 新建 > 新建项目/模块...  
  * File > New > Project/Module from Existing Sources...  
  * 文件 > 新建 > 从现有源项目/模块…. 
    > In the Import Project/Module dialog, select `Create Project/Module from Existing Source Project/Module`.  
    > 在导入项目/模块对话框中，请选择`从现有源项目/模块创建项目/模块`.  
    > In the Detect Libraries dialog, uncheck all libraries.  
    > 在检测库对话框中，请取消勾选所有库.   
  * File > Open...  
  * 文件 > 打开...  
    > 
 
Please select the **JVM-based development language** (such as Java, Kotlin, etc.) as the language, and use **`IntelliJ`** as the build system (Maven and Gradle are currently not supported)  
语言请选择**JVM系的开发语言**（如Java、Kotlin等），构建系统请使用**`IntelliJ`**（目前不支持Maven和Gradle）  

  > For more project preprocessing and requirements, see the project configuration page (incomplete)  
  > 更多项目预先处理和要求，见项目配置页（未完成）  

## Setup target platform 设置目标平台

进入[首选项](https://www.jetbrains.com/help/idea/2022.1/configuring-project-and-ide-settings.html)对话框，展开`Languages & Frameworks > Eclipse Target`