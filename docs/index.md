# Python 编程

**面向成人教育人工智能技术应用专业（专科）的《Python 编程》教材，零基础起步**

<!-- 书名、课程信息框和“目录与实验”表由 python tools/course.py sync 根据 course.yml 生成；全书概览表由 python tools/book_stats.py 生成 -->

<!-- course:start -->
!!! abstract "课程信息"
    4 学分 · 72 学时（理论 48 学时 + 实验 24 学时） · 第 1 学期 · 12 章 · 36 个实验 · 期末闭卷

    对应证书：信息技术水平-人工智能（Python）
<!-- course:end -->

<!-- showcase:start -->
## 先玩一玩

<p class="sc-tagline">看着代码一行一行跑起来</p>

<div class="showcase" aria-label="精选交互动画">
<ol class="sc-list">
<li data-sim="sims/llm-request/main.html" data-video="assets/showcase/llm-request" data-title="大模型接口：一次请求与回复" data-play="请求、回复、取出内容，三步看清。"><img src="assets/showcase/llm-request.jpg" alt="大模型接口：一次请求与回复截图" loading="lazy"><p class="sc-hook">用 Python 给大模型发一条消息，背后发生了什么？</p><p><b>大模型接口：一次请求与回复</b>　请求、回复、取出内容，三步看清。</p><p><a href="sims/llm-request/main.html">打开动画</a>　<a class="sc-chap" href="chapters/12-ai-project/" title="第 12 章 Python 与人工智能：综合项目">去读第12章 →</a></p></li>
<li data-sim="sims/run-program/main.html" data-video="assets/showcase/run-program" data-title="程序是怎么运行的" data-play="每按一次“下一步”，执行一行。"><img src="assets/showcase/run-program.jpg" alt="程序是怎么运行的截图" loading="lazy"><p class="sc-hook">从第一行到最后一行，程序在做什么？</p><p><b>程序是怎么运行的</b>　每按一次“下一步”，执行一行。</p><p><a href="sims/run-program/main.html">打开动画</a>　<a class="sc-chap" href="chapters/01-getting-started/" title="第 1 章 初识 Python：搭好环境，写出第一个程序">去读第1章 →</a></p></li>
<li data-sim="sims/loop-trace/main.html" data-video="assets/showcase/loop-trace" data-title="循环追踪：变量一步步变化" data-play="total 和 i 每一轮都写在右边。"><img src="assets/showcase/loop-trace.jpg" alt="循环追踪：变量一步步变化截图" loading="lazy"><p class="sc-hook">看变量在循环里一步步变化</p><p><b>循环追踪：变量一步步变化</b>　total 和 i 每一轮都写在右边。</p><p><a href="sims/loop-trace/main.html">打开动画</a>　<a class="sc-chap" href="chapters/05-loops/" title="第 5 章 循环：让程序重复做事">去读第5章 →</a></p></li>
<li data-sim="sims/pandas-group/main.html" data-video="assets/showcase/pandas-group" data-title="pandas 筛选与分组" data-play="筛选、分组、汇总，一步一步拆开看。"><img src="assets/showcase/pandas-group.jpg" alt="pandas 筛选与分组截图" loading="lazy"><p class="sc-hook">一行代码，做了三件事</p><p><b>pandas 筛选与分组</b>　筛选、分组、汇总，一步一步拆开看。</p><p><a href="sims/pandas-group/main.html">打开动画</a>　<a class="sc-chap" href="chapters/11-data-libs/" title="第 11 章 数据处理初体验：NumPy、pandas 与 Matplotlib">去读第11章 →</a></p></li>
<li data-sim="sims/class-object/main.html" data-video="assets/showcase/class-object" data-title="类与对象：一个模具压出多个商品" data-play="创建对象，再调用它的方法。"><img src="assets/showcase/class-object.jpg" alt="类与对象：一个模具压出多个商品截图" loading="lazy"><p class="sc-hook">一个模具，压出很多个商品</p><p><b>类与对象：一个模具压出多个商品</b>　创建对象，再调用它的方法。</p><p><a href="sims/class-object/main.html">打开动画</a>　<a class="sc-chap" href="chapters/10-modules-oop/" title="第 10 章 模块、第三方库与面向对象入门">去读第10章 →</a></p></li>
</ol>
</div>
<!-- showcase:end -->

