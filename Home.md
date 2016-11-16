## 中文说明

## [介绍博客][4]


## 这是什么
* 这是一个LABVIEW项目
* 这是[知乎日报客户端 ][1] ,使用[第三方知乎日报 API][2]
* 实现PC端浏览知乎日报

## 预览
* 开始界面
![image](http://github.com/Svizzera/ZhiHuDaily-by-labview/raw/master/data/start.jpg "start")
* 文章界面
![image](http://github.com/Svizzera/ZhiHuDaily-by-labview/raw/master/data/news.jpg "news")

## 外加模块
* JSON解析模块：JSON API（https://lavag.org/files/file/216-json-labview/）
* 进度条模块：WF ProgressBar（安装JSON API时要求安装VI Package Manager，在VI Package Manager中搜索）

##使用注意
由于不同安装路径的原因可能会出现缺少子VI,通常是外加模块安装位置的原因，需要手动指定文件位置。
> 例如：缺少PB_NI-Themed_WireFlow.vi
解决方案：手动指定安装盘符\National Instruments\LabVIEW 2012\examples\WireFlow\WF ProgressBar\Progress bar panels\PB_NI-Themed_WireFlow.vi

##测试运行环境
* LABVIEW 2012 32位
* JSON API        1.3.1.26
* WF ProgressBar  1.0.1.46

## Version
* v1.3.0
* 修复启动网络错误
* 添加注意事项和测试运行环境

## Change Log
* see it [change log][3]

[1]: http://daily.zhihu.com/
[2]: https://github.com/izzyleung/ZhihuDailyPurify/wiki/%E7%9F%A5%E4%B9%8E%E6%97%A5%E6%8A%A5-API-%E5%88%86%E6%9E%90
[3]: https://github.com/Svizzera/ZhiHuDaily-by-labview/releases
[4]: http://blog.csdn.net/svizzera/article/details/51648488
[5]: https://github.com/Svizzera/ZhiHuDaily-by-labview/issues/1
