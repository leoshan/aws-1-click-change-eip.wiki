Welcome to the aws-1-click-change-eip wiki!

1、Use aws stepfunction 创建更换IP的状态机ChangeLightsailEip，并将更换IP的结果通过SNS服务发送到邮箱。

2、使用lambda函数调用stepfunction里的状态机执行，StartExecution
https://www.youtube.com/watch?v=kpuqc_7DQZA
https://docs.aws.amazon.com/step-functions/latest/apireference/API_StartExecution.html

3、通过HTTP Rest工具调用api，查找aws stepfunctions endpoint

* https://docs.aws.amazon.com/general/latest/gr/step-functions.html

* states.ap-northeast-1.amazonaws.com



_3、使用iphone上的AWS IOT 1-Click APP 通过IOT平台调用stepfunction的函数，实现一键触发更换IP。_


https://ec2.ap-northeast-1.amazonaws.com/?Action=DescribeInstances