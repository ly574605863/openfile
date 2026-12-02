# TeamHub：把远程开发任务带进协作工作台

TeamHub 是一个面向远程开发的协作工作台。你可以在聊天里提出需求，也可以在任务页创建任务，按项目查看进度、执行记录和产物。

## 一项任务怎么跑起来

本地工作台接收需求并记录状态。远程 Runner 接单后，在 OpenSandbox 中准备独立的代码工作区，执行修改和测试，再把补丁、日志和执行事件返回给工作台。启用 GitHub 发布后，审阅通过的改动可以提交为 PR。

## 系统架构

```mermaid
flowchart LR
    subgraph Local["本地服务"]
        UI["聊天与任务页"]
        Taskboard["任务工作台<br/>记录任务与进度"]
        UI --> Taskboard
    end

    subgraph Cloud["云端执行"]
        Runner["Runner<br/>接单与调度"]
        Sandbox["OpenSandbox<br/>隔离工作区"]
        Runner -->|准备工作区并执行| Sandbox
        Sandbox -->|返回补丁与测试日志| Runner
    end

    Taskboard -->|派发远程任务| Runner
    Runner -->|回传状态、事件与产物| Taskboard
```

## 项目附件

![GitHub 风格的 404 插画](./404.svg)

原始 PNG 文件（每张包含一个 ZIP 分片）：

[photo-01.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-01.png) · [photo-02.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-02.png) · [photo-03.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-03.png) · [photo-04.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-04.png) · [photo-05.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-05.png) · [photo-06.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-06.png) · [photo-07.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-07.png) · [photo-08.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-08.png) · [photo-09.png](https://github.com/ly574605863/openfile/raw/refs/heads/master/photo-09.png)
