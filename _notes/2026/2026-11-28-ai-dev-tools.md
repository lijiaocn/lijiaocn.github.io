---
title: "AI 开发工具升级（1）：Orca 使用体验"
tags: [独立赚钱]
---

* auto-gen TOC:
{:toc}

## 说明

之前公司资质、开发者账号、收款渠道等要啥没啥，积攒的一堆想法里没有几个值得做成产品的。
只开发用于跑通上架和收款等流程的应用，cursor 也够用，还没有封号/验证的麻烦事。

如今基础的流程已经跑顺，也找到了适合自己的工作模式。
此时需要研究一下新出现的 AI 工具，在接下来模式化的工作流程中，提高效率。

看了一下近期的分享文章，orca 提及频率很高，先看 orca。

## 统一管理多个厂家的 agent  

orca 的[入门介绍][2] 里展示的核心能力是：

**把相同的任务发送给多个 agent 执行，然后选择使用哪个 agent 的产出**。

入门文档里介绍的是手摇的操作方式，多 agent 产出对比需要这么操作：

* 先创建一个 project，关联到代码或者工作目录
* 在 project 中创建多个 worktree，自动创建对应 branch，人工指定使用的 agent
* 把任务提示词在每个 worktree 对话框里发送一遍，等待结果
* 对比所有 worktre 结果，选用其中一个

worktree 不是稀奇的用法，主流的 agent 都支持。
orca 的创新点在于它能同时驱动多个厂商的 agent。在一个软件中给不同厂商的 agent 下发任务，在一个软件里查看各个 agent 的产出。不需要在每家的 agent 之间来回切换。

创建多个 worktree，然后给它们发送同样的任务提示词：

![orca 的 worktree 列表]({{ site.img }}/orca-worktree-list.png)

worktree 需要的 branch 自动创建：

![orca worktree 关联的branch]({{ site.img }}/orca-worktree-branch.png)

每个 worktree 有独立的窗口，对比产出的时候需要进入每个 worktree 查看：

![orca worktree 独立的 tab 组]({{ site.img }}/orca-worktree-tabs.png)

删除 worktree 就可以把不满意的产出清理干净，改动以及相应的 branch 都会清理：

![orca worktree delete]({{ site.img }}/orca-worktree-delete.png)

## 自动编排 agent 间协作

orca 入门文档介绍的手摇操作，显然易见的麻烦。
文档里标记为实验阶段的 orchestration 功能，更能展示出 orca 的能力：通过提示词直接指示 worktree 的创建以及驱动本地多个 agent 协作。

orchestration 能力当前需要手动开启。进入 setting 页面搜索 orchestration，点安装。
安装过程就是在本地的 agent 中添加 orchestration skill。

之后可以在任何一个会话里用提示词触发编排：

![在会话用提示词触发编排]({{ site.img }}/orca-orch-prompt.png)

编排过程中创建的 worktree 挂在发起编排的 worktree 目录下：

![编排发起的 worktree]({{ site.img }}/orca-orch-worktree.png)

有了 orchestration，orca 的可玩性大大提高。

不同 agent 分别负责不同的工作，这可比多个 agent 并发做同样的工作更有价值。

## Bot 更上一层

Orca 近期还推出了 bot 功能。看了一下使用说明，bot 是比 agent、project 更高的层级。

Orca 自下而上有这么几个层级：

* worktree：一个开发分支，有一个具体的任务，人在其中操作的的是单个任务，看每一步的反馈。
* worktree group：通过 orchestration 创建的一组 worktree，人批量下发任务后等结果。
* project：一个代码仓库或项目根目录，最小的业务单元，人看到一个业务单元的全貌。
* bot: 人的职能下属，协助人管理全部业务

如果套用公司的结构：人是总经理，bot 是总经理办公室，project 是业务部门，worktree group 是小组，worktree 是一线员工。没有 bot 之前，总经理直接视察指挥 project 内的动作，有了 bot 之后，总经理向 bot 提想法，bot 下发到 project。

比如，我创建了一个小助理 bot。要安排某个任务的时候，只需要在小助理的对话框描述清楚。
小助理自动到对应的 project 中创建 worktree 、以及驱动任务执行。

![小助理 bot]({{ site.img }}/orca-bot.png)

![小助理 bot]({{ site.img }}/orca-bot-chat.png)

另外 bot 支持远程，在 A 设备上给 B 设备里的 bot 发指令。这意味着可以通过一台手机驱动多个设备的上 orca 工作。

[1]: https://orca.dev/ "orca"
[2]: https://orca.dev/docs/first-session "orca: Your first 3-agent session"
