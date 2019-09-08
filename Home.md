## jdao 2.0.0变动点
####  1、底层更换了数据源
默认使用阿里druid，配置文件默认使用druid_datasource.properties，将该文件放在classpath下。
如果需要自定义默认数据源，示例代码如下：
```
    DataSourceFacade.setDefault("配置文件名称");
```

#### 2、多数据源配置：
在classpath下添加数据源配置文件，格式同druid_datasource.properties，
程序启动时，将配置的数据源进行注册，注册代码如下：
```
    DataSourceFacade.add("数据源名称", "配置文件名称");
```

#### 3、数据库密码加密
配置示例见druid_datasource_encryption.properties：

加密信息的生产方法：
在命令行中执行如下命令：
```
    java -cp druid-1.1.20.jar com.alibaba.druid.filter.config.ConfigTools you_password
```
输出：
```
    privateKey:MIIBVgIBADANBgkqhkiG9w0BAQEFAASCAUAwggE8AgEAAkEA6+4avFnQKP+O7bu5YnxWoOZjv3no4aFV558HTPDoXs6EGD0HP7RzzhGPOKmpLQ1BbA5viSht+aDdaxXp6SvtMQIDAQABAkAeQt4fBo4SlCTrDUcMANLDtIlax/I87oqsONOg5M2JS0jNSbZuAXDv7/YEGEtMKuIESBZh7pvVG8FV531/fyOZAiEA+POkE+QwVbUfGyeugR6IGvnt4yeOwkC3bUoATScsN98CIQDynBXC8YngDNwZ62QPX+ONpqCel6g8NO9VKC+ETaS87wIhAKRouxZL38PqfqV/WlZ5ZGd0YS9gA360IK8zbOmHEkO/AiEAsES3iuvzQNYXFL3x9Tm2GzT1fkSx9wx+12BbJcVD7AECIQCD3Tv9S+AgRhQoNcuaSDNluVrL/B/wOmJRLqaOVJLQGg==
    publicKey:MFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBAOvuGrxZ0Cj/ju27uWJ8VqDmY7956OGhVeefB0zw6F7OhBg9Bz+0c84RjzipqS0NQWwOb4kobfmg3WsV6ekr7TECAwEAAQ==
    password:PNak4Yui0+2Ft6JSoKBsgNPl+A033rdLhFw+L0np1o+HDRrCo9VkCuiiXviEMYwUgpHZUFxb2FpE0YmSguuRww==
```