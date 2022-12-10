## 如何快速获取填写好后的表单信息？

首先需要满足当日还未打卡，如果当日已经打过卡，请择日再看该教程。每日只有一次提交机会，请严格按照步骤进行操作

1.浏览器打开`https://yqfk.bjut.edu.cn/`

2.将所有打卡项手动填好

3.按F12打开开发者工具，点击网络/Network选项卡，点击清空按钮

![](https://zwhy-1310134253.cos.ap-beijing.myqcloud.com/wiki_1.jpg)

4.点击提交，可以看到右边多出来几条请求，点开daily_form这条

![](https://zwhy-1310134253.cos.ap-beijing.myqcloud.com/wiki_2.jpg)

5.点击`负载`，在最上面一条右键选择复制值

![](https://zwhy-1310134253.cos.ap-beijing.myqcloud.com/wiki_3.jpg)

6.在index.py中将clock函数中的clock_data = [...]删除，然后把刚才复制的粘贴过来，将表单中的所有`null`改成`None`，不然运行会报错，最后保存即可

![](https://zwhy-1310134253.cos.ap-beijing.myqcloud.com/wiki_4.jpg)