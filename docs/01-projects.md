# 01　认清工程、画稿和时间

适用分镜板 R7.43.1。接到「把这个镜头调一下」，先辨认用户说的是画稿、合成后的取景，还是三维场景里的机位。只问用法时，给出选择对象、操作和预期结果。只要方案时，停在方案。需要动文件时，使用授权的副本。

## 本机 CLI 检查和优化完成稿

本机 CLI 适合在画完后复查和改稿。用户只要求检查时，读画面、时间轴和机位，报告问题所在镜头与帧号。要求试改时先做预览，得到用户对这份方案的确认再应用。只给出手册链接不会开放工程。调用方需要在画师的电脑上运行本机程序。本机接口不需要联网或 AI 账号，外部 AI 工具如何处理数据取决于该工具。不要自动外发画面、路径或台词。

### 个人项目和公司项目

同一套软件按工程保存选择。新建时在项目名称下选择类型，默认选中「公司项目」。已有工程从 **文件 → 工程设置…**（Ctrl+Shift+P）修改，点确定后立即生效，再保存工程。旧工程未分类时，第一次授权会询问。点取消可继续正常绘画。

| 给 AI 的内容 | 个人项目 | 公司项目 |
| --- | --- | --- |
| 工程名、路径、镜头名、图层名和机位名 | 依命令可读 | 省略，用 SC01、轨号、格号和画布编号定位 |
| 整镜对白、台词条、注释和 T 文字 | 按原命令显示 | 不返回正文，出图和对比图中去掉可编辑字形 |
| 手绘线条、道具、3D 背景、手写字、贴图和视频 | 可见 | 可见 |
| 检查、预览、分层出图、两版对比、应用和撤销 | 可用 | 可用 |

先看返回值中的 `project_type`（personal 或 company）和 `text_redacted`。后者为 true 时，用数字和图像判断。文字画布可能只有编号和类型，单独导出这一画布可得到透明图。不要把空字段当作画师没有写台词。公司项目不会在任务清单里重复输出目录路径，用自己指定的输出位置找结果。若看到旧的 profile 字段，用 project_type 判断项目类型。

切换工程或项目类型会撤销本机授权，并清除旧快照、预览和写入许可。重新授权后另取快照。已保存的公司项目在改成个人项目但尚未保存时，saved 快照仍会去字。切换不会追回先前已经导出的文件。

公司选项只处理分镜板提供给本机 CLI 的数据和画面。工程原文和正常编辑器仍然保留文字，手动输出的影片、分镜表也遵循各自设置。另一个程序若有权限直接读文件、看屏幕或把图片发送给外部服务，仍可接触画面。仅在允许使用这些素材的环境中操作。

### 从当前画面开始

1. 在目标窗口点 **文件 → 本机 CLI → 授权当前工程…**。同一 Windows 账户下的本机程序可按项目类型读取数据，包括未保存的画稿。授权 30 分钟，可随时撤销。应用修改须另行开启。
2. 以下命令在软件目录运行。PowerShell 把 `fjb` 写作 `.\fjb`。先检查 `capabilities` 中用于复查的 `review_kinds` 以及 `edit_ops` 和 `render_modes`。如果缺失，检查两个程序的版本。用 `project info` 核对镜头和选区。稳定画稿使用 `live`，只有明确要看已保存文件时才用 `saved`。笔画未落定时等抬笔再试。
3. 将 SNAP 替换为刚取得的 `snapshot`。示例假设 SC01 有 48 帧。先确认实际镜长、轨号、格号与格内画布编号，再选定检查区间。镜内帧从 1 开始，含首尾。global_frame 为全片第几帧，timeline_frame 可含负片头。

```text
fjb capabilities --json
fjb project info --current --json
fjb snapshot create --current --source live --json
fjb shot list --snapshot SNAP --json
fjb timeline export --snapshot SNAP --shot SC01 --frames 1:48 --json
fjb camera export --snapshot SNAP --shot SC01 --type 2d --samples keys --json
fjb camera export --snapshot SNAP --shot SC01 --track background --samples frames --json
fjb frame render --snapshot SNAP --shot SC01 --frames 12 --layers visible --out ./take12 --json
```

