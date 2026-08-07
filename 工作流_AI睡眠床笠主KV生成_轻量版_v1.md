# AI 睡眠床笠 · 主 KV 生成工作流(轻量版 v1)

> 适用阶段:概念机未量产
> 目标:5-10 张试水 KV(线下发布/官网 Hero 用)
> 视觉调性:**科技 30% + 生活 70%**(比 Eight_Sleep 更弱化科技感)
> 文档版本:v1 · 2026-07-22 · Mavis
> 适用范围:本批次 5-10 张;验证通过后扩展为完整版

---

## 0 · 一页速览(可贴墙)

```
[产品多角度图] + [风格参考图]
        ↓
   风格关键词锁定
        ↓
   Prompt 模板(3 风格 × 2-3 变体)
        ↓
   可灵 1.5 / 即梦 3.0 批量出图
        ↓
   Photoshop 合成(产品嵌场景)
        ↓
   调色 + Checklist 过审 → 终稿
```

---

## 1 · 输入物料清单(动手前必须备齐)

### 1.1 产品概念图
- **格式**:PNG 透明底,**至少 3 个角度**(正面 45°、俯视、侧视)
- **处理**:
  - 用 PS AI / remove.bg 抠图,边缘要干净
  - 输出一份"产品白底图集",命名 `product_{angle}.png`
  - 输出一份"产品透明 PNG",命名 `product_{angle}_transparent.png`
- **存放**:`/01_产品素材/原始/`、`/01_产品素材/处理后/`

### 1.2 风格参考图
- **来源**:本工作区 `物料/静图/`(406 张)+ 用户后续提供
- **筛选标准**(从 406 张里挑 5-8 张作为"风格锚"):
  - 必须是真实生活场景(卧室/晨光/夜景)
  - 弱化科技元素(不要电路/霓虹/数据流)
  - 色调偏暖(晨光)或偏冷(静谧蓝)
- **处理**:用 Eagle 或文件夹归档,命名 `ref_{风格关键词}_{序号}.jpg`

### 1.3 文字资产
- 品牌 Slogan(1 句话)
- 3 个核心卖点(每个 5-8 字)
- 字体规范(主标/副标/正文各一个字体)

---

## 2 · 工具链(已选好,直接用)

| 环节 | 工具 | 用途 | 备注 |
|---|---|---|---|
| **主出图** | **可灵 1.5** 或 **即梦 3.0** | 场景生成 | 中文语义强,产品一致性可用"参考图"功能 |
| **备选出图** | Midjourney v6.1 | 备选,质感更强 | 英文 prompt,适合最终定稿 |
| **产品一致性** | 可灵/即梦的"参考图上传" | 锁产品形态 | 替代 --cref,中文工具更友好 |
| **抠图合成** | Photoshop 2024 AI | 产品嵌场景 | 选择主体/移除背景 |
| **去背景** | remove.bg | 快速抠图 | 备用 |
| **调色** | PS Camera Raw / Lightroom | 统一色彩 | 同一 LUT 套所有图 |
| **素材管理** | Eagle 或本地文件夹 | 参考图归档 | 后续扩展必备 |

> 💡 **不用 Stable Diffusion / ComfyUI**:概念机阶段不值得花调参时间,可灵+即梦足够。

---

## 3 · 视觉风格锚点(防调性漂移)

### 3.1 调性比例
```
科技感 ███░░░░░░░ 30%
生活感 ███████░░░ 70%
```

### 3.2 调色板(主色 + 辅色 + 点缀)
- **主色**:晨光暖橙 `#F4A261` / 静谧深蓝 `#264653`
- **辅色**:雾灰 `#A8A8A8` / 米白 `#F1ECE2`
- **点缀**:科技银 `#C0C0C0`(只用于产品表面反光,场景里不超过 5%)
- **禁忌**:霓虹粉/电光蓝/纯黑/纯白

### 3.3 光影语言
- **主光**:自然光(窗光、晨光、暮光),**不要影棚硬光**
- **辅光**:侧逆光勾边,让产品边缘有"光晕感"
- **阴影**:柔和过渡,不要死黑

### 3.4 镜头语言
- **景别**:中景(主)+ 特写(辅)
- **视角**:略低机位(让产品/床有"被仰视"的庄重感)
- **构图**:三分法,主体偏左/右 1/3,留 1/3 给呼吸感

