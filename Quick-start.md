This guide gets you started with `Eclipse PDE Partial` with a simple working [[example|assets/eclipse_pde_partial_demo.zip]].  
本指南通过一个简单的工作[[示例|assets/eclipse_pde_partial_demo.zip]]让您开始使用`Eclipse PDE Partial`。  

## Open in IDEA 在IDEA打开目标

You can get the plugin project from the following sources(Normal JVM project):  
你可以从以下来源获得插件项目（普通JVM项目）：  

  * File > New > Project/Module...  
    文件 > 新建 > 新建项目/模块...  
  * File > New > Project/Module from Existing Sources...  
    文件 > 新建 > 从现有源项目/模块…. 
    > In the Import Project/Module dialog, select `Create Project/Module from Existing Source Project/Module`.  
    > 在导入项目/模块对话框中，请选择`从现有源项目/模块创建项目/模块`.  

    > In the Detect Libraries dialog, uncheck all libraries.  
    > 在检测库对话框中，请取消勾选所有库.   
    
  * File > Open...  
    文件 > 打开...  
    > 
 
Please select the **JVM-based development language** (such as Java, Kotlin, etc.) as the language, and use **`IntelliJ`** as the build system (Maven and Gradle are currently not supported)  
语言请选择**JVM系的开发语言**（如Java、Kotlin等），构建系统请使用 **`IntelliJ`**（目前不支持Maven和Gradle）  

  > For more project preprocessing and requirements, see the project configuration page (incomplete)  
  > 更多项目预先处理和要求，见项目配置页（未完成）  

## Setup target platform 设置目标平台

