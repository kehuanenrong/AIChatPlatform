# 拿到代码文件后的配置

    拿到代码文件，解压后，先看文件结构，practical_training文件夹下，wcc中的是后端java项目代码，wcc_ui中的是前端页面，file_server中保存的是图片文件（用户头像）。

    如果想使用IDEA打开后端代码的话，可以打开再IDEA中选中wcc这个文件夹就行，同理，使用前端开发工具打开wcc_ui文件夹即可。

## 1.Maven的刷新

    大家都有打开别人代码后一堆报错的困扰，其实是因为你只拿到了别人的代码，代码所需的包或者资源其实是没有的，这时候就需要maven来下载资源到我们本地了，教程很简单，打开后端中的pom.xml文件，然后打开maven插件，点击刷新图标即可，稍等一会儿后，代码所需的资源就会下载到我们的本地。此时，代码就不会再报红了。

## 2.后端resources文件夹下的application.yml文件![1768315440327](image/Readme/1768315440327.png)

![1768269011503](image/Readme/1768269011503.png)

## 3.后端controller文件夹下的FileUploadController.java

![1768269681942](image/Readme/1768269681942.png)

## 4.后端config文件夹下的WebMvcConfig.java

![1768315723544](image/Readme/1768315723544.png)

    需要注意的是，上述总共有三个地方需要改代码文件的地址，这三个的地址都是相同的，"/practical_training/file_server"不用改，practical_training文件夹中的就是代码文件，所以只需要改将"/practical_training/file_server"前面的地址替换成你的就好了。

## 5.创建数据库和数据库表

### 5.1 创建数据库

请打开navicat,点击创建数据库，数据库名称为wiseclientcloud,字符集为utf8mb4

![1768467626308](image/Readme/1768467626308.png)

数据库建好之后，先执行wiseclientcloud.sql中的sql语句，再执行insert_admin_user.sql中的sql语句

![1768316327842](image/Readme/1768316327842.png)

    都执行完之后，数据库和数据库表就创建好了，同时还会在users表中插入一条管理员账户，用户名是admin，密码是123456。用户可以使用此账户来登录，也可以自己注册账号进行登录。

## 6.启动后端项目之后，接着在wcc_ui文件夹的html目录下，找到index.html文件，使用用浏览器打开此文件即可即可（建议使用vscode,安装live server插件，安装之后右键html文件，点击open with live server，会自动打开浏览器启动网页），这样就可以看到网页的展示了。
