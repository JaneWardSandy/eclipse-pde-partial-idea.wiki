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

进入[首选项](https://www.jetbrains.com/help/idea/2022.1/configuring-project-and-ide-settings.html)对话框，展开`Languages & Frameworks > Eclipse Target`，在`Target`页中，通过工具栏`+`按钮添加目标依赖文件夹  

目前插件支持以下类型的依赖来源：  

  * 含OSGI/Bundle Jar文件的文件夹  
  * Eclipse RCP根目录（plugins文件夹上一层）  
  * 基于P2的Eclipse RCP根目录（plugins文件夹的上一层）

请确保至少存在一个RCP根目录到目标来源，以获得启动器Jar（org.eclipse.equinox.launcher_version.jar）来支持启动调试  

  > 如果目标来源内Bundle数量或对象发生变化，可点击工具栏`Reload`按钮进行重新加载  

## Add frameworks support 添加框架支持

在Project Stureture View中，右键选中Module，点击菜单中的`Add frameworks support...`，勾选`Eclipse PDE Partial`框架支持  

  > 如需Kotlin等其他语言支持，也请自行添加对应的框架支持，并在[Kotlin and OSGI](https://kotlinlang.org/docs/kotlin-osgi.html)Web中下载Bundle Jar并添加到`Eclipse Target`中  
  
  > 如果Module Root下没有`META-INF/MANIFEST.MF`文件，插件将自动创建该文件，并在Module Root下创建`plugin.xml`  

## Resolve workspace 重新解析工作空间

在`Project Stureture View`任意节点右键，点击菜单中的`Resolve Worksapce`，该动作会执行以下动作：  

  1.重新解析目标平台的Bundle及其依赖树  
  2. 添加全局库  
  3. 解析每个添加了`Eclipse PDE Partial`框架支持的Module的`MANIFEST.MF`文文件  
  4. 为Module添加`MANIFEST.MF`中`Require-Bundle`中设置的库依赖和Module间依赖  
  5. 为Module添加`MANIFEST.MF`中`Bundle-ClassPath`中设置到运行时库依赖  
  6. 为Module添加`build.properties`中设置的库依赖  
  7. 调整依赖顺序  
  8. 新建或修正Artifacts打包Jar的内容和资源复制  

## Change binary output for packaging 调整打包时直接复制的资源

进入[Project Structure](https://www.jetbrains.com/help/idea/2022.1/project-settings-and-structure.html)对话框，切换至`Project Settings > Facets`页，选择目标Module的`Eclipse PDE Partial`，调整`Binary Output`列表中勾选内容，插件会自动调整`Artifacts`中直接复制的资源  

  > 不在`Project Stureture View`中使用`Mark Directory as > Resources Root`来使IDEA在打包Artifacts时自动复制资源，是因为IDEA只复制目录下内容而不包含该目录，而Eclipse RCP在调试时是直接读取Module Root下结构内容，因此无法调整文件夹结构来使用IDEA提供的功能  
  
## Coding 编写代码

正常编写代码（Java、Kotlin等），根据IDEA弹出的`Inspection`完成自动添加`Require-Bundle`或`Imported-Package`  

编辑`MANIFEST.MF`文件，根据提示完成对应内容编写，`Require-Bundle`可点击跳转至目标Bundle的`MANIFEST.MF`文件，更多自动完成功能见MANIFEST.MF(帮助页未完成)  

编辑`plugin.xml`或`fragment.xml`文件，动态`XML Schema`由对应Bundle的`source.jar`提供，扩展点在解析目标平台Bundle时完成解析  

  > 如无对应扩展点的Schema自动提示，请检查是否提供该扩展点的Bundle是否提供了相同版本的`source jar`及其jar内包含exsd文件，如版本不对应，可在目标平台`contents`页调整绑定  

## Resovle Manifest 重新解析Manifest文件

打开`MANIFEST.MF`文件，新增了`Require-Bundle`或调整了其版本、顺序，或新增了`Bundle-ClassPath`内容，需要同步Module的库依赖，在编辑器中右键，点击菜单中`Resolve Manifest`按钮，该动作会执行[Resolve workspace 重新解析工作空间](#resolve-workspace-重新解析工作空间)步骤4-8  

## Run/Debug the application 运行/调试应用程序

在[Run/Debug Configurations](https://www.jetbrains.com/help/idea/2022.1/run-debug-configuration.html)页中，添加`Eclipse Application Partial`或`Eclipse Application Remote Partial`，选择运行的产品/应用程序后进行运行  

  > `Eclipse Application Remote Partial`需要`Wishes-Launcher`远程启动程序协助进行远程调试，通过RMI进行调试配置文件生成和启动，通过JDWP进行远程调试。当前最后一个`Wishes-Launcher`版本为[v1.3.4](https://github.com/JaneWardSandy/eclipse-pde-partial-idea/releases/tag/v1.3.4)

## Packaging Jar file 打包Jar文件

使用IDEA的构建系统进行`Artifacts`编译，由IDEA提供的其他JVM语言编译支持  

在菜单中选择`Build > Build Artifacts...`，在弹出菜单中选择对应的`Artifacts`进行打包，打包后文件路径见[Project Structure](https://www.jetbrains.com/help/idea/2022.1/project-settings-and-structure.html)对话框中`Project Settings > Artifacets`页中设置的`Output Directory`路径
