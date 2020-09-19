Welcome to the springboot-maven-archetype wiki!

## 什么是[Maven archetype](http://maven.apache.org/archetype/maven-archetype-plugin/)
```
简单来说maven archetype插件就是创建项目的脚手架,可以通过命令来创建maven项目，新手分为一下几步

1、先自己创建一个完整的springboot微服务项目,准备好了直接用下面的
git clone https://github.com/shaohuabaishuo/spring-boot-archetype-demo.git


2、可以通过maven的命令将第一步的项目反创建一个脚手架项目，在项目根目录下执行,与主pom.xml的同级目录执行
mvn archetype:create-from-project
```
![从已有的项目反生成脚手架](https://github.com/shaohuabaishuo/img/blob/master/%E4%BB%8E%E9%A1%B9%E7%9B%AE%E7%94%9F%E6%88%90%E8%84%9A%E6%89%8B%E6%9E%B6.gif)

```
3、在第二步的基础上对比修改，然后可以自定义一个自己的Maven archetype。这个就比较麻烦了具体参照maven官网以下是对比教改之后的可以直接用的脚手架。
git clone https://github.com/shaohuabaishuo/springboot-maven-archetype.git

4、第三步脚手架创建成功然后参照下面的使用说明
```

## 使用说明

1、到根目录使用命令

mvn archetype:generate -DarchetypeCatalog=local

![](https://github.com/shaohuabaishuo/img/blob/master/%E8%84%9A%E6%89%8B%E6%9E%B6%E7%94%9F%E6%88%90%E9%A1%B9%E7%9B%AE.gif)

项目创建成功