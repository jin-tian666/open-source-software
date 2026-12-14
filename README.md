# RepoLens

小组开发请先看 [任务分工、Codex 提示词与提交教程](TEAM.md#当前开发任务)。

用 Git 第一父提交历史与 Python AST 识别经常变化且分支较多的文件。适用于中小型 Python 仓库。查看 [离线演示](demo/index.html) 或 [课程报告](report.html) 时请先下载再用浏览器打开。

## 从零运行

开发环境为 Windows、Python 3.14.4、Git 2.54。建议 Python 3.11+、Git 2.35+。分析和看板均无需安装第三方库。命令在 RepoLens 目录运行。

~~~powershell
python analyze.py https://github.com/pallets/flask --prefix src/flask --limit 200 100 50
python analyze.py ../sample-requests --prefix src/requests --limit 100 --out output/requests
~~~

第一条命令在临时目录浅克隆公开仓库的默认分支，完成后清理。第二条使用本地仓库。打开 report/index.html 或指定输出目录下的 index.html。切换仓库和窗口，点击文件名查看函数与变更记录。CSV 导出跟随视图，协作页导出共同变更，作者表另见 authors.csv。分析其他项目时按需调整 --prefix，默认扫描整个仓库。可用 --rev 指定本地已存在的版本。若本机 Git 代理不可用，优先使用现有本地仓库。

## 复现固定样本

当前工作区已有两个相邻的 sample-* 目录，可直接运行 demo.py。在新环境先执行前两条命令。演示包不含第三方仓库源码。

~~~powershell
git clone --no-checkout https://github.com/pallets/flask.git ../sample-flask
git clone --no-checkout https://github.com/psf/requests.git ../sample-requests
python demo.py
python verify.py
python -m unittest -v
~~~

demo.py 固定两组终点哈希，每个项目仅解析一次源码，输出 demo/index.html、data.json、qwerty.sqlite 和按项目及窗口分别存放的 CSV。verify.py 逐路径调用 Git 复核。可选的浏览器回归需要 Chrome、Node.js 及 Playwright，在本地安装 npm install --no-save playwright 后运行 node smoke.cjs。

## 数据与限制

- sources.py 导入本地目录或 GitHub HTTPS 地址，metrics.py 读取对象、分析函数与汇总历史，analyze.py 负责导出。view.html、view.js 和 style.css 为看板源文件。
- 同一输出目录下 HTML、JSON 和同名 CSV 会更新，SQLite 的 runs 按项目、终点、目录、请求窗口和基线保存批次。file_metrics 视图可查询各批次文件指标。早期 results 目录仅为旧版原型输出，以 demo 为准。
- 数据包含作者署名、路径、函数名和提交哈希，分享私有项目结果前请检查。仅分析可信仓库；大量文件同时变更时，文件配对的时间和内存开销按文件数平方增长。仅支持 UTF-8 文件路径。
- 工具不会执行被分析代码。统计局限及复现实验见 report.html。TEAM.md 是分工建议，不能用作实际贡献证明。公开发布前需要确定许可证、仓库归属与真实成员信息。

