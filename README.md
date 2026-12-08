<div align="center">

# 智灌珈田

**水稻灌排智能决策平台**

从数据准备到模型训练，从智能决策到人工复核，<br>
一套软件走完稻田水管理的完整链路。

[![下载](https://img.shields.io/badge/下载-最新版本-1f7a4d?style=for-the-badge)](https://github.com/huakeji/paddy-irrigation-platform/releases/latest)
[![网页版](https://img.shields.io/badge/网页版-app.paddy--intelligence.xyz-2563eb?style=for-the-badge)](https://app.paddy-intelligence.xyz)

武汉大学 · 节水灌溉及其生态环境效应研究团队

</div>

> **网页版可快速试用和查看数据。训练模型、批量生成数据或微调时，建议下载本地软件，使用本机算力。** 详见[网页版还是本地软件](#网页版还是本地软件)。

---

## v1.0.5 更新内容

- 总览接入天地图影像，按站点查看和启用网格化观测数据。
- 历史数据可补录，生成训练文件时可查看预报范围和补齐来源。
- 训练结果增加 PPO 损失、动作熵和产量因子，曲线、数据和报告可分别下载。
- 智能决策与迁移学习支持历史天气。新增可用年份也可用于逐年评估和复核。
- 智灌助手支持逐日灌排推演、变更条件试算、历史策略复核和生育期方案起草。

---

## 它解决什么问题

稻田管水的核心是一个数：**田面水层深度**。它必须待在适宜区间内——低了缺水影响灌浆，高了淹水伤根系、影响成穗。

难点在于今天的决定要考虑未来几天的雨。现在灌满，三天后一场大雨就漫过警戒线；现在不灌，可能撑不到下一场雨。传统做法按固定水层规则管理——遇雨则排、见干则灌，不看预报。

这套软件用强化学习把未来七天降雨预报纳入当天决策，在不增加缺水风险的前提下减少灌溉与排水。

---

# 怎么用

下面按数据准备、训练、部署和应用的顺序介绍。想直接获取建议，可从第八步「迁移学习」开始。以下截图均来自 v1.0.5 当前界面（演示账号）。

## 第一步 · 总览：查看站点覆盖与定位

在「总览」查看气象台站分布和数据可用状态。天地图影像可用时加载影像底图。可按省份下钻，切换「区域填色 / 城市点位 / 站点点位」。城市点和气象台站点分别按行政区与台站位置展示。

<div align="center">
<img src="docs/screenshots/01-总览地图.png" width="100%" alt="全国总览地图与网格化观测数据">
</div>

绿色表示**可训练**（历史气象和天气预报齐全），其余颜色分别表示缺历史、缺预报或两者都缺。下方「城市台站速查」可按省份查看全部台站的台站号、站名、状态和数据年份范围。

如图中下半部分所示，在总览输入城市或站名即可查看**网格化观测数据**的覆盖范围。有数据的站点可打开开关，将新增年份用于该站的数据生成、策略对比、迁移学习逐年评估及人在回路回放。各模块可选年份以资料完整性为准。共享目录已覆盖 **368 个站点**，例如南昌（58606）的历史记录可扩至 **2025-08-24**（共 27,213 行）。

---

## 第二步 · 历史数据管理（可选）：补录与核查气象数据

若目标站点已有满足要求的历史气象资料，可跳过本步直接进入生育期方案；需要补充自备观测或填补缺测时，进入**历史数据**页。

<div align="center">
<img src="docs/screenshots/05-历史数据.png" width="100%" alt="历史数据">
</div>

- **上传录入**。下载 Excel 模板，按模板填写站号、日期、气温、湿度、降雨等字段后上传。新台站按页面提示补充经纬度和海拔，用于计算参考蒸散量 ET₀。
- **核对导入结果**。回到总览，输入同一个站名，核对站号和新增日期范围。按需开启「网格化观测数据」，再选生育期方案生成训练文件。

---

## 第三步 · 生育期方案：定好每个阶段的水层

模型怎么管水，取决于每个生育期的水层参数。**生育期方案**页维护这些参数，一个方案对应一个地区、一个品种、一季稻。

<div align="center">
<img src="docs/screenshots/04-生育期方案.png" width="100%" alt="生育期方案">
</div>

每个阶段包括：

<div align="center">
<table width="100%">
  <thead>
    <tr>
      <th width="240" align="center">参数</th>
      <th width="760" align="center">含义</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">开始 / 结束</td>
      <td align="center">阶段起止日期（月/日）</td>
    </tr>
    <tr>
      <td align="center">hmin / hmax</td>
      <td align="center">适宜水层下限 / 上限（mm）：低于 hmin 需要灌水，灌到 hmax 为止</td>
    </tr>
    <tr>
      <td align="center">Hp</td>
      <td align="center">雨后蓄水上限，超过应排水</td>
    </tr>
    <tr>
      <td align="center">Hc</td>
      <td align="center">方案中的水层控制线，用于回放与超限诊断</td>
    </tr>
    <tr>
      <td align="center">Kc</td>
      <td align="center">作物系数，用来计算作物需水</td>
    </tr>
    <tr>
      <td align="center">λ</td>
      <td align="center">该阶段对缺水的敏感程度；晒田、黄熟落干期为 0</td>
    </tr>
  </tbody>
</table>
</div>

- 阶段名称从下拉框选择（返青期、分蘖早期……），同一方案里已有的阶段不能重复添加。
- 「AI 生成基准参数」可以按地点和作物先生成一版参考值，再手动修改。

---

## 第四步 · 生成训练数据

选好站点和生育期方案后，在总览下方生成训练文件。

<div align="center">
<img src="docs/screenshots/02-数据生成.png" width="100%" alt="数据生成">
</div>

训练数据统一采用 **Richardson WGEN 天气发生器**按站点历史生育季拟合逐月干湿日转移概率、湿日雨量（Gamma 分布）和 ET₀，合成大量独立气象序列用于模型训练。**模型使用合成样本训练，逐年评估使用历史天气序列。**

**支持多站点同时生成**。在「批量生成」区连续输入站名添加到列表，一次提交，后台排队处理，进度实时可见，2059 个城市任选。

### 检查生成报告

生成完到**数据生成**页核对，确认无误再用于训练。

<div align="center">
<img src="docs/screenshots/03-生成报告.png" width="100%" alt="年度数据覆盖率检测与生成记录">
</div>

生成完成后页面顶部会直接列出**年度数据覆盖率**逐年检测结果（如上图南昌 2012–2025 年共 14 个生长季的「实际天数 / 期望天数 / 覆盖率 / 状态」，自动标注「正常」「已插值 N 天」或「已剔除」），下方「生成记录」可一键下载各份数据与报告文件或直接跳转训练。总览的「数据库预报范围」显示库内预报覆盖；对于需要补齐的时段，平台优先匹配预报档案，再按可用的 2345 或本站历史天气估算缺项。

- `训练actual` / `训练forecast` —— WGEN 合成的训练数据
- `评估actual` / `评估forecast` —— 逐年评估使用的观测与预报输入，缺档补齐方式见生成说明
- `growth_para` —— 生育期参数
- `生成统计` / `方法说明` / `missing` —— 年份覆盖率、数据库与补齐方式记录、缺失明细
- `WGEN参数` —— 逐月拟合参数

**重点检查 `missing` 和年份覆盖率**。某年覆盖率不足 70% 时软件会提示，可在生成时取消勾选这些年份。

---

## 第五步 · 训练与部署：稳产模型与节水模型

数据核查无误后进入「智能决策」，选定数据批次和模型类型，设置训练轮数与随机种子，启动 PPO 训练。

<div align="center">
<img src="docs/screenshots/06-训练与模型库.png" width="100%" alt="训练与模型库">
</div>

<div align="center">
<table width="100%">
  <thead>
    <tr>
      <th width="220" align="center">模型类型</th>
      <th width="240" align="center">适合</th>
      <th width="540" align="center">特点</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>稳产模型</strong>（默认）</td>
      <td align="center">优先保证产量</td>
      <td align="center">严格守住适宜水层，灌溉次数相对多、每次水量相对少</td>
    </tr>
    <tr>
      <td align="center"><strong>节水模型</strong></td>
      <td align="center">希望省水、少下田操作</td>
      <td align="center">奖励里对每次灌排操作和用水量扣分，倾向于少次、每次多灌，总用水更少</td>
    </tr>
  </tbody>
</table>
</div>

两种模型仅奖励函数不同，其余训练设置一致。以武汉晚稻（泰优398）为例，训练 5000 回合、用历史真实年份逐年评估的平均值如下：

<div align="center">
<table width="100%">
  <thead>
    <tr>
      <th width="220" align="center">策略</th>
      <th width="195" align="center">灌水量</th>
      <th width="195" align="center">排水量</th>
      <th width="195" align="center">灌溉次数</th>
      <th width="195" align="center">受旱产量因子</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">固定水层规则</td>
      <td align="center">293 mm</td>
      <td align="center">178 mm</td>
      <td align="center">8.0 次</td>
      <td align="center">100%</td>
    </tr>
    <tr>
      <td align="center">稳产模型</td>
      <td align="center">259 mm</td>
      <td align="center">99 mm</td>
      <td align="center">7.4 次</td>
      <td align="center">100%</td>
    </tr>
    <tr>
      <td align="center">节水模型</td>
      <td align="center">224 mm</td>
      <td align="center">67 mm</td>
      <td align="center">4.1 次</td>
      <td align="center">100%</td>
    </tr>
  </tbody>
</table>
</div>

> 不同站点效果存在差异，建议两种模型都训练，在评估结果里比较后再选用。

> **这一步建议用本地软件。** 网页版训练运行在服务器上，多人同时训练会排队。本地软件使用本机算力，耗时随设备和数据量而变化。

<div align="center">
<img src="docs/screenshots/08-训练评估.png" width="100%" alt="训练结果四子图与含受涝产量因子 Fs 的策略对比">
</div>

训练与评估全过程可视（上图为南昌稳产模型 5000 回合完整训练与评估示例）：

- **四张训练曲线与窗口调节** —— 上半部分展示奖励曲线（附收敛诊断条）、操作次数曲线，以及新增的 **PPO 损失曲线**（价值损失 / 策略损失 / 熵损失）与**动作熵变化（探索程度）**，支持 50 / 100 / 200 滑动窗口切换。
- **`best` / `final` 策略对比与逐年 Fs 柱状图** —— 下半部分将十余项指标与固定水层规则并排比较，包含灌溉量、排水量、灌排次数、降雨利用率、**受旱产量因子**、新增的**平均受涝产量因子（Fs）**、水分胁迫天数、超 Hc 天数与深度–日积分等，并在下方联动展示各年受旱产量因子、**逐年受涝产量因子（%）**与降雨利用率柱状图，可在 `best` 与 `final` 权重间直接切换对比。
- **部署与分项导出** —— 训练完成后模型入库，可「部署 best」或「部署 final」供决策引擎调用；可分别下载**训练报告（Word）**、**训练曲线图片（ZIP）**和**逐回合训练曲线数据（CSV）**，策略对比另提供逐日评估 CSV。

---

## 第六步 · 智能决策引擎：实时与历史灌排建议

部署模型后，在**智能决策引擎**中选择**实时模式**或**历史模式**获取当天建议：填写当前田面水层，选择生育期方案与阶段，导入未来七天天气，点击「生成建议」。

<div align="center">
<img src="docs/screenshots/07-智能决策引擎.png" width="100%" alt="智能决策引擎历史模式与实时模式对比">
</div>

- **历史模式（上图 ①）**：当天决策同样使用未来 7 天气象输入，系统**优先读取平台历史预报档案**；缺档时可尝试读取 2345 历史实况，或逐日选择天气、填写雨量。页面会标明来源，手填数据仅用于本次计算。
- **实时模式（上图 ②）**：输入城市自动抓取未来七天预报，或手动填写天气条件。若当前日期不在所选生育期内，右侧会提示并提供一键「切换到历史模式」查看生育期内的决策。

上图 ① 为南昌中稻拔节孕穗期（2019-07-25）历史模式示例：当前水层 14 mm，低于适宜下限 20 mm，未来七天累计降雨仅 2 mm，模型建议**灌水 36 mm**（由 14 mm 补至 50 mm）。右侧结果卡展示：

- 推荐动作、操作前后水层变化、阶段适宜水层区间与七天累计降雨；
- **判断依据与模型动作概率**：清晰说明动作限幅与雨后复测提醒，并列出 Top-3 候选动作概率分布；
- 下方「智灌助手」卡片点击「打开智灌助手」即可带入本次决策的日期、水层、生育期与天气继续追问。

---

## 第七步 · 人在回路：逐日核对、修正与微调

在「人在回路」逐日查看模型建议。常规历史回放用于记录人工修正和微调。启用网格化观测后，可选择新增年份做只读回放，检查训练好的模型在扩展数据上的表现。

<div align="center">
<img src="docs/screenshots/09-人在回路.png" width="100%" alt="人在回路">
</div>

1. **生成逐日建议**：选模型和可用年份，填写**初始水层**（季初田面水层），表格逐日展示当天水层、适宜区间、预报/实测雨量、模型决策、实际执行与奖励。
2. **问题检测与逐日修改重算**：自动标出连续小额、晒田补水、微操作、守卫强制等异常操作。支持「一键建议修正」预填期望动作，也可**逐日查看并手动修改动作**；每次修改后，系统按新动作自动**重算后续逐日水层**。
3. **提交反馈与微调**：逐年确认并提交反馈后点击「开始微调」，完成后输出**固定规则、原模型、微调后**三方对比，并支持导出报告。
4. **下载策略表（Excel）**：按设定的初始水层与所选年份（或全部可用年份）导出包含「逐日策略」「逐年汇总」「导出条件」三张工作表的 Excel 文件，已做的逐日修正会一并计入。

「启用规则修正」会在水层超 Hc 时触发强制排水；取消勾选可查看模型原始决策。勾选「显示掩码/守卫分层与奖励分量」可展开细粒度诊断。

---

## 第八步 · 迁移学习（免训练入口）：无完整历史也能直接决策

**迁移学习是免训练的另一条入口**。即使目标站点缺少完整历史气象数据，或暂时不想自己训练模型，也可以直接用内置的全国六大稻作区（华南 / 华中 / 西南高原 / 华北 / 东北 / 西北）18 个预训练模型出决策。

<div align="center">
<img src="docs/screenshots/10-迁移学习决策.png" width="100%" alt="迁移学习决策">
</div>

**使用步骤**：

1. 在站点框输入站名或省份选择台站，**全国 2311 个台站均支持**，名册外站点按地理最近邻自动归区
2. 「生育期制度」与「生育期方案」页同步，默认加载该地区方案，也可切换
3. 选择**实时模式或历史模式**，填当前田面水层与决策日期；按所选日期和该站资料可用范围获取未来七天天气（实时抓预报，历史读可用资料或手填）
4. 点击「生成灌排决策」

上图为南昌站分蘖末期（2019-07-12）历史模式示例：自动匹配**华中稻作区**迁移学习模型，展示当前水层 75 mm、未来七天强降雨 146 mm 与距淹水警戒 Hc 的余量；左侧标尺标出 hmin / hmax / Hp / Hc 及操作前后水层，右侧展示模型动作置信度与 TOP3 候选动作概率。

**建立本站模型**：选定站点和生育期方案后点「建立本站模型」，软件会基于该站对应方案的数据（缺失时自动生成）将迁移学习模型保存为本站模型并进入模型库，随后可转入人在回路逐日修正和微调。

### 整季评估与多策略参考

点击「整季评估」，系统按该站**实际可用的历史年份**逐年回算，将迁移学习模型与对照策略并排比较。

<div align="center">
<img src="docs/screenshots/11-迁移学习整季评估.png" width="100%" alt="迁移学习整季评估">
</div>

- 页面底部标明本次评估的数据来源与可用年份范围（所选方案本站数据或论文站点数据）。
- 对比项可选固定水层规则、预报排水参考策略（**保守 / 中等 / 激进**）；若模型库已有该站训练好的 PPO 模型，还可并排对比「本站 PPO」。
- 汇总图表与逐年表格联动展示。

---

## 第九步 · 智灌助手：自然语言问答与灌排协同

从左侧打开「智灌助手」，可以直接说出田块位置、日期、插秧时间、水尺读数和现场限制。也可以从「智能决策引擎」带入现有资料，接着讨论当前决策。

<div align="center">
<img src="docs/screenshots/13-智灌助手历史灌排.png" width="100%" alt="智灌助手完整界面，含左侧会话、中央到田日期比较回答和右侧完整天地图田块影像">
</div>

> 明天泵要修，后天才能抽水。按刚才这块田的水尺和天气，帮我看这两天水层怎么变。要是那场雨没下，后天哪天需要去看田？

- **看未来几天怎么管水**。查看逐日降雨、日初水层和灌排量，也可对照原方案和受停泵等条件限制的方案。
- **复查历史策略**。指定模型和日期，调阅账号可见的整季评估或历史回放，试算取消、调整或合并操作后水层怎么变。
- **查资料和做方案**。查询标准、文献与公开资料，展开「分析与依据」查看数据和计算依据。给出地区、稻作类型和插秧时间后，可起草生育期方案，核对后导入。

---

## 界面外观

默认深色。左下角齿轮里可以切换**深色模式**、**显示导航名称**、**侧栏布局**；切到浅色时，左侧导航栏和窗口标题栏一起变浅。

<div align="center">
<img src="docs/screenshots/12-浅色模式.png" width="100%" alt="浅色模式">
</div>

---

# 网页版还是本地软件

网页版和桌面版使用同一个账号。联网登录后，可继续使用账号下的助手会话和生育期方案。在桌面端模型库可上传已有模型，或将云端模型下载到本机。联网训练完成的新模型可同步到云端。

<div align="center">
<table width="100%">
  <thead>
    <tr>
      <th width="280" align="center">功能 / 场景</th>
      <th width="360" align="center">网页版</th>
      <th width="360" align="center">本地软件</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">打开方式</td>
      <td align="center">浏览器直接用，不用安装</td>
      <td align="center">下载安装</td>
    </tr>
    <tr>
      <td align="center">查看站点数据、地图</td>
      <td align="center">✅</td>
      <td align="center">✅</td>
    </tr>
    <tr>
      <td align="center">智能决策、迁移学习决策、整季评估</td>
      <td align="center">✅</td>
      <td align="center">✅</td>
    </tr>
    <tr>
      <td align="center">智灌助手（云端模型服务）</td>
      <td align="center">✅</td>
      <td align="center">✅（联网可用）</td>
    </tr>
    <tr>
      <td align="center">本机独立计算</td>
      <td align="center">—</td>
      <td align="center">内置迁移模型和本机已部署模型可本地计算，天气可手填</td>
    </tr>
    <tr>
      <td align="center"><strong>训练 PPO 模型</strong></td>
      <td align="center">⚠️ <strong>跑在服务器上，多人同时训练会排队甚至卡住</strong></td>
      <td align="center">✅ <strong>用本机算力，不排队</strong></td>
    </tr>
    <tr>
      <td align="center">数据生成（尤其批量多站点）</td>
      <td align="center">⚠️ 同上，占用服务器</td>
      <td align="center">✅ 本机跑</td>
    </tr>
    <tr>
      <td align="center">人在回路微调</td>
      <td align="center">⚠️ 同上</td>
      <td align="center">✅ 本机跑</td>
    </tr>
    <tr>
      <td align="center">训练结果存放</td>
      <td align="center">服务器</td>
      <td align="center">本机磁盘</td>
    </tr>
  </tbody>
</table>
</div>

**结论**：快速试用、查看数据、出几条灌排决策 —— 用[网页版](https://app.paddy-intelligence.xyz)最省事。

**要训练模型、批量生成数据、做人在回路微调，或需要离线出决策 —— 请下载本地软件。** 本地计算不排队，也不受服务器负载影响。

---

# 下载安装

到 [**Releases**](https://github.com/huakeji/paddy-irrigation-platform/releases/latest) 下载对应系统的安装包。

<div align="center">
<table width="100%">
  <thead>
    <tr>
      <th width="240" align="center">系统</th>
      <th width="320" align="center">文件</th>
      <th width="440" align="center">说明</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">macOS (Apple Silicon)</td>
      <td align="center"><code>CropRLDecision-macOS-arm64.zip</code></td>
      <td align="center">解压后打开 <code>智灌珈田.app</code></td>
    </tr>
    <tr>
      <td align="center">Windows x64</td>
      <td align="center"><code>CropRLDecision-Setup.exe</code></td>
      <td align="center">双击安装（<strong>推荐</strong>），自动创建桌面与开始菜单快捷方式</td>
    </tr>
    <tr>
      <td align="center">Windows x64</td>
      <td align="center"><code>CropRLDecision-Windows-x64.zip</code></td>
      <td align="center">免安装，解压后运行 <code>CropRLDecision.exe</code></td>
    </tr>
  </tbody>
</table>
</div>

## 首次打开被系统拦下？属正常现象

本软件为科研非商业软件，未购买苹果 / 微软的代码签名，**首次打开会被系统拦一下，放行一次即可**，之后不再提示。

### macOS

双击 `智灌珈田.app`，若提示「未打开"智灌珈田"，Apple 无法验证是否包含恶意软件」：

打开 **系统设置 → 隐私与安全性**，滚动到底部找到关于"智灌珈田"的提示，点 **「仍要打开」**，在弹窗里再点一次 **「打开」**。

> 旧版 macOS 也可直接在 `智灌珈田.app` 上**右键 →「打开」→ 弹窗里点「打开」**。

### Windows

**用安装版 `CropRLDecision-Setup.exe` 不受下面的问题影响，推荐优先选它。**

若用 `…-Windows-x64.zip` 免安装版，从网上下载的压缩包会被系统标记为"来自网络"，可能导致程序无法启动。

**推荐做法：解压前**先在下载好的 `.zip` 上**右键 → 属性 → 勾选「解除锁定 (Unblock)」→ 确定**，再解压。

软件启动时也会自动尝试解除该标记。万一仍报 `Failed to resolve Python.Runtime.Loader.Initialize` 之类错误，用 PowerShell 对解压目录执行一次：

```powershell
Get-ChildItem -Path '解压目录' -Recurse | Unblock-File
```

或改用安装版。

**Windows 窗口空白**：安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) 后重开。SmartScreen 提示时选「更多信息 → 仍要运行」。

---

# 账号

- **注册**：首次使用在登录页点「创建账号」，填邮箱、显示名与密码，注册成功自动登录；同一账号可在网页版与桌面端通用。
- **忘记密码**：登录页点「忘记密码？」，输入注册邮箱，系统会把**重置密码的链接**发到该邮箱，30 分钟内有效，点开后设置新密码。
- **修改密码 / 头像**：在「账户设置」中随时修改。

桌面版首次启动会准备本机数据。账号登录、在线预报和智灌助手需要联网。

---

# 你的数据存在哪

桌面端的本机模型、生成的训练文件和本机记录存放在以下目录。

- **macOS**：`~/Library/Application Support/CropRLDecision/`
- **Windows**：`%APPDATA%\CropRLDecision\`

**卸载或升级软件都不会删除这个目录**，重装后本地模型和训练结果仍在。需要备份或换机器时，将整个目录拷走即可。

---

# 常见问题

**登录提示「邮箱或密码错误」** — 核对邮箱与密码（区分大小写、注意结尾特殊字符）。忘记密码可用登录页「忘记密码？」找回。

**登录提示 SSL / `UNEXPECTED_EOF` / 连接被关闭 / 超时** — 多为本机 **VPN / 代理**（尤其 TUN、全局、fake-ip 模式）干扰了到服务器的加密连接。请在代理软件里把 `paddy-intelligence.xyz` 设为**直连 (DIRECT)**，或使用本软件时**临时关闭代理**后重试。

**Windows 窗口空白** — 安装 Microsoft Edge WebView2 Runtime 后重开。

**macOS 提示「Apple 无法验证」打不开** / **Windows 报 `Failed to resolve Python.Runtime.Loader.Initialize`** — 均为未签名或下载文件被系统拦截所致，按上方[首次打开](#首次打开被系统拦下属正常现象)放行一次即可。

**稳产模型和节水模型该选哪个** — 优先保产量选稳产模型；想省水、少下田操作选节水模型。不确定时两种都训练，在整季评估里比较。

**下载文件时没有反应** — 本地软件会弹出系统的保存对话框，选好位置保存即可；如果对话框被其他窗口挡住，切换一下窗口。

**智能助手提示次数用完** — 每日有使用额度，次日自动恢复。

**整季评估提示「暂无历史逐日数据」** — 该站点本地没有历史序列，当日灌排决策不受影响。

---

# 指标说明

<div align="center">
<table width="100%">
  <thead>
    <tr>
      <th width="240" align="center">指标</th>
      <th width="760" align="center">含义</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">受旱产量因子</td>
      <td align="center">由模拟水分胁迫估算，越接近 100%，受旱造成的估算产量损失越小。</td>
    </tr>
    <tr>
      <td align="center">受涝产量因子</td>
      <td align="center">按模拟水深和估算株高识别涝程后评估，越接近 100%，受涝造成的估算产量损失越小。</td>
    </tr>
    <tr>
      <td align="center">水分胁迫天数</td>
      <td align="center">作物耗水受限的天数，统计对产量敏感的生育期。</td>
    </tr>
    <tr>
      <td align="center">超 Hc 深度–日积分</td>
      <td align="center">逐日累加日末水层超过 Hc 的深度，用于诊断水层超限。</td>
    </tr>
    <tr>
      <td align="center">管理水量</td>
      <td align="center">灌溉量与排水量之和。</td>
    </tr>
    <tr>
      <td align="center">ET₀</td>
      <td align="center">参考作物蒸散量。</td>
    </tr>
  </tbody>
</table>
</div>

决策建议仅供参考，实际灌排请结合田间实况与当地农技指导。

---

# 引用

如在研究中使用智灌珈田，可引用以下论文。

> [Hua K, Luo Y, Lin E, et al. Multi-site benchmarking of deep reinforcement learning for forecast-informed irrigation decision-making in paddy rice[J]. Computers and Electronics in Agriculture, 2026: 112502.](https://doi.org/10.1016/j.compag.2026.112502)

---

# 关于

由**武汉大学节水灌溉及其生态环境效应研究团队**开发。

作者：华克骥 · <huakeji2000@whu.edu.cn>

许可：仅限学习、科研和非商业评估使用。