`keys` 给出显式关键帧，`frames` 给出逐帧取值。板上取景用 board，独立 3D 背景机位用 background。帧格编号和帧号要分清。曝光 6 帧的第一格仍然只有一个格号。所有轨、格和画布编号均以该快照时间轴返回值为准。画面判断应查看原生输出，不要把数据读值当作已经看过画面。

### 单独检查指定层

输出目录须位于本机固定磁盘，父目录已存在，目标目录尚未创建。每次使用新的目录名。下列命令可将帧段换成单帧。

```text
fjb frame render --snapshot SNAP --shot SC01 --frames 12:36 --layers drawing --out ./drawing --json
fjb frame render --snapshot SNAP --shot SC01 --frames 12:36 --layers layer --layer 1 --out ./row1 --json
fjb frame render --snapshot SNAP --shot SC01 --frames 12:36 --layers canvas --layer 1 --canvas 1 --out ./canvas1 --json
fjb frame render --snapshot SNAP --shot SC01 --frames 12:36 --layers background --out ./stage --json
```

- visible 默认输出可见合成。drawing 保留可见绘画轨，包括道具投影。个人项目还保留帧格内的文字投影。layer 选一条绘画轨，canvas 再限定到该格内的子层。三种绘画输出保留透明区域、取景、变换和遮挡。背景输出含纸色及可见 3D 场景物体。
- 隐藏层、透明层或空白格可能输出全透明图。canvas 编号在不同格中可能指向不同内容，应逐格核对。区间内有格不存在此编号时拒绝整次输出。视频、序列轨不作为绘画轨提取。
- 加 `--async` 后用 `fjb job status --id JOB --json` 跟踪，或 `fjb job cancel --id JOB --json` 取消。核对最终状态、数量、revision 和 stale，再检查输出。遇到缺失素材要报告，禁止偷偷改用旧稿、缓存或窗口截图。

### 完稿复查

以下示例假设 SC01 为 48 帧，下一镜是 SC02。把 SNAP 换为同一份快照的编号，每次指定一个未占用的本机目录。用到下一镜头的衔接检查只在任务允许查看相邻镜头时运行。

```text
fjb review inspect --snapshot SNAP --shot SC01 --frames 1:48 --kind rhythm --out ./rhythm --json
fjb review inspect --snapshot SNAP --shot SC01 --frames 1:48 --kind framing --out ./framing --json
fjb review inspect --snapshot SNAP --shot SC01 --frames 12:36 --kind alignment --out ./alignment --json
fjb review inspect --snapshot SNAP --shot SC01 --frames 43:48 --kind cut --out ./cut --json
```

| 检查 | 查看什么 | 由画师判断 |
| --- | --- | --- |
| rhythm | 持帧、相邻画面、运动和缺格。复查提示前后几帧 | 是动作中断，还是刻意留拍 |
| framing | 主体边界和重心、取景速度突变、回弹与背景投影 | 主体可能有多人，主动出框与夸张透视要看片 |
| alignment | 同一道具和原画的相对位置、绑定和背景地标。可加标记 | 透视变化、遮挡、握点和脚底的真实接触 |
| cut | 前镜最后 1 至 6 帧和后镜开头。用慢放和逐帧图检查动作与朝向 | 视线、动作阶段与跳切意图要结合相邻镜头 |

前三种每次最多 240 帧。cut 的区间必须结束在镜尾，下一镜较短时连放只取真实帧。检查只生成报告。AI 先读 report.json 的 findings 和 measurements，再按 images 查看对应图片。人可以直接打开同目录的 index.html。结合 reason、suggestion、uncertainty 说明在哪一帧看到了什么，以及还不能确定什么。没有提示只说明现有证据未触发规则。

