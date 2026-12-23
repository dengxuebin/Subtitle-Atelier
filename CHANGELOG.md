# Changelog

## V1.0.9 — 2026-12-23 — Subtitle Atelier 品牌升级
- 产品名称、命令行横幅、Windows 控制台标题和 ASS 生成器标识统一为 **Subtitle Atelier（字幕工坊）**。
- 新增 `Subtitle_Atelier.bat` 主启动入口。
- 保留 `GGUF_Subtitle_Translator.bat` 兼容启动器，旧快捷方式、拖放操作和命令行参数继续有效。
- 翻译流程、模型适配、配置字段、断点文件格式、`--no-trans` / `--BS` 等命令行参数均保持不变。
- 原始 `config.json` 在发行包中按字节保留，包括原有 llama.cpp 可执行文件路径、模型设置和 ASS 样式。
- 增加品牌与兼容启动器回归测试；内置测试及全部 10 个独立测试脚本通过。

## V1.0.8 — 2026-12-12
- 修复 `--no-trans --BS science` 只使用中文主色、导致英文与中文上下同色的问题。
- 不翻译模式按 SRT 物理字幕行或 ASS `\\N` / `\\n` 换行检测中文和原文语言，并分别应用预设中的颜色、字体和字号。
- SRT 不翻译模式生成包含 Chinese / English 两种样式的 ASS；ASS 不翻译模式对各对白行添加行级样式覆盖，同时保留时间轴、布局、描边、阴影、特效和原文。
- `--zh-color` / `--en-color`、`--zh-font` / `--en-font`、`--zh-size` / `--en-size` 在不翻译模式也分别生效。
- 新增双语 SRT / ASS 无翻译分色回归测试。

## V1.0.7
- 明确区分翻译模式与 `--no-trans` 样式模式。
- SRT 翻译同时输出纯中文与双语 ASS，并分别设置中文/原文样式。
- 增加中英文颜色、字体、字号独立参数。

## V1.0.6
- 增加 `--no-trans`，跳过 GGUF / llama.cpp 启动，支持 ASS 与 SRT 样式处理。

## V1.0.5
- 增加 ASS 输入解析与翻译输出。