## 这本书讲什么

Python 是人工智能领域使用最广的编程语言，本专业后续的机器学习、数据分析、深度学习、计算机视觉、自然语言处理等课程，写代码用的都是它。这门课是全专业唯一专门讲 Python 语法的课程，从零开始，不要求任何编程基础。

全书围绕一家虚构的社区小店“街坊便利店”展开：老板陈姐不断提出新需求，店员小周用 Python 一个个解决。从第 1 章打印开业海报，到收银计算、会员管理、销售记录存档、批量整理文件、生成 Excel 日报，再到第 11 章用 pandas 分析全年 8437 条销售记录、画出经营图表，最后在第 12 章分析顾客评价、调用大模型写经营小结，并以小组合作完成“小店管理助手”综合项目。

前 9 章讲 Python 的基础语法：变量与运算、字符串、条件判断、循环、列表、字典、函数、文件与异常；第 10 章学会使用模块、第三方库并初识类与对象；第 11、12 章初步接触数据处理和人工智能应用，为后续课程打基础。

## 本书的特点

- **零基础友好**：用小店里的事讲编程，每个概念先举例再总结；重点难点配交互动画，可以一步一步看程序怎样运行、变量怎样变化；
- **每章动手实验**：★ 为基础实验，☆ 为拓展实验，全部给出完整代码、运行结果、实验记录表和常见问题排查；网页上很多代码块可以点“▶ 试一试”直接在浏览器中运行；
- **结果真实**：书中的运行结果都是编者实际运行得到的；编写环境无法运行的部分标为“待实测”，并提供记录表；
- **在线练习**：每章课后的单选、多选和判断题可以在网页上直接作答，并查看解析；
- **对接证书考试**：对应“信息技术水平-人工智能（Python）”证书，考点按全国计算机等级考试二级 Python 大纲逐条对照（见[证书考点对照](certificate.md)），附两套闭卷[模拟卷](mock-exam.md)；
- **会用也会防**：教你用 AI 助手学编程、查错误，也提醒你核对 AI 的结果、保护个人信息。

## 全书概览

<!-- stats:start -->

| 章 | 正文字数 | 实验 | 课后练习<br>（可在线作答） | 术语 | 参考文献 | 交互动画 |
|---|---|---|---|---|---|---|
| [第 1 章](chapters/01-getting-started/index.md) | 0.7 万 | 3 | 21（16） | 15 | 6 | 1 |
| [第 2 章](chapters/02-variables/index.md) | 0.4 万 | 3 | 21（16） | 10 | 6 | 1 |
| [第 3 章](chapters/03-strings/index.md) | 0.5 万 | 3 | 21（16） | 9 | 5 | 1 |
| [第 4 章](chapters/04-conditions/index.md) | 0.5 万 | 3 | 21（16） | 10 | 5 | 1 |
| [第 5 章](chapters/05-loops/index.md) | 0.3 万 | 3 | 21（16） | 9 | 7 | 1 |
| [第 6 章](chapters/06-lists/index.md) | 0.4 万 | 3 | 21（16） | 9 | 3 | 1 |
| [第 7 章](chapters/07-dicts/index.md) | 0.4 万 | 3 | 21（16） | 9 | 4 | 1 |
| [第 8 章](chapters/08-functions/index.md) | 0.4 万 | 3 | 21（16） | 12 | 3 | 1 |
| [第 9 章](chapters/09-files/index.md) | 0.6 万 | 3 | 21（16） | 9 | 5 | 1 |
| [第 10 章](chapters/10-modules-oop/index.md) | 0.6 万 | 3 | 21（16） | 11 | 6 | 1 |
| [第 11 章](chapters/11-data-libs/index.md) | 0.6 万 | 3 | 21（16） | 10 | 8 | 1 |
| [第 12 章](chapters/12-ai-project/index.md) | 0.5 万 | 3 | 21（16） | 10 | 8 | 1 |
| **合计** | **5.9 万** | **36** | **252（192）** | **123** | **66** | **12** |

正文字数只统计汉字，不含代码和课后练习；单选、多选和判断题可以在网页上直接作答。配套学习资源：[交互动画](sims/index.md) 12 个 · [学习图谱](learning-graph/index.md) 123 个概念 · [常见问题](faq/index.md) 14 问 · [术语表](appendix/glossary.md) 123 条。