### 标记握点和脚底

1. 打开「镜头 → 握点与脚底标记」。选手与道具、脚底与地面或地标。用滚轮放大，中键平移。先点 A 标手或脚，再点 B 标握点或地面。两点可以重合，拖动可以修正位置。
2. 换到另一个接触帧再标一对，每组至少两帧。脚离地、手松开时结束本组。下一次落地或再次握紧另起一组。用「试算本组 → 看峰值」检查偏离最大的一帧。画面间距是 A、B 当帧的距离，试算会扣除板上运镜再比较相对首帧的变化。
3. 点「保存标记」后可一步撤销。保存工程后可跨次复用。标记不出现在成片里。两种项目授权后，用同一工程的新快照执行上面的 alignment 检查，无需另传文件。
4. 先看报告中的 markers。区间内至少有两帧完整配对且通过画面核对的组才参与检查。过期组单独跳过。关掉「同时检查自动线索」后，只检查手标结果。若没有可用组，画面过期会返回 STALE_MARKERS，配对不足会返回 INVALID_ARGUMENT。返回画面核对并重新保存，再建新快照。

需要单独交换测点时，也能从标记窗口导出当前组或选段。给 alignment 增加 `--options ./marks.json`，外部显式指定的 pairs 会替换本次使用的镜头内标记。每组按镜内帧递增，至少两个观测。a、b 是最终取景画面里的像素坐标，原点左上，向右及向下为正。首个观测作为基准，检查后续相对偏差。默认阈值 6 像素。hand-prop 对手和握点，foot-ground 对脚底和地面接触点，landmark 对需要相互对齐的两个地标。以下数字只演示格式。

```json
{"auto":true,"thresholdPx":6,"pairs":[{"kind":"hand-prop","points":[{"frame":12,"a":[420,260],"b":[422,260]},{"frame":16,"a":[427,260],"b":[447,262]}]}]}
```

复核 onsetFrame、frame、peakFrame 对应的起点、首次达到阈值和峰值。parallaxCompatible 为真时可能由正常视差解释。换了画面必须按新画面重测坐标。不要把同一组旧标记再传给修改稿来证明已经修好。没有测点时只能用画面和绑定信息找线索，无法直接确认手指、脚底或视线。

### 先看修改前后，再决定是否应用

将方案保存为固定磁盘上的 UTF-8 JSON 文件。一次预览只处理一个镜头、一种操作。下面各行是独立的文件内容，一次选一行。第一行是调整明确的关键帧，不会自动设计运镜。

```json
{"op":"camera","keys":[{"frame":12,"scale":1.1},{"frame":36,"scale":1.25}]}
```

| 目标 | 单份方案示例 | 对画面的影响 |
| --- | --- | --- |
| 调曝光 | `{"op":"resize","layer":1,"cell":2,"length":7}` | 把第 2 格改为 7 帧，后续整体顺移或提前 |
| 移动 | `{"op":"move","layer":1,"cell":4,"before":1}` | 同镜同轨把原第 4 格移到原第 1 格前，也可用 after 指定格后，两者二选一 |
| 复制 | `{"op":"copy","layer":1,"cell":2,"after":4}` | 完整复制第 2 格并插入第 4 格之后，保留原第 4 格，镜头增长 |
| 调已有道具 | `{"op":"prop","layer":1,"cell":2,"canvas":1,"dx":10,"dy":-5,"ry":15,"scale":1.1,"focal":36}` | 位移单位为格内像素，右和下为正。scale 为相对倍率，rx、ry、rz 为绝对角度，focal 为 12 至 200 毫米，保留遮挡 |
| 调背景机位 | `{"op":"background","track":1,"lens":48,"dx":-0.35,"roll":-7}` | 对已有可编辑材质场景的透视相机调焦距、平移和滚转。lens 为毫米，dx、dy、dz 为世界坐标增量，roll 为沿视线旋转的增量度数 |
| 保持镜长 | `{"op":"redistribute","layer":1,"cells":[{"cell":1,"length":4},{"cell":2,"length":6}]}` | 假设原长 6 和 4 帧。第二格起点从第 7 帧移到第 5 帧，后续起点不变 |
| 调已有运镜曲线 | `{"op":"curve","mode":"smooth"}` | 保留起止和中间机位，改变段内速度。区间首尾必须是已有摄像机键 |
| 多格校正同一道具 | `{"op":"prop-track","layer":1,"cell":2,"canvas":1,"edits":[{"cell":2,"dx":4,"dy":-3},{"cell":3,"ry":12,"scale":1.02}]}` | 用第 2 格的指定画布确认实例，只改列出的完整格。保留每格独立遮挡 |
| 背景相机转向 | `{"op":"background","track":1,"yaw":5,"pitch":-3,"dx":0.1,"roll":2,"lens":42}` | 在已有实时 3D 透视机位上向右转 5 度、低头 3 度，同时调位置、滚转和焦距 |

