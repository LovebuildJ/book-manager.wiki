Welcome to the book-manager wiki!

其他问题请提交至Issues!

快速开始请看快速开始章节

本项目使用maven镜像如下：

```xml
<mirrors>
		<mirror>
			<id>nexus-aliyun</id>
			<mirrorOf>central</mirrorOf>
			<name>Nexus aliyun</name>
			<url>http://maven.aliyun.com/nexus/content/groups/public</url>
		</mirror>
		<mirror>
			<id>central</id>
			<mirrorOf>*,!nexus-releases,!nexus-snapshots</mirrorOf>
			<name>Maven Central</name>
			<url>http://repo1.maven.org/maven2</url>
		</mirror>
		<!-- 切换阿里镜像下载maven -->
		<mirror>
		  <id>alimaven</id>
		  <name>aliyun maven</name>
		  <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
		  <mirrorOf>central</mirrorOf>        
		</mirror>
	</mirrors>
```


由于公司maven涉及隐私, 只能将公开的粘贴于此。