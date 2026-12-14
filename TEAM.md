# RepoLens 五人协作计划

## GitHub 账号名单

- [jin-tian666](https://github.com/jin-tian666)
- [qdjia](https://github.com/qdjia)
- [zmyyy668](https://github.com/zmyyy668)
- [agrlovehc](https://github.com/agrlovehc)
- 第五位成员待补充

## 当前开发任务

每位成员先接受仓库邀请，再点对应教程，完成第 1 节后将第 2 节整段复制给 Codex。组长 jin-tian666 负责审核和集成。下表记录任务安排，实际贡献以代码和评审记录为准。

|成员|GitHub 任务|开发分支|操作指南|
|---|---|---|---|
|qdjia|[#1 统计 Git 代码增删量并生成每日提交热力图](https://github.com/jin-tian666/RepoLens/issues/1)|feature/git-analysis|[提示词与提交教程](docs/team/git-analysis.md)|
|zmyyy668|[#2 检测重复函数并给出可解释的分支复杂度分级](https://github.com/jin-tian666/RepoLens/issues/2)|feature/ast-analysis|[提示词与提交教程](docs/team/ast-analysis.md)|
|Agrlovehc|[#3 为离线看板加入深色模式和趋势图交互](https://github.com/jin-tian666/RepoLens/issues/3)|feature/dashboard|[提示词与提交教程](docs/team/dashboard.md)|
||[#4 实现跨仓库排名稳定性对比与 Markdown 实验报告](https://github.com/jin-tian666/RepoLens/issues/4)|feature/testing|[提示词与提交教程](docs/team/testing.md)|

组长检查每个 PR 的 Files changed、测试记录和提交作者，在本地复现后优先选择 Create a merge commit 保留原提交。看板源码合并后由组长运行 python demo.py 更新离线演示，执行 python verify.py 和 node smoke.cjs 验证。报告中据实补充成员信息和提交链接。

## 早期原型计划（仅供回顾）

名单顺序与以下角色编号无关，组长及实际贡献待确认。

建议以“频繁变更的文件是否也包含复杂函数”为共同研究问题。先完成 Flask 的可复现实验和本地展示，再扩展第二个仓库。编号暂代姓名，组长负责建仓和邀请，所有成员均参与编码、测试和报告写作。

|成员|负责内容|验收标准|报告分工|
|---|---|---|---|
|1 组长|整理命令行入口和 SQLite 存储，按分析批次保存数据|连续运行两个窗口，qwerty.sqlite 中两批结果均可按版本和窗口查询|需求、架构、整合全文|
|2|Git 历史统计，增加每月变更趋势|构造含合并提交的小仓库验证统计，复核固定样本 app.py 变更 32 次|数据来源与采样|
|3|AST 函数分析，补充类名和函数限定名|同名方法可区分，嵌套函数独立计分，保留原有测试|算法与局限|
|4|本地可视化页面，读取 CSV|切换分析批次，点击文件可查看函数名、行号、分数，空数据有提示|界面设计和演示截图|
|5|编写窗口对比脚本和端到端测试|同一版本分别跑 50、100、200 次变更，输出前五名及重合数量，解释排名变化|实验、测试与结论|

## 协作接口

首版以 results 下的 sample.csv、files.csv、functions.csv 为约定。每个窗口使用独立输出目录，保留已有列名，新增字段追加在末尾。成员 4 和 5 可直接使用现有样本并行开发。组长先拆出 Git 和 AST 模块，成员 2 和 3 分别维护，避免同时修改入口。

## 建议进度

- 12 月 14–16 日：组长创建 GitHub 仓库、邀请成员、标记原型基线。各成员用本人账号提交实际工作，保留测试和评审记录。
- 12 月 17–22 日：完成模块和单元测试，交叉检查结果。
- 12 月 23–26 日：联调页面，完成三组窗口实验，冻结数据和截图。
- 12 月 27–29 日：合并报告，填写姓名、学号、实际贡献及提交链接，在新目录复现。
- 12 月 30 日：建议组长向助教邮箱发送电子版并提交纸质版，每组各一份。课程要求元旦前提交，按助教另行通知提前调整。