### 3.5 元素清单
- **必须有**:床、床笠、卧室空间(墙/窗/地板之一)
- **可有**:人(背影/侧脸/手部特写)、自然元素(绿植/窗帘褶皱)
- **不要有**:手机/平板 UI 截图、数据图表、电路板、霓虹灯、机器人

### 3.6 反例(出图时一眼否决)
- ❌ 产品变形/扭曲(AI 幻觉)
- ❌ 床笠纹理错乱
- ❌ 出现中文乱码文字
- ❌ 卧室像酒店样板间(太干净没生活感)
- ❌ 强科技元素(全息投影、数据流)

---

## 4 · Prompt 模板库(3 风格 × 2-3 变体)

> 通用后缀(所有模板都加):
> `--ar 21:9 --style raw` (横版构图)
> 或 `--ar 16:9` (标准宽屏)
> 或 `--ar 9:16` (竖版备用)

### 4.1 模板 A · 晨光卧室 Hero(主推)

**用途**:发布会主视觉、官网首屏

**英文 prompt(可直接复制)**:
```
A serene master bedroom at golden hour, soft morning sunlight streaming 
through linen curtains, a smart mattress topper on a low-profile bed 
as the hero, warm amber tones, dust motes in the light, lived-in 
but elegant interior, cotton bedding with subtle texture, a hint of 
modern minimalism, shot on Hasselblad X2D, 50mm f/2.8, shallow depth 
of field, photorealistic, editorial interior photography style.
--ar 21:9 --style raw
```

**中文要点**:
- 黄金时刻 + 晨光 + 窗帘
- 床笠是 Hero(主角),其他都是配角
- "lived-in but elegant"(有生活感但不邋遢)

**变体**(改 [场景词]):
- A1:黄金时刻(主推)
- A2:阴天柔光(沉稳)
- A3:黄昏暖光(温馨)

### 4.2 模板 B · 夜景静谧

**用途**:科技感稍强的场景,适合线下展板

**英文 prompt**:
```
A quiet bedroom at night, ambient warm bedside lamp glow, a smart 
mattress topper barely visible in low light, deep blue and warm 
amber color palette, soft shadows, moonlight through window, 
tranquil atmosphere, minimalist modern interior, no harsh lights, 
moody but not dark, shot on Sony A7R V, 35mm f/1.4, photorealistic.
--ar 21:9 --style raw
```

**变体**:
- B1:深蓝主调(静谧)
- B2:暖黄台灯(温馨夜读)
- B3:月光冷调(高级感)

### 4.3 模板 C · 产品细节特写

**用途**:展示产品本身(线下展板/官网产品页)

**英文 prompt**:
```
Extreme close-up of a premium smart mattress topper, focus on 
fabric texture and subtle technology details, soft top-down natural 
light, cotton-blend fabric with micro-perforations, color palette 
of warm white and silver, shallow depth of field, bokeh background 
of blurred bedroom, product photography style, shot on Phase One 
IQ4, 100mm macro, hyperdetailed, photorealistic.
--ar 16:9 --style raw
```

**变体**:
- C1:产品纹理(主)
- C2:产品边缘+床的过渡
- C3:产品俯视全景

### 4.4 模板 D · 人床关系(可选,1-2 张)

**英文 prompt**:
```
A young professional couple seen from behind, sitting on the edge 
of a bed in early morning, soft backlight, hair slightly messy, 
casual home clothes, the bed with smart mattress topper as the 
focal point of the scene, warm golden hour light, peaceful mood, 
lived-in bedroom, shot on Canon R5, 85mm f/1.4, photorealistic 
lifestyle photography.
--ar 16:9 --style raw
```

**注意事项**:人脸不出现正脸(避免 AI 失真),只用背影/侧影/手部。

### 4.5 Prompt 调参速查

| 想要的效果 | 加什么词 |
|---|---|
| 更生活 | `lived-in, candid, authentic` |
| 更高级 | `editorial, minimal, Hasselblad` |
| 更科技(轻微) | `subtle LED indicator, soft glow on fabric` |
| 更温暖 | `golden hour, warm amber, sunlight` |
| 更静谧 | `moody, deep blue, ambient light` |
| 降低饱和 | `muted tones, low saturation, film grain` |

---

## 5 · 5-10 张 KV 试水 SOP(6 步标准流程)

### Step 1 · 素材准备(1.5h)
- 整理产品图:抠图 → 白底图集 + 透明 PNG
- 挑 5-8 张风格参考图(从 406 张里筛)
- 锁定调色板(打印色卡贴在墙上)
- **产出物**:`/01_产品素材/处理后/`、`/02_风格参考/锚点/`