- redistribute 至少选择两格。使用同一条绘画轨上按序相邻的完整格，中间不能有空档。每格至少 1 帧，前后合计必须相等。它只重新排这条轨的曝光，需检查与其他轨、特效和台词的配合。
- curve 可选 linear、smooth、ease-in、ease-out，或 `{"op":"curve","mode":"custom","points":[0.32,0.32,0.64,0.84]}`。以取景框四角的平均位移衡量速度。检查 speed_before 与 speed_after 的 peak、entry_delta、exit_delta，并回看实际画面。接点变平顺时中段仍可能加快。硬切和静止段保留。
- prop-track 的锚点和修改格都要完整位于选段内，edits 的格号递增。dx、dy 沿用道具摆位的格内像素增量，rx、ry、rz 指定目标角度，scale 按倍率。按实例关联，不能只看模型名或下一格画布序号。缺失或重复的实例要先核实。未列出的空格保持原样。
- background 的 yaw、pitch 是相对当前朝向的增量，正值向右转或向上抬头。影像已经烘焙、镜头锁定、无法维持段外投影时会拒绝。若出现 guard_source_indices，它给出从 0 开始的源样本序号，不要当作镜内帧号。

- camera 的每个键指定 frame，并填写要变更的字段。x、y 为像素，scale 为取景倍率，rot 为角度。空间机位支持 lens、dist、pitch、yaw、shiftX、shiftY。避免同时填写互相矛盾的距离与倍率。已有键保留其余设置，缺键时从原取景采样。为维持选段外的相机采样，可能在段外增加保护键，核对 summary.guard_frames。无法保真时会拒绝。
- 帧格与道具操作须让区间覆盖源格及目标格的完整曝光。调整格长、复制格会改变镜长，后面镜头的全片起点随之变化。核对 delta 与 duration。用户要求锁定总长时不要替用户改变镜长。移动保留本镜时长。
- 背景编号以 camera export 的背景轨数据为准。烘焙图片、锁定绑定、非透视相机或依赖同一源采样而影响区间外画面的情况可能无法修改。不得擅自扩大区间、解锁或用别的轨代替。

```text
fjb edit preview --snapshot SNAP --shot SC01 --frames 12:36 --patch ./camera.json --json
fjb frame render --snapshot PREVIEW --shot SC01 --frames 12:36 --layers compare --out ./review --json
```

先取预览返回的 `preview` 替换 PREVIEW。它也可用于只读的时间轴、机位和出图查询。左右图在相同镜内帧对照，左边原稿，右边方案。镜长有变化时，建议检查到修改前后两个镜长的较大值，超出某一版时长的半边透明。检查动作落点、边界、构图及遮挡，把变动和限制告诉画师。预览不改变原稿。

### R7.43　分对象铺底色

先拿一个有代表性的格试做。假设 SC01 共 36 帧，第 1 轨的第 1 格占第 1–8 帧，第 25–36 帧已画好。用刚生成的 live 快照，先查整镜与首格。