<!-- stats:end -->

## 目录与实验

<!-- toc:start -->
| 章节 | 实验 |
|---|---|
| [第 1 章 初识 Python：搭好环境，写出第一个程序](chapters/01-getting-started/index.md) | 实验 1-1 ★ 安装环境并运行第一个程序<br>实验 1-2 ★ 打印小店开业海报和个人名片<br>实验 1-3 ☆ 读懂报错信息 |
| [第 2 章 变量、数据类型与运算](chapters/02-variables/index.md) | 实验 2-1 ★ 小店收银小票计算器<br>实验 2-2 ★ 单位换算与 BMI 计算<br>实验 2-3 ☆ 分期付款月供计算 |
| [第 3 章 字符串：处理文字信息](chapters/03-strings/index.md) | 实验 3-1 ★ 会员信息整理与手机号脱敏<br>实验 3-2 ★ 从身份证号中取出出生日期<br>实验 3-3 ☆ 商品评价文本统计与敏感词替换 |
| [第 4 章 条件判断：让程序做选择](chapters/04-conditions/index.md) | 实验 4-1 ★ 满减与会员折扣计算<br>实验 4-2 ★ 阶梯电价计算<br>实验 4-3 ☆ 成绩等级评定加输入检查 |
| [第 5 章 循环：让程序重复做事](chapters/05-loops/index.md) | 实验 5-1 ★ 九九乘法表与一周对账汇总<br>实验 5-2 ★ 猜数字游戏<br>实验 5-3 ☆ 用 turtle 画小店招牌 |
| [第 6 章 列表与元组：批量管理数据](chapters/06-lists/index.md) | 实验 6-1 ★ 一周营业额统计<br>实验 6-2 ★ 购物车菜单程序<br>实验 6-3 ☆ 会员抽奖程序 |
| [第 7 章 字典与集合：按名字找数据](chapters/07-dicts/index.md) | 实验 7-1 ★ 商品价格表与收银<br>实验 7-2 ★ 顾客评价词频统计<br>实验 7-3 ☆ 两天顾客名单对比 |
| [第 8 章 函数：把代码打包复用](chapters/08-functions/index.md) | 实验 8-1 ★ 把收银程序改写成函数<br>实验 8-2 ★ 小店工具函数库与 assert 自测<br>实验 8-3 ☆ 按销量、价格给商品排序 |
| [第 9 章 文件读写与异常处理](chapters/09-files/index.md) | 实验 9-1 ★ 把每日销售记录存入 CSV 并读回统计<br>实验 9-2 ★ 让收银程序不怕输错<br>实验 9-3 ☆ 会员通讯录存成 JSON |
| [第 10 章 模块、第三方库与面向对象入门](chapters/10-modules-oop/index.md) | 实验 10-1 ★ 按扩展名批量整理文件<br>实验 10-2 ★ 用 openpyxl 生成销售日报 Excel<br>实验 10-3 ☆ 用类写“商品”和“购物车” |
| [第 11 章 数据处理初体验：NumPy、pandas 与 Matplotlib](chapters/11-data-libs/index.md) | 实验 11-1 ★ 读入全年销售表，回答 5 个问题<br>实验 11-2 ★ 画月度营业额折线图和品类销售额柱状图<br>实验 11-3 ☆ 用 NumPy 统计会员消费 |
| [第 12 章 Python 与人工智能：综合项目](chapters/12-ai-project/index.md) | 实验 12-1 ★ 统计顾客评价的关键词<br>实验 12-2 ★ 让大模型写本周经营小结<br>实验 12-3 ★ 团队项目：街坊便利店管理助手 |

附录：[A 编程环境安装与常见问题](appendix/a-environment.md) · [B 常用内置函数与方法速查](appendix/b-reference.md) · [C 常见报错速查表](appendix/c-errors.md) · [D 术语表](appendix/glossary.md)
<!-- toc:end -->

## 配套资源

- [交互动画](sims/index.md)、[学习图谱](learning-graph/index.md)、[常见问题](faq/index.md)
- 实验代码与数据：仓库中的 `labs/` 目录
- 课件、教案和 Word/PDF 版教材：见仓库的 Releases 页面
