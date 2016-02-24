Dynamics CRM与微信集成简单演示
===

说明
--
Microsoft Dynamics CRM是一套完整的客户关系管理（CRM）解决方案，通过熟悉且自然的微软 Outlook界面为各种规模的企业提供智能、灵活和可扩展的专属解决方案。它帮助企业构建统一的客户资料平台，建立协同运作的销售，市场活动和客户服务管理流程，同时与决策分析工具无缝整合， 帮助企业发现、赢得更多商机，提供优质的产品和服务，发展长久而稳固的客户关系。

这篇wiki将会完整地演示如何通过Dynamics CRM的自定义扩展来集成微信公众平台的一些信息。

这篇wiki假设你已经安装好了Dynamics CRM并且对这款产品有初步的了解，同时对微软的Ribbon技术以及Web编程有一定的基础。

我们的演示将在Dynamics CRM 2016(on-premises)这款产品上进行。

Dynamics CRM的自定义扩展
---
Dynamics CRM拥有丰富的自定义扩展功能。这些功能有些是面向客户的，有些是面向程序员的。进一步的，有些扩展，比如插件(plugin)和工作流(workflow)是面向服务端的扩展，而Ribbon等技术则是面向前端的扩展。关于Dynamics CRM的自定义扩展的详细说明，可以参考这篇[文章](https://msdn.microsoft.com/en-us/library/gg327974.aspx)，我们这篇wiki中所讨论的技术细节主要集中在[客户端扩展](https://msdn.microsoft.com/en-us/library/gg309637.aspx)中。

### Ribbon

Dynamics CRM在前端上可以用自定义表单来扩展表单的表现形式，也可以通过自定义Ribbon来扩展工具栏。工具栏是Dynamics CRM页面中顶栏的一行，包含进行一些常见的操作和工具。需要注意的是Ribbon常用来指Windows操作系统上如下图所示的工具栏

![Ribbon Example](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/ribbon-example.png)

而Dynamics CRM（非Outlook客户端）默认采用的不是这样的样式，而是一种Dynamics CRM特有的样式，被称作Command Bar。但是两者采用的是同样的机制（均为Ribbon的技术）来表示的，所以我们接下来所提及的所有Ribbon技术，对于Command Bar是同样适用的。

### 自定义命令

我们接下来会看到，Ribbon所编辑的工具栏，在被点击的时候会调用的相应的js库来完成自定义动作。Dynamics CRM对于使用js脚本有一些基本的要求，具体的可以参考这篇[文章](https://msdn.microsoft.com/en-us/library/hh771584.aspx)。

最重要的一点是，我们在编辑**为Ribbon调用的**js库时，最好不要使用jQuery，原因在上面的文章中已经有阐述。为此，我们需要解决两个问题：

  1. 重新包装`XmlHttpRequest`，使`ajax`调用简单
  2. 需要另外一套机制来帮助我们方便地使用dom

第一个问题我们在代码中自己完成，具体的可以参考[代码](https://github.com/msopentechcn/dynamicsCRM-wechat-example/blob/master/libWechatDemo.js#L11-L34)

第二个问题，我们可以使用Dynamics CRM提供的`XRM`sdk。这部分sdk会自动载入到Dynamics CRM的页面中，无需我们自己加载，并且提供了一些方便的机制来帮助我们操作页面上的控件。具体的，请阅读[参考手册](https://msdn.microsoft.com/en-us/library/gg328255.aspx)

需求
---

在这个示例中，我们将会为Dynamics CRM的`信件`实体添加一个按钮，这个按钮自动获取微信公众号的一些信息，并且将这些信息格式化后添加到信件的内容中。

流程演示
---

#### 1. 准备Ribbon Workbench

Ribbon的机制过于复杂，直接编写Ribbon的XML文件会带来巨大的工作量。好在已经有人帮我们编写好了相应的工具，在这个示例中我们将会使用[Ribbon Workbench](https://www.develop1.net/public/Download%20Ribbon%20Workbench%202013.aspx)这个工具来完成对Ribbon的编写。

我们首先下载Ribbon Workbench的zip包备用，之后登陆到Dynamics CRM上，切换到`设置`\`解决方案`，然后单击`导入`，选择我们已经下载好的zip包，按照导航的提示完成导入。确认Ribbon Workbench出现在你的解决方案列表中。Ribbon Workbench正常工作需要SilverLight，这意味着你不能在SilverLight不兼容的浏览器(比如较新的Google Chrome)上运行它。

#### 2. 新建一个解决方案

之后，我们需要新建一个用于配置`信件`的解决方案。同样在解决方案列表，单击`新建`，信息栏中任意填写自己可识辨的信息。发布者选择默认发布者即可。

然后，在`组件\客户端扩展`中，单击`添加现有\应用程序功能区`，添加一个`Application Ribbon`。

我们的示例是为`信件`添加一个自定义按钮，所以我们需要把`信件`实体添加到解决方案中。在`组件\实体`中，单击`添加现有`，选择信件，添加到解决方案中。

继续添加我们所需要的web资源。在`组件\Web资源`，单击新建，如图填写信息

![Add libWechat](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/create-libwechat.png)

然后在`内容\类型`中`脚本(JScript)`，单击上载文件，上传示例中的[libWechatDemo.js](https://github.com/msopentechcn/dynamicsCRM-wechat-example/blob/master/libWechatDemo.js)，这个库将会在之后被Ribbon按钮调用。保存并发布这个资源。

然后类似的，上传两张按钮图片，命名为icon16和icon32，注意将资源类型选择为PNG。

完成后，解决方案应该具有如下组件

![Components](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/components.png)

保存并退出，进入下一步。

#### 3. 添加自定义按钮

在解决方案列表中打开Ribbon Workbench，在其加载完毕后，选择我们刚刚添加的`Wechat Demo`解决方案。之后Ribbon Workbench会下载解决方案，并且加载Ribbon设定。

我们建议你在正式开始前，先阅读一下`Ribbon Workbench`提供的[阅读材料](https://ribbonworkbench.uservoice.com/knowledgebase/articles/71374-1-getting-started-with-the-ribbon-workbench)，对其有一定的基本了解。

首先，我们创建一个自定义命令。在`ENTITIES`中选择`letter`，表明我们要创建一个针对`信件`实体的命令。在`Solution Elements`中，右击`Commands`，选择`Add New`，展开`Commands`，选定刚刚创建的新命令，将其id修改为`new.letter.FetchWechat.Command`，然后单击`Actions`旁的解决方案组件按钮，在弹出的对话框中单击`Add`，选择`Javascript Function Action`，单击确定。单击`Library`旁的按钮，选择我们之前添加到`WechatDemo`解决方案中的js库，然后`FunctionName`填写`wechat.fetch`。最后Actions如下所示

![Actions](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/add-action.png)

保存后我们就创建了一个自定义命令。

之后我们创建新的按钮。在`TOOLBOX`中拖拽Button到`FORM`中你想要的任意位置，然后选择新建的Button，在`Behaviour`中，选择我们刚刚创建的命令`new.letter.FetchWechat.Command`，然后在`Image16by16`和`Image32by32`中选择我们上传的两张按钮图片，然后修改`Labels`中的信息使其具有可读性，可选的，你也可以修改一下Button的id，但是我们在之后并不会引用到这个id，所以这个修改在这里无关紧要。

最后的Button信息看起来是这样的。

![Button info](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/button-info.png)

Command Bar应该具有如下类似的外观

![Button bar](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/button-bar.png)

之后单击Ribbon Workbench的`Publish`按钮，自定义按钮将会被应用。

#### 4. 测试

**安全性说明**

我们为了示例部署的方便，在客户端使用了微信公众平台的AppSecret来获取公众平台的访问权限，这在实际环境中是**非常不推荐而且极其危险的**。同时，因为公众平台的这部分API本身不是设计来在客户端调用的，所以我们在运行示例的时候会遇到`CORS`安全策略的阻止，为了正确运行这个示例，请关闭浏览器的相应安全策略。


关闭Ribbon Workbench，切换到`销售\活动`，单击工具栏中的信件，在信件的编辑页面中我们可以看到我们新添加的按钮。单击这个按钮，按照提示输入微信公众平台AppID和AppSecret，之后我们的js脚本会导入拉取的平台用户统计信息到信件的说明中，最终效果如图

##### 1) 填写基本信件，单击FETCH WECHAT按钮

![step 1](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/button-step1.png)

##### 2) 按照提示填写AppID和AppSecret

![step 2](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/button-step2.png)

##### 3) js将会自动将格式化的信息填写到信件中

![step 3](https://raw.githubusercontent.com/msopentechcn/dynamicsCRM-wechat-example/master/wiki-pics/button-step3.png)