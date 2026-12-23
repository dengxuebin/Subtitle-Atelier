# Subtitle Atelier V1.0.9｜字幕工坊

**Subtitle Atelier** 是一个面向 Windows 的本地 GGUF 字幕翻译与 ASS 样式处理工具。使用 llama.cpp 本地服务，支持 SRT / ASS，默认逐条直译并逐条保存检查点。

**当前版本：V1.0.9** · **Windows 10 / 11** · **Python 3.10+**

## 品牌升级

- 产品显示名称统一为 **Subtitle Atelier（字幕工坊）**。
- 主启动入口为 `Subtitle_Atelier.bat`。
- 原 `GGUF_Subtitle_Translator.bat` 保留为兼容启动器，旧快捷方式、拖放操作和命令行参数仍可使用。
- 本次仅调整产品名称与版本标识，不改变翻译逻辑、模型适配、配置字段或命令行参数。

## 功能

- **翻译模式**：逐条翻译 SRT / ASS，每条成功后立即写入检查点，支持中断续接。
- **双语与纯中文输出**：支持纯中文、双语 SRT，以及可设置字体/颜色/字号的纯中文 ASS、双语 ASS。
- **ASS 输入**：保留原始时间轴、脚本信息、说话人、边距和特效。
- **独立样式模式**：`--no-trans` 不加载 GGUF、不启动 llama.cpp，只修改字幕样式。
- **四种样式预设**：`movie`、`simple`、`science`、`warm`。
- **模型适配**：PLaMo PFML3 Direct、Index Direct、通用 Chat Direct。
- **逐条保存**：翻译成功后立即保存；重新运行同一输入可续接。

## 快速开始

从 [GitHub Releases](https://github.com/dengxuebin/Subtitle-Atelier/releases) 下载完整 ZIP 并解压。编辑 `config.json` 中的 `llama_exe` 和 `model_path`，然后双击 `Subtitle_Atelier.bat`，或把 SRT / ASS 文件拖到 BAT 图标上。

旧启动器 `GGUF_Subtitle_Translator.bat` 仍然保留，以兼容以前创建的快捷方式和脚本。

### 翻译字幕

```cmd
Subtitle_Atelier.bat "D:\Videos\\movie.srt" --BS science
Subtitle_Atelier.bat "D:\Videos\\movie.ass" --BS science
```

### 仅修改样式，不翻译

```cmd
Subtitle_Atelier.bat "D:\Videos\\movie.srt" --no-trans --BS science
Subtitle_Atelier.bat "D:\Videos\\movie.ass" --no-trans --BS science
```

### 自定义中英样式

```cmd
Subtitle_Atelier.bat "D:\Videos\\movie.srt" --BS science --zh-color "#55D7E8" --en-color "#FFFFFF" --zh-font "Microsoft YaHei" --en-font "Arial" --zh-size 46 --en-size 38
```

## 常用参数

- `--BS movie|simple|science|warm`：选择样式预设。
- `--no-trans`：只修改样式，不翻译。
- `--zh-color` / `--en-color`：分别设置中文 / 原文颜色。
- `--zh-font` / `--en-font`：分别设置中文 / 原文字体。
- `--zh-size` / `--en-size`：分别设置中文 / 原文字号。

完整参数、配置说明和限制请查看发行包内的 README.md。

## 测试

下载并解压完整发行 ZIP 后，在解压目录中运行：

```cmd
py -3 translate_srt.py --self-test
for %F in (tests\test_*.py) do py -3 "%F"
```

V1.0.9 包含 10 个独立测试脚本；测试覆盖 SRT / ASS、样式处理、检查点恢复、PLaMo / Index / Generic 模拟 API，以及品牌和旧启动器兼容性。模拟 API 测试不等同于真实 GGUF 推理或 Windows / Intel Arc 实机渲染。

## 历史版本

- [V1.0.8 原始发布包](https://github.com/dengxuebin/Subtitle-Atelier/releases/tag/v1.0.8) 保留不变。
- [全部 Releases](https://github.com/dengxuebin/Subtitle-Atelier/releases)

## SHA256

```text
f4906a088432aba7fdeb93a48f93ddc01435052296a8bba868b00f325a244bcc  Subtitle_Atelier_V1.0.9.zip
```

## 限制

- 暂不支持 SSA / VTT。
- ASS 的 `[Events]` 中 `Text` 字段须按标准格式位于最后。
- 复杂卡拉 OK 逐字动画的原文控制标签会保留，但译文不会自动获得完全对应的逐字动画效果。
- 真实推理速度与兼容性取决于模型、量化、llama.cpp 构建和硬件。