Go to the [Preferences](https://www.jetbrains.com/help/idea/2022.1/configuring-project-and-ide-settings.html) dialog, expand `Languages & Frameworks > Eclipse Target`, in `Target `tab, add the target dependency folder through the `+` button on the toolbar  
进入[首选项](https://www.jetbrains.com/help/idea/2022.1/configuring-project-and-ide-settings.html)对话框，展开`语言和框架 > Eclipse Target`，在`Target`页中，通过工具栏`+`按钮添加目标依赖文件夹  

The plugin currently supports the following types of dependency sources:  
目前插件支持以下类型的依赖来源：  

  * Folder with OSGI/Bundle Jar files  
    含OSGI/Bundle Jar文件的文件夹  
  * Eclipse RCP root directory (one level above the plugins folder)  
    Eclipse RCP根目录（plugins文件夹上一层）  
  * P2-based Eclipse RCP root directory (one level above the plugins folder)  
    基于P2的Eclipse RCP根目录（plugins文件夹的上一层）

Please make sure there is at least one RCP root to the target source to get the launcher Jar (org.eclipse.equinox.launcher_version.jar) to support launcher debugging  
请确保至少存在一个RCP根目录到目标来源，以获得启动器Jar（org.eclipse.equinox.launcher_version.jar）来支持启动调试  

  > If the number of bundles or objects in the target source changes, you can click the `Reload` button on the toolbar to reload  
  > 如果目标来源内Bundle数量或对象发生变化，可点击工具栏`Reload`按钮进行重新加载  

## Add frameworks support 添加框架支持

In the `Project Stureture View`, right-click to select Module, click `Add frameworks support...` in the menu, and check `Eclipse PDE Partial` framework support  
在`项目结构视图`中，右键选中模块，点击菜单中的`添加框架支持...`，勾选`Eclipse PDE Partial`框架支持  

  > If you need support for other languages such as Kotlin, please add the corresponding framework support yourself, and download the Bundle Jar from the [Kotlin and OSGI](https://kotlinlang.org/docs/kotlin-osgi.html) Web and add it to `Eclipse Target`   
  > 如需Kotlin等其他语言支持，也请自行添加对应的框架支持，并在[Kotlin and OSGI](https://kotlinlang.org/docs/kotlin-osgi.html)Web中下载Bundle Jar并添加到`Eclipse Target`中  
  
  > If there is no `META-INF/MANIFEST.MF` file under Module Root, the plugin will automatically create this file and create `plugin.xml` under Module Root  
  > 如模块根目录下没有`META-INF/MANIFEST.MF`文件，插件将自动创建该文件，并在模块根目录下创建`plugin.xml`  

## Resolve workspace 重新解析工作空间

Right-click any node in the `Project Stureture View` and click `Resolve Worksapce` in the menu. This action will perform the following actions:  
在`项目结构视图`任意节点右键，点击菜单中的`Resolve Worksapce`，该动作会执行以下动作：  

  1. Resolve the target platform's Bundle and its dependency tree  
     重新解析目标平台的Bundle及其依赖树  
  2. Add a global library  
     添加全局库  
  3. Parse the `MANIFEST.MF` file for each Module that adds support for the `Eclipse PDE Partial` framework  
     解析每个添加了`Eclipse PDE Partial`框架支持的模块的`MANIFEST.MF`文文件  
  4. Add the library dependencies and inter-Module dependencies set in `Require-Bundle` in `MANIFEST.MF` to the Module  
     为模块添加`MANIFEST.MF`中`Require-Bundle`中设置的库依赖和模块间依赖  
  5. Add the settings in `Bundle-ClassPath` in `MANIFEST.MF` to the runtime library dependency for Module  
     为模块添加`MANIFEST.MF`中`Bundle-ClassPath`中设置到运行时库依赖  
  6. Add library dependencies set in `build.properties` to Module  
     为模块添加`build.properties`中设置的库依赖  
  7. Adjust the order of dependencies  
     调整依赖顺序  
  8. Create or modify the content and resources of the Artifacts packaged Jar  
     新建或修正部署打包Jar的内容和资源复制  

## Change binary output for packaging 调整打包时直接复制的资源

Enter the [Project Structure](https://www.jetbrains.com/help/idea/2022.1/project-settings-and-structure.html) dialog, switch to the `Project Settings > Facets` page, select the `Eclipse PDE Partial` of the target Module, adjust the checked content in the `Binary Output` list, the plugin will automatically adjust the resources copied directly in `Artifacts`   
进入[项目结构](https://www.jetbrains.com/help/idea/2022.1/project-settings-and-structure.html)对话框，切换至`项目设置 > Facets`页，选择目标Module的`Eclipse PDE Partial`，调整`Binary Output`列表中勾选内容，插件会自动调整`部署`中直接复制的资源  

  > Do not use `Mark Directory as > Resources Root` in `Project Stureture View` to make IDEA automatically copy resources when packaging Artifacts, because IDEA only copies the contents of the directory and does not include the directory, and Eclipse RCP directly when debugging Read the content of the structure under the Module Root, so the folder structure cannot be adjusted to use the functions provided by IDEA  
  > 不在`项目结构视图`中使用`将目录标记为... > 资源根`来使IDEA在打包部署时自动复制资源，是因为IDEA只复制目录下内容而不包含该目录，而Eclipse RCP在调试时是直接读取模块根下结构内容，因此无法调整文件夹结构来使用IDEA提供的功能  
  
## Coding 编写代码

Write code normally (Java, Kotlin, etc.), and automatically add `Require-Bundle` or `Imported-Package` according to the `Inspection` popped up by IDEA  
正常编写代码（Java、Kotlin等），根据IDEA弹出的`检查`完成自动添加`Require-Bundle`或`Imported-Package`  

Edit the `MANIFEST.MF` file and complete the corresponding content according to the prompts. `Require-Bundle` can be clicked to jump to the `MANIFEST.MF` file of the target Bundle. For more automatic completion functions, see MANIFEST.MF (the help page is not completed)  
编辑`MANIFEST.MF`文件，根据提示完成对应内容编写，`Require-Bundle`可点击跳转至目标Bundle的`MANIFEST.MF`文件，更多自动完成功能见MANIFEST.MF(帮助页未完成)  

Edit the `plugin.xml` or `fragment.xml` file, the dynamic `XML Schema` is provided by the `source.jar` of the corresponding bundle, and the extension point completes the parsing when parsing the target platform bundle  
编辑`plugin.xml`或`fragment.xml`文件，动态`XML Schema`由对应Bundle的`source.jar`提供，扩展点在解析目标平台Bundle时完成解析  

  > If there is no Schema for the corresponding extension point, please check whether the Bundle that provides the extension point provides the same version of the `source jar` and the exsd file contained in the jar. If the version does not correspond to the target platform `contents` page adjust the binding  
  > 如无对应扩展点的Schema自动提示，请检查是否提供该扩展点的Bundle是否提供了相同版本的`source jar`及其jar内包含exsd文件，如版本不对应，可在目标平台`contents`页调整绑定  

## Resovle Manifest 重新解析Manifest文件

Open the `MANIFEST.MF` file, add `Require-Bundle` or adjust its version and order, or add `Bundle-ClassPath` content, you need to synchronize the library dependencies of the Module, right-click in the editor, and click the menu `Resolve Manifest` button, this action will perform [Resolve workspace 重新解析工作空间](#resolve-workspace-重新解析工作空间) steps 4-8  
打开`MANIFEST.MF`文件，新增了`Require-Bundle`或调整了其版本、顺序，或新增了`Bundle-ClassPath`内容，需要同步模块的库依赖，在编辑器中右键，点击菜单中`Resolve Manifest`按钮，该动作会执行[Resolve workspace 重新解析工作空间](#resolve-workspace-重新解析工作空间)步骤4-8  

## Run/Debug the application 运行/调试应用程序

In the [Run/Debug Configurations](https://www.jetbrains.com/help/idea/2022.1/run-debug-configuration.html) page, add `Eclipse Application Partial` or `Eclipse Application Remote Partial`, select run after running the product/application  
在[Run/Debug Configurations](https://www.jetbrains.com/help/idea/2022.1/run-debug-configuration.html)页中，添加`Eclipse Application Partial`或`Eclipse Application Remote Partial`，选择运行的产品/应用程序后进行运行  

  > `Eclipse Application Remote Partial` requires the `Wishes-Launcher` remote launcher to assist in remote debugging, debug configuration file generation and launch through RMI, and remote debugging through JDWP. The current last `Wishes-Launcher` available for download version is [v1.3.4](https://github.com/JaneWardSandy/eclipse-pde-partial-idea/releases/tag/v1.3.4)  
  > `Eclipse Application Remote Partial`需要`Wishes-Launcher`远程启动程序协助进行远程调试，通过RMI进行调试配置文件生成和启动，通过JDWP进行远程调试。当前可下载的最后一个`Wishes-Launcher`版本为[v1.3.4](https://github.com/JaneWardSandy/eclipse-pde-partial-idea/releases/tag/v1.3.4)

## Packaging Jar file 打包Jar文件

`Artifacts` compilation using IDEA's build system, other JVM language compilation support provided by IDEA  
使用IDEA的构建系统进行`部署`编译，由IDEA提供的其他JVM语言编译支持  

Select `Build > Build Artifacts...` in the menu, select the corresponding `Artifacts` in the pop-up menu to package, see [Project Structure](https://www.jetbrains.com/help/idea for the file path after packaging /2022.1/project-settings-and-structure.html) the `Output Directory` path set in the `Project Settings > Artifacets` page of the dialog  
在菜单中选择`构建 > 构建工件...`，在弹出菜单中选择对应的`部署`进行打包，打包后文件路径见[Project Structure](https://www.jetbrains.com/help/idea/2022.1/project-settings-and-structure.html)对话框中`项目设置 > 部署`页中设置的`输出目录`路径