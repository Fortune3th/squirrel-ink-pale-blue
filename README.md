# 墨夜淡蓝 · Ink Pale Blue

一款给 macOS 鼠须管（Squirrel）用的极简外观：**半透明黑色磨砂底 + 淡蓝色选中框**，紧凑留白，适合深色桌面。

> A minimal Squirrel input-method theme for macOS: a translucent black frosted panel with a pale-blue selected candidate and compact spacing.

## 预览

没有截图也能想象：

- 面板是约 90% 不透明的黑色，背后透出桌面的磨砂模糊
- 当前选中的词条是一块淡蓝色（`#C7E8FF`，95%）圆角色块，文字为深海军蓝
- 其余候选是浅蓝白文字，直接排在黑底上
- 候选行距 2、选中框圆角 4、面板圆角 7，只留一点点呼吸空间

## 特性

- **黑底 + 淡蓝选中框**：深色桌面下对比干净，选中项一眼可见
- **紧凑排布**：针对鼠须管新的布局参数调过圆角与行距，不再有大片留白
- **只覆盖外观**：不碰 `squirrel.yaml`，不改变你的输入方案、词库或按键行为
- **跟随系统深浅色**：`color_scheme` 与 `color_scheme_dark` 都指向同一主题，两种模式下外观一致

## 兼容性

在 macOS 上使用 **2026-12-22 Nightly 版 Squirrel**（内置 librime 1.19.0）实际调校并验证。
旧版本鼠须管可能不支持 `corner_radius`、`hilited_corner_radius`、`line_spacing`、`spacing` 等较新的样式键，此时面板仍会使用黑底淡蓝配色，但圆角和留白可能不同。建议升级到最新 Nightly。

## 安装

1. 确认本机已安装鼠须管，且用户配置目录在 `~/Library/Rime/`。
2. 把 `squirrel.custom.yaml` 复制到 `~/Library/Rime/squirrel.custom.yaml`：

   ```bash
   cp squirrel.custom.yaml ~/Library/Rime/squirrel.custom.yaml
   ```

   如果该位置已有同名文件，请先备份并手动合并 `patch:` 下的内容，不要直接覆盖自己的其他定制。

3. 重新加载配置：

   ```bash
   "/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --reload
   ```

4. 切换到鼠须管并输入任意拼音，即可看到新外观。

## 配色表

鼠须管颜色格式是 `0xAABBGGRR`（Alpha、蓝、绿、红，注意不是常见的 RRGGBB）；下表的十六进制颜色是换算后的直观值。

| 用途 | 配置键 | 实际颜色 |
| --- | --- | --- |
| 面板底色 | `back_color: 0xE6000000` | 黑色，90% 不透明 |
| 选中框底色 | `hilited_candidate_back_color: 0xF2FFE8C7` | 淡蓝 `#C7E8FF`，95% 不透明 |
| 选中词条文字 | `hilited_candidate_text_color: 0x4A3216` | 深海军蓝 `#16324A` |
| 选中词条序号 | `hilited_candidate_label_color: 0x7E582E` | `#2E587E` |
| 选中词条注释 | `hilited_comment_text_color: 0x875F32` | `#325F87` |
| 未选中词条文字 | `candidate_text_color: 0xFFF2E6` | 浅蓝白 `#E6F2FF` |
| 未选中序号 | `label_color: 0xBDA68F` | 灰蓝 `#8FA6BD` |
| 未选中注释 | `comment_text_color: 0xBDA286` | 灰蓝 `#86A2BD` |
| 编码中文字 | `text_color: 0xB87B2F` | 蓝色 `#2F7BB8` |
| 高亮编码文字 | `hilited_text_color: 0x945F1D` | 深蓝 `#1D5F94` |

## 自定义

直接编辑 `~/Library/Rime/squirrel.custom.yaml`，保存后重新执行上面的 `--reload` 命令，改动会写入 `~/Library/Rime/build/squirrel.yaml` 并立即生效。

- **想更透或更实**：改 `back_color` 的前两位 Alpha，例如 `0xD9000000` 更透，`0xF2000000` 更实。
- **想换选中色**：改 `hilited_candidate_back_color`。例如淡紫可换成 `#E3D7FF`，编码为 `0xF2FFD7E3`。
- **想整体更紧凑**：把 `corner_radius`、`hilited_corner_radius`、`line_spacing`、`spacing` 继续调小，或设为 0 尝试直角。
- **字体**：本主题没有指定字体，沿用你在 `squirrel.yaml` 里的 `style/font_face`、`font_point` 等设置。如果希望与本主题一起固定为 Avenir 16，可以在 `patch:` 下追加 `style/font_face: Avenir` 和 `style/font_point: 16`。

## 卸载

删除 `~/Library/Rime/squirrel.custom.yaml`，然后重新加载配置即可恢复默认外观。如果之前已有自己的外观定制，请恢复备份的文件。

## 许可

[MIT](LICENSE)
