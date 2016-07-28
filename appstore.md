# AppStore需求与设计实现文档

- 项目简介
- 功能需求
- 项目进展
- 设计实现
- 存在问题

# 项目简介

本项目属于openthos项目的一部分，提供AppStore基本功能和系统OTA管理功能

## 功能需求

* 排行功能
  * [x] 首页按下载量进行排行
  * [x] 获取App详细信息和下载
* 游戏分类功能
  * [x] 通过点击相应的分类展现游戏app的列表
  * [x] 获取App详细信息和下载
* 应用软件分类功能
  * [x] 通过点击相应的分类展现应用软件的列表
  * [x] 获取App详细信息和下载
* 下载管理功能
  * [x] 软件下载的断点续传功能
  * [x] 实现下载，暂停，继续功能
  * [x] 显示和清除下载历史
  * [x] 进度条功能
  * [x] 下载完成之后安装功能
* App详情信息展示功能 
  * [x] 获取App的作者，下载次数，大小等信息
  * [x] 评论功能
  * [x] 下载功能
* OTA管理功能
  * [x] 下载系统镜像功能
  * [x] MD5文件校验功能
  * [x] 自动重启功能
  * [x] 版本检测功能
* 搜索功能
  * [ ] 模糊搜索
* 下拉刷新
  * [ ] 评论的下拉刷新功能
  * [ ] 软件列表的下拉刷新功能
* 用户管理
  * [ ] 用户注册
  * [ ] 用户登陆
  * [ ] 用户基本信息展示和修改
  * [ ] 同步用户下载记录
* App更新管理
  * [ ] 检测更新
  * [ ] 一键更新
  * [ ] 单个更新



 [详情信息](https://github.com/openthos/display-analysis/blob/master/repo/APP%20Store需求文档.pdf)

# 存在问题

| 简述 | 类别 | 备注
|---|---|---|
|无法双面打印|打印||
|无缺纸提示|打印|CUPS本身不支持，某些驱动可能支持|
|网络打印任务状态不追踪|打印任务

# 项目进展

|开始时间|结束时间|内容
|---|---|---|
|2016-01-25|2016-02-24|调研桌面Linux打印情况，初步制定基于CUPS的驱动移植方案。
|2016-03-03|2016-03-13|针对HP P1108打印机，确定一个最简移植方案（foo2zjs + ghostscript），进行尝试。
|2016-03-14|2016-03-28|同时进行静态编译移植、基于bionic移植两种尝试，学习安卓打印服务插件制作。
|2016-03-29|2016-04-17|整合移植的打印驱动和安卓打印服务插件，制作针对HP P1108的打印DEMO，验证方案可行。
|2016-04-18|2016-05-30|移植、整合包含CUPS，ghostscript，foo2zjs等Linux程序的数据包，实现在Android下运行并打印。制作安卓打印程序对接CUPS程序。
|2016-06-01|2016-06-30|完成打印程序基本功能及数据包（期末考试时期工作较少）
|2016-07-01|2016-07-30|测试并完善网络打印功能，完善数据包（包含cups,cups-filter,ghostscript,foo2zjs,epson驱动，奔图驱动，hpcups && hplip plugin，samba等），整合程序进Openthos系统，编写开发文档。

# 设计实现

请按以下步骤依次进行。

## 构建 && 安装

请查看：[BUILDING.md](https://github.com/openthos/printer-analysis/blob/master/doc/zh/BUILDING.md)

## 制作CUPS数据包

请查看：[MAKING_A_CUPS_COMPONENT.md](https://github.com/openthos/printer-analysis/blob/master/doc/zh/MAKING_A_CUPS_COMPONENT.md)

## 开发打印程序

请查看：[APP.md](https://github.com/openthos/printer-analysis/blob/master/doc/zh/APP.md)
