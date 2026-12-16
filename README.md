# 三色晴空 · Tricolour Sky

一套给 **DeepSeek Harness** 的双主题皮肤：亮色叫「晴空」，暗色叫「墨窗」。

白天是蓝天与云上的少女，入夜是窗边的教室。两幅插画，两套安静的配色，一点琥珀微光。

**版本 1.0.3** · [更新日志](#更新日志)

![三色晴空：亮色「晴空」与暗色「墨窗」的界面示意](preview/compare.webp)

> 配图为界面示意图（非真实会话截图）；其中的工作区名、用量、账号均为虚构示例，不含真实会话、账号或本机路径。

## 预览

| 晴空 · 亮色 | 墨窗 · 暗色 |
| :---: | :---: |
| ![晴空 · 亮色界面示意](preview/light.webp) | ![墨窗 · 暗色界面示意](preview/dark.webp) |

|  | 亮色「晴空」 | 暗色「墨窗」 |
| --- | --- | --- |
| 壁纸 | 白昼蓝天、白云与少女 | 窗边教室、深蓝夜色 |
| 面板 | 清亮蓝白 | 沉静墨蓝夜色 |
| 强调色 | 晴空蓝 + 琥珀焦点 | 月光蓝 + 暖金焦点 |

### 这套皮肤

- **清亮的面板** —— 侧栏是一块清亮的蓝白色，输入卡是干净的浅色卡片；文字清晰，不被背景干扰。侧栏控件没有额外的位移，展开、收起时左上角的按钮都留在原位。
- **晴空蓝的新会话** —— 亮色是一枚沉静的晴空蓝渐变按钮，暗色换成月光蓝；顶部标题行、面板行都保持直边。
- **一点琥珀微光** —— 当前工作区左侧有一根短金线；输入卡聚焦时出现琥珀色光环，而不是常见的蓝色描边。
- **细节收拢** —— 底部第四个上下文胶囊也有独立底衬；工具提示键帽、设置卡按钮禁用态、Windows 标题栏下会话列左上角的直边都已补齐。
- **随 DSH 切换明暗** —— 跟随 DSH 的亮色 / 暗色模式；壁纸、面板和按钮一起换装，不是简单反色。

## 安装

1. 克隆或下载本仓库，把整个文件夹放到 DSH 的皮肤目录：

   ```bash
   # macOS / Linux
   git clone https://github.com/SereneJi/tricolour-sky.git ~/.dsh/skins/tricolour-sky
   ```

   ```powershell
   # Windows PowerShell
   git clone https://github.com/SereneJi/tricolour-sky.git "$HOME\.dsh\skins\tricolour-sky"
   ```

   文件夹名、以及 `skin.json` 里的 `id`，都应是 `tricolour-sky`。

2. 打开 DeepSeek Harness 的皮肤中心，刷新皮肤列表，选中「三色晴空」。
3. 在 DSH 的明暗设置里切换「浅色 / 深色 / 跟随系统」，两套配色会随之切换。皮肤中心里的遮罩滑杆会调整壁纸的遮罩深浅。

刷新皮肤列表或重新加载页面即可生效，不需要重启应用。

### 更新

如果已经装过：

```bash
cd ~/.dsh/skins/tricolour-sky
git pull --ff-only
```

然后在皮肤中心刷新并重新加载页面。1.0.3 更换了壁纸与大部分样式，更新后请重新加载一次。

### 卸载 / 换回

在皮肤中心选回其它皮肤，再删除 `~/.dsh/skins/tricolour-sky/` 文件夹即可。

## 兼容与限制

- 需要带 **皮肤中心（皮肤格式 v2）** 的 DeepSeek Harness；没有皮肤中心的旧版本不会出现在列表里。
- 在 Windows 桌面版 DSH 上验证；macOS / Linux 未实机测试。
- 纯 CSS + 图片，无 hooks、无脚本、无网络请求。
- 主题依赖 DSH 的公开语义锚点（如 `data-pane`、`data-slot`）。少量锦上添花的细节按组件类名后缀匹配，DSH 更新后若类名变化会自动失效，不影响配色与壁纸主体。
- 它是第三方非官方主题；若 DSH 未来改动界面结构，部分细节可能需要跟着适配。

## 主题结构

| 文件 | 作用 |
| --- | --- |
| [skin.json](skin.json) | 主题清单：id、名称、版本、预览图、壁纸与遮罩 |
| [skin.css](skin.css) | 亮色「晴空」/ 暗色「墨窗」两套语义 token |
| [patches.css](patches.css) | 侧栏样式、新会话按钮、琥珀焦点、底部胶囊与细节修复 |
| `assets/` | 亮色 `bg-light.webp`、暗色 `bg-dark.webp` 壁纸 |
| `preview/` | README 用的亮 / 暗 / 对比示意图 |

## 更新日志

### 1.0.3 — 2026-12-16

- **主题改版**：以亮色「晴空」/ 暗色「墨窗」两张插画替代 1.0.2 的纸面设计；清亮的蓝白侧栏与沉静墨蓝夜色、晴空蓝新会话按钮、琥珀焦点、底部四个胶囊统一带底衬。
- **并入原仓库修复**：1.0.1 的工具提示键帽和设置卡保存 / 取消按钮禁用态；1.0.2 的 Windows 标题栏会话列左上角直边。
- **文档与配图**：重写中文 README；新增 1600×1000 的亮 / 暗示意图和一张 2000×1000 对比图，示例数据均为虚构。

### 1.0.2 — 2026-10-24

- 会话列左上角改直边，去掉圆角裁出的亮三角。

### 1.0.1 — 2026-10-24

- 修复插件设置卡保存按钮禁用态的文字不可见。
- 补全以 `_key` 结尾的快捷键键帽样式。

### 1.0.0 — 2026-10-24

- 初版「三色晴空」纸面主题。

## 出处与使用说明

- 背景插画：两张图均由主题作者提供，原图版权归原作者所有。这里只做个人使用的壁纸适配，请勿商用，也请勿把插画本身单独再分发。
- 样式代码：SereneJi；采用 DSH 皮肤中心 v2 的皮肤格式。
- DeepSeek Harness、DeepSeek 的名称与标识归各自权利人所有；本项目是非官方主题。
- 配图为根据最终样式制作的界面示意图，不是 DSH 的真实会话截图。

<details>
<summary><b>English (short)</b></summary>

**Tricolour Sky** is a dual-theme skin for DeepSeek Harness.

- **Light · Clear Sky** — a bright daytime sky illustration with a crisp sky-blue sidebar and composer, a sky-blue new-session button, and amber focus accents.
- **Dark · Ink Window** — a classroom at dusk with a deep ink-blue sidebar, a moon-blue button, and warm-gold accents.

**Install** — clone the repository into `~/.dsh/skins/tricolour-sky`, open the DSH Skin Center, refresh the list, and pick **三色晴空**. Requires DSH with the v2 Skin Center. Pure CSS and images; no hooks, scripts, or network requests. Tested on the Windows desktop app; macOS and Linux are untested.

**Preview images** are illustrative UI mockups, not real session screenshots. Workspace names, usage figures, and the account shown are fictional. Wallpaper illustrations are provided by the theme author; copyright belongs to their original creators. Please do not use the illustrations commercially or redistribute them separately.

</details>
