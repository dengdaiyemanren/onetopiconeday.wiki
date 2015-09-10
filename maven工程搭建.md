## 下载maven以及maven eclipse插件 ##
maven下载路径：

maven eclipse下载路径：

安装maven以及maven eclipse插件：

## 配置maven ##
### 配置环境变量 ###
MAVEN_HOME = D:\maven\maven\apache-maven-3.3.3

MAVEN = %MAVEN_HOME%\bin

### 配置settings.xml文件 ###
`<localRepository>D:\maven\repository</localRepository> `

`
   <mirror>
      <id>mirrorId</id>
      <mirrorOf>repositoryId</mirrorOf>
      <name>Human Readable Name for this Mirror.</name>
      <url>http://maven.oschina.net/</url>
    </mirror>
`
### 建立父子工程 ###