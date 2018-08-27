https://blog.csdn.net/john1337/article/details/70174178<br />
eclipse validation功能的弊端<br />
项目中有一些jsp文件暂时用不到，所以里面的问题就没有顾及，结果eclipse部署web项目到tomcat时却出现class not found的异常，当时感到莫名其妙的是：项目编译没有出错啊，到web项目部署的目录（tomcat在启动时会在eclipse的console里面打印出来）看了下，发现class文件没有发布到web项目下，到底是什么问题导致这个现象呢？这时仔细看了下eclipse项目，发现有个jsp文件出现红色错误提醒，到项目的validation规则里面去掉jsp文件的检测然后重新部署，web项目启动正常！<br />