```text
fjb timeline export --snapshot SNAP --shot SC01 --frames 1:36 --json
fjb canvas list --snapshot SNAP --shot SC01 --frames 1:36 --layer 1 --json
fjb canvas list --snapshot SNAP --shot SC01 --frames 1:8 --layer 1 --cell 1 --canvas 1 --json
```

- `cell` 是轨内格号。轨、格、画布、镜内帧都从 1 开始。用 `first`、`last`、`whole` 确认整格范围。授权只覆盖一部分、或排除帧擦到一帧的格都要跳过。长曝光只做一次。
- `canvas` 按从底到顶数所有画布，`line` 只数普通线稿画布，空画布也占号。`base` 是已关联底色的实际画布号。核对 `linked`、`sources`、`bases`、`shown`、`locked` 及 `ink.path_info`。同一批都用开始时的编号，应用后另取新快照，重查画布。时间轴补空格时，旧文件的格号可能不同。
- 套索和轮廓用该格首帧、运镜前的纸面像素。左上角为原点，右和下为正。查看 `size` 和 `to_paper`。若矩阵为 `[a,b,c,d,tx,ty,g,h,i]`，用 `w=g*x+h*y+i` 将局部点换成 `[(a*x+c*y+tx)/w,(b*x+d*y+ty)/w]`。位图点先加 `content_offset`。不要把取景后的图像坐标直接交给套索。

把下面的示意方案保存为 UTF-8 JSON，按实际画稿替换轨、格、线稿和坐标。这里圈的是第一个对象。第 6 格和第 25–36 帧都受保护。

```json
{
  "op": "fill-batch",
  "exclude": {"cells":[{"layer":1,"cell":6}],"frames":[[25,36]]},
  "targets": [
    {"mode":"enclose","layer":1,"cell":1,"line":1,"scope":[[68,70],[458,70],[458,294],[68,294]],"color":"#FFBE48","gap":0}
  ]
}
```

```text
fjb edit preview --snapshot SNAP --shot SC01 --frames 1:36 --patch ./fill.json --json
fjb frame render --snapshot PREVIEW --shot SC01 --frames 1:36 --layers compare --out ./fill-review --json
```

PREVIEW 用这次返回的 `preview`。先看 `summary` 的逐项原因、`review`、`review_cells` 和 `check_frame`，对照左侧原图与右侧预览。分别换用 `ink` 看矢量线、`bases` 看关联底色、`visible` 看最终遮挡，每次换一个新目录。把两张分层图简单叠在一起会丢失前后关系。局部没有填上，先看是否跳过、残缺或已有手绘。

| 想做什么 | 如何写目标 |
| --- | --- |
| 给同格三个对象分别上色 | 在 `targets` 写三条，分别指定 `line` 和范围。多张线共同围一个对象才用 `lines` 或 `canvases`。 |
| 按范围处理 | 每条都写 `layer`，从 `cell`、`cells`、`frames` 选一种范围，再从 `line`、`lines`、`canvas`、`canvases`、`base` 选一种定位。先合并排除条件。 |
| 沿线稿包围 | `enclose` 指定 `scope`。从 `gap` 为 0 开始，细小断口可试着加到实际缝宽，检查 `gap_hint` 和 `bridges`。套索边本身不封口。用 `"holes":[[107,103]]` 在要保留的空区各点一次。 |
| 自己指定形状 | `polygon` 用同名点列直接画色面。`under` 用 `scope` 铺满圈定范围。大开口请贴着结构描边，先看空洞、袖口和前后遮挡。 |
| 管理底色 | `create` 建空底层。`style` 调 `visible`、`locked`、`opacity` 或 `position`。`recolor` 改颜色，`clear` 清色面并保留关联，`rebuild` 随新轮廓重算。`inspect` 单独一批只检查。 |
| 复用颜色 | `color` 可用 `#RRGGBB`、`#RRGGBBAA` 或 0–255 整数通道数组。也可改写成 `"sample":{"layer":1,"cell":6,"base":1}`，用本次完整范围内已确认的单一色面取色，该格只读。 |

