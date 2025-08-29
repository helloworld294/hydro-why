# hydro-why

### 介绍
hydro(Hydro - Next generation high performance online-judge platform - 新一代高效强大的信息学在线测评系统 (a.k.a. vj5))
来自why的二开版本，使用请您注明仓库地址，谢谢
当前的二开内容：
1.美化首页
<img width="1761" height="976" alt="image" src="https://github.com/user-attachments/assets/540601e5-2236-402d-bcfe-05541fd912ba" />
2.最近提交统计
<img width="1779" height="587" alt="image" src="https://github.com/user-attachments/assets/797d0e9a-a39a-434d-9086-198220717506" />
3.简易课程（路游改了）
<img width="2757" height="731" alt="image" src="https://github.com/user-attachments/assets/9a0cff47-f852-4425-b987-68a99e88b878" />
4.圆角
5.自定义难度以及AC率
<img width="496" height="299" alt="image" src="https://github.com/user-attachments/assets/4d209629-d669-4905-8280-ed35a1d81025" />
### 如何安装
#### 依赖
本项目在hydro开发板二开，在安装之前，请注意您的依赖问题。
- 系统要求：Hydro开发环境目前仅支持 Linux 系统，如您使用 Windows 请使用 WSL2 。
- MongoDB：Hydro 需要 MongoDB 提供数据库服务。
- NodeJS：请安装 NodeJS >=18 版本。（若使用 apt 请使用 nodesource 提供的源替代官方源） （推荐使用 nix ，可通过. <(curl https://hydro.ac/nix.sh) 快速安装）
- yarn：安装 yarn 前请先完成 NodeJS 安装。 nix-env -iA nixpkgs.yarn 或 npm install -g yarn
- 若需要使用 hydrojudge 请参照 hydrojudge 插件说明 部分完成沙箱的安装配置。
有两种选择
1.（不推荐）手动安装依赖
2. （推荐） 您可以先运行hydro生产模式脚本 
安装和安装后的所有操作均需要在 root 权限下进行！（sudo su 输入用户的密码, 或 su - 输入 root 账户的密码）。
运行下面的脚本，等待几分钟即可（建议复制防止敲错）：
```
LANG=zh . <(curl https://hydro.ac/setup.sh)
```
然后 pm2 stop hydrooj
#### 安装
```
git clone https://gitee.com/whysblog/hydro-why.git  /root/Hydro --recursive # 下载至 /root/Hydro 文件夹
cd /root/Hydro # 进入工作目录
yarn # 安装依赖包
yarn build:ui:production # 编译前端
```
### 如何启动以及配置
#### 启动
支持如下启动参数：
- --port=2333 指定启动端口
- --debug 启用开发模式
- --watch 启用热重载（实验性）

使用 ```yarn debug --port=2333 --watch``` 启动 Hydro，并在后台运行 ```yarn build:ui:dev，```可以对前端源码进行实时转译，在反复修改时可节省编译时间。启动完成后，您可以在 8000 端口访问到 Hydro 实例，且前端的任何更改将即时生效。（后端热重载可能存在 bug，部分模块修改后可能仍需重启才能生效）
请注意：此功能仅在启用了 @hydrooj/ui-default 插件的情况下才会生效。

- 如果您使用第一种方式完成依赖处理，首次启动会要求您填写数据库连接信息。请根据您数据库的安装填写（若无密码则留空）
请按照下文说明创建管理员账户即可正常使用。
#### 插件
开发环境部署完成后默认不启用任何插件。

所有官方插件均随源码仓库下载到安装文件夹的 packages 子文件夹下，可以通过下面的命令启用官方插件（以启用 @hydrooj/ui-default 为例）：

```yarn hydrooj addon add @hydrooj/ui-default```

对于非官方插件，下载后通过下面的命令启用即可（以启用位置在 /root/addon 下的插件为例）：


```yarn hydrooj addon add /root/addon```
### 配置反向代理
## 未尽事宜请您访问docs.hydro.ac
