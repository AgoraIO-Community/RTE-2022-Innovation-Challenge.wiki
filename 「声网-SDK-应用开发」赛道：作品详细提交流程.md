欢迎大家提交作品，参考「声网 SDK 应用开发」赛道作品详细提交流程。


## 1、Fork & Clone 大赛主仓库

进入官方 GitHub 项目 [地址](https://github.com/AgoraIO-Community/RTE-2022-Innovation-Challenge) ，将官方仓库 fork 到自己的 GitHub 账户中，并将 fork 的仓库 Git Clone 到自己的本地；

参考命令：`git clone git@github.com:自己的 GitHub 名/RTE-2022-Innovation-Challenge.git --depth 1`

## 2、在本地添加作品文件

在自己电脑按照下面步骤添加你的作品相关文件
- 在 Clone 到本地的项目「RTE-2022-Innovation-Challenge/Application-Challenge」目录下复制一份「项目序号-队伍名-作品名」文件夹，将复制出来的文件夹按照格式重命名为符合自己团队的信息，例如：“项目 1-哈哈队-嘿嘿项目”

- 将自己的作品代码以及其他附件文件（能全方位展示你的作品亮点的资料）全部放在上面创建好的“项目序号-队伍名-作品名”的文件夹中；

- 在上面创建好的“项目序号-队伍名-作品名”的文件夹中也有一个 [README.md](https://github.com/AgoraIO-Community/RTE-2022-Innovation-Challenge/blob/main/Application-Challenge/%E9%A1%B9%E7%9B%AE%E5%BA%8F%E5%8F%B7-%E9%98%9F%E4%BC%8D%E5%90%8D-%E4%BD%9C%E5%93%81%E5%90%8D/README.md) 文件，请按照要求补充内容。

**_注⚠️：
对于一些大文件（大于5M），比如 音频、视频文件，不建议直接放到仓库中推向 GitHub，这样操作会非常慢，甚至经常会提交不成功，建议您可以把它们放到您的网盘或者视频网站，将最终可以访问的在线地址贴在您作品 README.md 文件的合适位置。_**


## 3、提交项目并且推送到 GitHub 中

完成步骤 2 后，按照 Git 流程，将本地内容推送到你自己的 GitHub 仓库中，对于一些 log 等临时文件请不要提交（ignore），可以在自己的文件夹下创建 「.gitignore」隐藏文件，.gitignore 文件可以在这里复制一个模版 https://github.com/github/gitignore

提交流程如下：
git add ./
git commit -m 'xxxx'
git push origin main // 如果你在 fork 和 clone 时没有特别设置，这里默认是 origin main

## 4、提交合并请求（Pull Request）
在刚才推送成功的自己的 GitHub 仓库中，创建一个“New pull request ”
操作路径：你的仓库 → 「Pull requests」Tab → New pull request - > 选择提交分支，一般按照默认 → 填写提交备注信息 →「Create pull request」 。

## 5、代码审核及合并

完成上面操作，就可以通知你所在项目小组的工作人员，进行 Review & Merge，等待反馈结果。