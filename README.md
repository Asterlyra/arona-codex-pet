# 阿洛娜 · Arona

一个蓝白水手服、白色大蝴蝶结的自定义 Codex 宠物，原名「小蓝」。

![阿洛娜的待机画面](preview.png)

## 安装到 Codex

下载本仓库的 ZIP，将 `pet.json` 和 `spritesheet.webp` 放在同一个 `xiaolan` 文件夹内：

- macOS / Linux：`~/.codex/pets/xiaolan/`
- Windows：`%USERPROFILE%\.codex\pets\xiaolan\`
- 自定义了 `CODEX_HOME`：`$CODEX_HOME/pets/xiaolan/`

在支持本地自定义宠物的 ChatGPT / Codex 桌面版中，打开 **设置 → Pets（宠物）**，刷新列表或重启应用后选择 **阿洛娜**。这份包针对本地宠物目录；不要把 v2 图集裁成网页上传界面要求的其他尺寸。参见 [ChatGPT 宠物指南](https://learn.chatgpt.com/docs/pets)。

已有安装可直接更新原 `xiaolan` 目录中的配置。内部 ID 保持不变，不需要另装一份。

## 文件

- `pet.json`：宠物名称、说明和图集路径。
- `spritesheet.webp`：供 Codex 读取的无损动画图集，1536 × 2288 像素，8 列 × 11 行。
- `spritesheet.png`：原始透明图集，作为可编辑素材保留。
- `preview.png`：从图集提取的预览，无需安装。

这是独立的社区宠物，不包含 Codex 或 ChatGPT 客户端代码。

## License

本仓库以 [MIT 许可证](LICENSE)发布。授权仅涵盖发布者有权许可的内容，不包含第三方角色、商标或其他第三方素材的权利。