一镜一批，最多 128 条，展开后合计访问不超过 256 格，文件最多 12288 字节。`gap` 取 0–40 纸面像素，`scope` 或 `polygon` 各 3–512 点，留空种子最多 24 个。开口、擦除、蒙版、混合笔画、关联不清和多源相对运动都要看实际结果。出现 `UNKNOWN_BASE` 或 `CHECK_MANUAL_BASE` 时保留手绘，勿自动覆盖。自动包围不用于视频、抽帧序列和纯位图线稿。

若画师明确要求替换已确认关联的手工单色面，先核对原层，再在 `recolor`、`clear` 或 `rebuild` 上设置 `"replace":true`。用同一预览导出 `compare`，包含 `summary.compare_required` 中每个格的首帧。缺失时会返回 `REVIEW_REQUIRED`。出图成功后仍须人工看图并确认。无变化的批次无需应用。

### R7.43　为整镜匹配已登记的 3D 背景

1. 授权后，由操作者点 **文件 → 本机 CLI → 登记 3D 背景…**，选可信的本机 Blender 文件及其依赖。可以挑场景、合集和相机分段，优先核对「背景」合集。核对首、中、尾小样后确认。分镜板会关闭自动执行脚本，仍然需要可信来源。需要插件才能正确求值的场景请核对机位。
2. 重新取得 live 快照。用 `shot list`、`background list` 和实际手绘构图匹配，列出每镜的选择和理由。公司工程里标题和素材名可能不可见，请按镜号、小样和用户确认的对应关系工作。片段长度相同不能证明匹配。已有背景的镜头跳过，包括隐藏的背景。
3. 例如 SC02 有 16 帧，创建只含 `{"op":"background-import","asset":"ASSET","timing":"match"}` 的 UTF-8 JSON。ASSET 换成当前清单的 `asset` 原值。不要传路径、脚本或相机设定。一个预览覆盖一整镜。

```text
fjb shot list --snapshot SNAP --json
fjb background list --snapshot SNAP --out ./posters --json
fjb edit preview --snapshot SNAP --shot SC02 --frames 1:16 --patch ./scene.json --json
fjb frame render --snapshot PREVIEW --shot SC02 --frames 1:16 --layers compare --out ./scene-review --json
fjb camera export --snapshot PREVIEW --shot SC02 --track background --samples frames --json
```

默认 `match` 要求动态素材的帧数和帧率一致，单帧可以全镜停住。`fit` 对齐首尾，中间可能跳帧或重复。`hold` 每帧前进一个源帧，过长裁尾、过短停在末帧。核对 `summary.track`、脚底、视线、切点、速度和遮挡。`check_object_overlap` 提醒检查是否导入了已有的独立模型。原物体机位保持原样。

登记最多 32 段，每段至多 7200 源帧，整批上限 512 MiB。确认新登记会替换原清单，旧的未应用导入预览失效。换工程、撤销授权或到期后需重新授权和登记。已应用的背景可随工程保存。要从源更新模型，请保留原场景和资源。修改已有背景的机位仍用 `background`。

两类操作都先复查再按下面的「应用和撤销」操作。分批应用后，逐批更新快照和修改编号，不把上次的请求号重复用于其他方案。

### 同步对比与交稿复核

对同一份 live 快照执行两次 edit preview，生成两种独立方案。不要各取一次快照。把返回的两个预览编号分别代入 PREVIEW_A 与 PREVIEW_B。

```text
fjb review compare --snapshot PREVIEW_A --against PREVIEW_B --shot SC01 --frames 1:48 --out ./compare --json
fjb review compare --snapshot PREVIEW_A --against PREVIEW_B --shot SC01 --frames 1:48 --align 7,5,10 --out ./impact --json
fjb review diff --snapshot SNAP --against PREVIEW_A --shot SC01 --frames 1:24 --out ./planned --json
```

