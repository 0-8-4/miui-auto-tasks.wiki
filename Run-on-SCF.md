# 腾讯云函数

云函数（Serverless Cloud Function，SCF）是腾讯云为企业和开发者们提供的无服务器执行环境，帮助您在无需购买和管理服务器的情况下运行代码。您只需使用平台支持的语言编写核心代码并设置代码运行的条件，即可在腾讯云基础设施上弹性、安全地运行代码。SCF 是实时文件处理和数据处理等场景下理想的计算平台。（[Source](https://cloud.tencent.com/document/product/583)）  

腾讯云函数为云函数 SCF 用户每月提供一定量的免费资源额度，作为签到用途绰绰有余。


## 快速上手

### 配置 `config.env`
+ 下载最新 [SCF Release](https://github.com/0-8-4/miui-auto-tasks/releases/latest)   
  末尾标注为 `scf` 的 zip 即为 SCF 专用  
  命名如 `miui-auto-tasks-v1.3.3-scf.zip`  
  1. 直接解压并修改 `config.env` 配置文件  
     并再次压缩为 zip 压缩包
  2. 暂不修改
     在 [部署云函数并设置触发器](#部署云函数并设置触发器) 的步骤 6 在腾讯云控制台进行修改

### 注册并开通腾讯云 SCF 服务
1. 在 [腾讯云](https://cloud.tencent.com/login) 注册账户
2. 进行 [实名认证](https://console.cloud.tencent.com/developer/auth)
3. 开通 [云函数 SCF](https://console.cloud.tencent.com/scf) 服务

### 部署云函数并设置触发器
1. 创建 [新建云函数](https://console.cloud.tencent.com/scf/list-create?createType=empty) 
2. 选择自定义创建
3. 基础配置  
  函数类型: `事件函数`  
  函数名称: `自定义或随机`  
  地域: `广州`  
  部署方式: `代码部署`  
  运行环境: `Python3.6`
4. 函数代码  
  提交方法: `本地上传zip包`  
  执行方法: `index.main_handler`
5. 点击 `完成` 并 `确认跳转`
6. `函数管理` - `函数代码`  
  编辑 `config.env` 配置文件  
  或在 步骤4 编辑好后再次压缩为 zip 再上传
7. `触发管理` - `创建触发器`  
  触发版本: `默认流量`  
  触发方式: `定时触发`  
  定时任务名称: `自定义或随机`  
  触发周期: `每1天（每天0点0分执行一次）`  
  附加信息: `否`  
  立即启用: `✅启用`  
8. 点击 `提交` & `Enjoy`

## 遇到问题
+ [New Issue](https://github.com/0-8-4/miui-auto-tasks/issues/new)