### Step 2 · 风格关键词固化(30min)
- 用 GPT/Claude 反向解构 3-5 张参考图的风格关键词
- 输出"风格关键词卡片":光影 + 色调 + 镜头 + 氛围(各 5 个词)
- 复制 4.5 的"调参速查表"贴在工作区
- **产出物**:`/03_风格卡片/v1.md`

### Step 3 · Prompt 套模板(1h)
- 从第 4 节选 5-10 个 prompt 组合:
  - 模板 A × 2-3 张(主推)
  - 模板 B × 1-2 张
  - 模板 C × 1-2 张
  - 模板 D × 1 张(可选)
- 改 [场景词] 和 [变体],生成具体 prompt
- **产出物**:`/04_prompts/v1_批次.md`

### Step 4 · 批量出图(2-3h)
- **工具**:可灵 1.5 或即梦 3.0
- **操作**:
  - 每个 prompt 跑 4-8 张
  - 开启"参考图上传"功能(锁产品形态)
  - 用 seed 锁定风格相近的系列感
- **筛选**:每组挑 1 张最佳,其余归档备选
- **产出物**:`/05_AI出图/原始/`,每张 4-8 个候选

### Step 5 · 合成(1.5-2h)
- PS 打开 AI 出的最佳图
- 叠加"产品透明 PNG",调位置/大小/光影
- 让产品融入场景:调色阶、加阴影、匹配环境光
- 同一 LUT 调色,统一系列感
- **产出物**:`/06_合成稿/v1/`

### Step 6 · 终稿与归档(30min)
- 导出规格:
  - 16:9 → 3840×2160(4K)
  - 21:9 → 5120×2160(超宽)
  - 9:16 → 2160×3840(竖版备用)
- 命名:`KV_{编号}_{场景}_{版本}.png`
  - 例:`KV_01_晨光卧室_主_v1.png`
- Checklist 过审(见第 6 节)
- **产出物**:`/07_终稿/v1/`

### 总时间预估:7-9 小时(可分 2 天做)

---

## 6 · 质量控制 Checklist(出图后必过)

每张终稿过一遍这个表,任一不过就回炉:

| # | 检查项 | 通过标准 |
|---|---|---|
| 1 | 产品一致性 | 产品形态与原图无明显变形 |
| 2 | 床笠纹理 | 无错乱/扭曲/重复 |
| 3 | 调性统一 | 5-10 张色温/饱和度一致 |
| 4 | 构图 | 三分法,主体在视觉中心 |
| 5 | 文字位 | 留出 1/3 给 Slogan/卖点(不挡主体) |
| 6 | 分辨率 | ≥ 4K,可投放 |
| 7 | 反例排查 | 无 3.6 列出的反例 |
| 8 | 调色统一 | 同一 LUT,色相一致 |
| 9 | 边缘干净 | 产品边缘无抠图残留/白边 |
| 10 | 场景合理 | 卧室元素搭配自然,不怪异 |

---

## 7 · 命名与归档(本批次)

```
/Users/mac/Desktop/品牌视觉/
├── 01_产品素材/
│   ├── 原始/
│   └── 处理后/
├── 02_风格参考/
│   └── 锚点/
├── 03_风格卡片/
│   └── v1.md
├── 04_prompts/
│   └── v1_批次.md
├── 05_AI出图/
│   └── 原始/
├── 06_合成稿/
│   └── v1/
├── 07_终稿/
│   └── v1/
├── 物料/                    (原有)
└── 工作流_AI睡眠床笠主KV生成_轻量版_v1.md  (本文件)
```

---

## 8 · 本批次交付物清单

5-10 张试水 KV 跑完后,需要交付:

- [ ] 5-10 张终稿 KV(PNG,4K)
- [ ] 1 份"风格方向选定报告"(从 3 种风格中选 1-2 种)
- [ ] 1 份"Prompt 模板最终版"(去重+优化)
- [ ] 1 份"经验教训记录"(哪些 prompt 有效,哪些失败)

---

## 9 · 下一批(待补,本版本不写)

跑完本批次后,基于实际效果再决定是否补:
- 工具账号清单与订阅方案
- 50/100 张矩阵式扩展 SOP
- 全渠道适配(社媒/电商/官网各尺寸)
- 动图/视频 KV 模板(基于现有动图素材)
- 完整版 v2 工作流

---

> **反馈通道**:跑完后告诉我哪些 prompt 有效、哪些 prompt 翻车、哪些环节卡时间,我据此升级 v2。