compare 每次至多 720 帧，默认按帧号并排循环。`--align 7,5,10` 把原稿第 7 帧、A 版第 5 帧和 B 版第 10 帧放在同一时刻。用真实动作落点替换数字，原稿落点必须在区间内。灰底表示该版超出时长。重新生成的离线对照报告可用 I、O 设置循环首尾，L 切换循环，空格播放或暂停，方向键逐帧。框选局部同步放大，拖动平移，双击或 R 复位。1 看原稿，A、B 分别看改稿，0 看三版，C 只看两份改稿。核对各栏实际帧号。旧报告需要重新生成才能使用新增控件。

diff 的范围是计划允许变动的区间，必须覆盖方案原本的编辑范围。它还会核对其他镜头和隐藏层，列出镜长、顺移、运镜、道具、文字、特效和手绘等数据变化。对照预览时自动采用该预览作为方案。若用户确认应用 A，先释放 B 腾出快照名额。再按下节应用，保留原始 SNAP 和 A，取一次新的 live 快照作为 FINAL。

```text
fjb review diff --snapshot SNAP --against FINAL --plan PREVIEW_A --shot SC01 --frames 1:24 --out ./delivery --json
```

对照 changes、deviations、needs_review 和 totals。区分预期联动、保护键、原画变化、范围外变化以及未能核对的部分。看见差异先定位，不能自行覆盖。省略方案时可以比较两份快照，但身份不明确的格或时长连带变化需人工核实。交稿前还应看实际成片。报告和对照图都含工程信息，请留在可信的本机目录。

### 应用和撤销

只有画师确认采用本方案且在同一菜单勾选 **允许应用与撤销** 后才执行 apply。这个开关会允许同账户本机程序在本次授权剩余时间内执行修改。应用会改变当前工程，随后遵循软件现有的保存设置。REV 用预览返回的 revision，Q1 换成这次操作自己的请求号。相同请求重试沿用同号，成功回执不代表撤销后重新应用。不同请求不要重用同号。

```text
fjb edit apply --preview PREVIEW --if-revision REV --request-id Q1 --json
```

一次成功应用占一步历史。需要撤销时用返回的 transaction 替换 TX。只有最近一次且此后没有其他编辑才允许命令撤销。也可在软件中按 Ctrl+Z。撤销和释放快照是两件事。

```text
fjb edit undo --transaction TX --json
fjb snapshot release --snapshot PREVIEW --json
fjb snapshot release --snapshot SNAP --json
```

快照及预览各有效 5 分钟，同时最多 4 份。有效期间原稿有变化，旧方案会返回 REVISION_CONFLICT。重新读取、重新预览、重新确认。BUSY 时等待操作结束再试。遇到 EXPIRED 或 STALE_CONTEXT 要重新核对上下文。遇到 UNAUTHORIZED 或 POLICY_DENIED 即停止。操作后关掉写入或撤销授权。使用公司素材前核对项目类型和允许的使用范围。

## 先找对地方

| 用户说的对象 | 在哪里找 | 先检查什么 |
| --- | --- | --- |
| 整段镜头 | 时间轴顶部 SC 镜头条 | 编号、起止、顺序和片头留白 |
| 一张画停几帧 | 左边轨道名对应那一行的帧格 | 红框所在轨、播放头、起止和锁定 |
| 同一张画里的草稿、勾线、底色和道具 | 右侧画布图层 | 所在帧格、可见、锁和不透明度 |
| 整张画一起推拉 | 2D 摄像机轨 | 关键帧编号与当前播放帧分开看 |
| 绕人、地面透视、近远遮挡 | 3D 背景条 | 场景、相机、起止源帧、节奏点和绑定 |
| 字幕、注释 | 时间轴下方文字轨和右边「分解镜头」 | 文字类型、覆盖时间、上下轨和导出筛选 |

