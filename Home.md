Wel### 1、工具优势

1、只要具备JDK环境
2、知道swagger地址或者swagger文件

就可以一键式生成服务的所有接口测试脚本。
                         
### 2、工具的原理

从本地或者线上swagger的json源数据，再根据自定义的jmeter脚本模板，解析数据后生成各类jmeter组件组装成统一测试脚本文件输出。

### 3、使用方式

 为方便使用，已经封装了命令行工具，下载地址

 解压后，运行bin目录下的启动startup.cmd文件，运行前先设置2个参数值

【SWAGGER_LOCATION】参数：指定swagger的源，可以是本地文件，或者线上的swagger地址。

方式一：线上swagger：
`SWAGGER_LOCATION=http://localhost:18083/v2/api-docs`

方式二：本地swagger的文件：

```
SWAGGER_LOCATION=D:/swagger.json

```

【JMX_FILE_DIR】参数：指定生成jmeter脚本auto_test.jmx生成的位置
`JMX_FILE_DIR=D:/jmeter/`


### 4、生成的结果

整个服务会有一个测试计划，测试计划下有一个线程组，线程组下有公共的配置组件，如自定义变量，Http请求默认值，Http请求头；然后每个controller对应一个脚本控制器，每个接口api对应http请求，每个请求有独立的请求头和结果断言组件。


  ![输入图片说明](https://images.gitee.com/uploads/images/2020/1107/211059_003c5955_1615225.png "2020-11-07_211010.png")


