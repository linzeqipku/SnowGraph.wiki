StackOverflow解析插件：pfr.plugins.parsers.javacode.PfrPluginForStackOverflow

插件配置
-------------------------------

插件配置示例：

    <bean id="xxxx" class="pfr.plugins.parsers.stackoverflow.PfrPluginForStackOverflow">
        <property name="folderPath" value="E:/data/.../qa" />
    </bean>

插件可注入的参数包括：
- folderPath，字符串类型，代表StackOverflow数据文件夹路径。该文件夹下应有5个xml文件：Questions.xml, Answers.xml, Comments.xml, Users.xml, PostLinks.xml。各个文件的格式按照StackOverflow的原始Data Dump的格式组织。

CreationDate：2009-01-07T15:18:38.573