**时间轴的一条绘画轨可以有很多帧格，每个帧格又可以有多张画布图层。** 先选对轨和格，再动右侧图层。画面没有显示时，先检查播放位置、草稿隐藏、图层显隐、透明度、遮罩、变换和跟随物是否在画面内。缩略图只能作为定位线索。

## 一张时间换算表

- 记清工程帧率与参考视频帧率。记录时间码时写明最后一段是帧还是小数秒。24 fps 下，00:08 若指「秒:帧」，表示八帧。
- 界面镜内帧从第 1 帧计。第 1 帧的起点是零秒。若没有其他偏移，前镜 75 帧，第二镜第 37 帧对应全片第 112 帧。时间轴出现片头留白、负前导或裁剪时要按实际镜头起点换算。
- Blender 源段计入首尾。F112 到 F360 共 249 帧。原速同帧率，放在镜内第 3 帧开始，则第 3 帧对应 F112，第 251 帧对应 F360。变速、定格和节奏重映射后，直接读取「对应源帧」。
- 对齐表至少列出片内时间、全片位置、镜号、镜内帧、源帧和动作标志。未知处标「待核」，尤其是变帧率视频和切镜点。

## 在同一工程中另存版本

在正在编辑的文件夹工程中，选 **文件 → 另存为新版本…**，输入版本名。比如 V01 会建议 V02，跳过已用名称。不需要输入目录和扩展名。确认后，当前未保存的编辑也会进入新版本。写入和核对成功后，窗口切换到新入口，此后保存只更新这个版本。单文件或未保存的工程，先选择「另存为…」创建文件夹工程。

一个文件夹可以有多个 `.fjbproj` 入口。打开整个文件夹可选版本，打开具体入口则进入指定版本。各版本会共用工程资源，移动、备份和异机测试请保留完整文件夹。需要完全独立时另做整份副本。旧版无法完整识别新合并画布和自动底色关联。回退时打开升级前的稿件。

## 重复打开提醒

分镜板在同一个 Windows 登录会话内按实际工程入口判断。用文件夹和对应的入口文件打开同一工程，也会提示。两个目录中同名的工程各自独立。旧版程序或其他电脑已经打开的工程可能无法检测。

- 只想接着画，点「取消」回到原窗口。如果本来就在这个窗口里，点「重新载入」会从磁盘读取，撤销历史也会重置。还有未保存的更改时会再次询问。
- 想同时对照磁盘上的版本，点「打开副本」。这个窗口没有绑定原来的保存位置，修改后按 Ctrl+S 选择新目录。副本中看不到原窗口尚未保存的更改。

## 保护工程

1. 核对窗口标题、磁盘上最后保存的版本、镜号和能认出的动作。用户可能还有未保存笔画，不能用磁盘版本还原这部分。不要关闭其窗口或代为保存。
2. 目录工程要保留 `.fjbproj` 入口、`elements`、`frames`、共享素材及依赖。仅复制索引、带波浪号的备用索引或一段 3D 缓存都不够。旧版 `.sbproj` 也要核对外部视频、音频、场景及贴图。
3. 把整个工程和依赖复制到独立目录。记录原件清单、大小、修改时间和校验值。在副本中核对绝对链接、输出目的地和自动保存位置。不要改原件的索引、素材、缓存、备份或全局配置。
4. 出现「工程部分恢复」、缺素材或版本不匹配，暂停写入。找回匹配的素材和备用副本，重开逐格核查。无法判断时如实说明，避免保存空白结果覆盖原画。
5. 需要缩小体积可用 **文件 → 另存精简副本…**。选原目录外的新位置，等「副本已校验」后单独打开新工程。检查隐藏轨、跨镜参考、裁剪片段、角色绑定和可编辑性。精简后当前窗口仍可能停在原工程。
6. 交付前保存、关闭副本并重开。对比镜头数、每格曝光、保护区画面和外部依赖，确认原稿未写入。涉及公司或客户素材时，只在获准的环境和路径内处理，勿将工程、截图或日志贴进公开文档。
