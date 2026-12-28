# 器材仓批次追溯与临期缺货预警看板 · 1.0
供应链 · Visual Coding 数据看板 · 困难

仅发题时分发 brief/task.md 与整个 inputs 文件夹。参考方保留 reference/index.html、serve.mjs、rubric 文件夹和 SOURCES.md。数据与界面为中文，采用合成业务快照。

## 构建与操作
1. 全包解压，进入本文件所在目录。使用 Node.js 22 和支持现代 JavaScript 的 Chromium。无 npm 依赖、无需安装脚本或编译，HTML 内含原生 JS、CSS 与 SVG。
2. 在终端执行 `node serve.mjs`，保持进程运行。将打印的本机地址连同随机端口复制到浏览器，打开根路径。服务只监听回环地址，仅提供页面与 inputs/stock.json。不要直接双击 reference 内源文件。
3. 默认显影套液已有 9 件预览。确认出库一次，改成 6，点击短缺提示。点 A01 或 B02 复核扣减。清空筛选回 FX 与最早可选日，重置演练才清除模拟单。
4. 用 Ctrl+C 停止。测试其他合规样本时在副本按字段字典改 JSON 后刷新。无需联网、账号或数据库。适用范围是题内可信、结构合法的固定输入，不接生产系统。

## 选题设计
重点为有保质期且允许局部冻结的库存分配。必须用历史明细重建账面量，再对合格库存排序和试算，跨库位出库后还要可回查原流水。单纯的库存排名或阈值变色无法完成这些操作。

rubric/checklist.md 为逐条判据，rubric/expected.csv 为计算基准。参考程序只读输入，不访问评分材料。


## 复验记录
reference/evidence 中收录桌面和窄屏截图及检查数据。checks.json 中 equal 表示实测值与预期值是否相等。故意给错的反例标为 intentionalMismatch，只有 equal 为 false 才通过该反证。库存单位均为件。
