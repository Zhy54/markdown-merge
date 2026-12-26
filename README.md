# 文本合并器

把多份 Markdown 和 TXT 文件按你排好的顺序合成一份文档。可以混合添加 `.md`、`.markdown` 和 `.txt` 文件，合并结果另存，原文件保持不变。

[下载 Windows 版（v1.1.0 · default.exe）](https://github.com/Zhy54/markdown-merge/releases/download/v1.1.0/default.exe) · [发行说明](https://github.com/Zhy54/markdown-merge/releases/tag/v1.1.0) · [Python 源码](text_merge_gui.py)

![文本合并器中依次排列前言、路线说明、每日行程、行李清单和附录，选中了第三个文件，已勾选插入分割线](docs/images/merge.png)

## 按列表顺序合并

1. 点击「添加文件」，选取至少两个文件。图中的五份材料将合成一本徒步手册。
2. 选中列表项，用「上移」或「下移」调整顺序。例如，把「每日行程」移到「行李清单」前面。
3. 默认在相邻文件之间插入 Markdown 分割线 `---`。取消勾选后，文件之间只留一个空行。
4. 点击「开始合并并另存为」，选择新文件名。默认保存为 `.md`，也可选 `.txt`。

程序会尝试按 UTF-8（含带 BOM 的文件）和 GB18030 读取文本，统一输出为 UTF-8。合并时会去掉每个文件末尾的空白，不会复制图片或改写相对链接。

## 从源码运行

使用带有 Tkinter 的 Python 3.10 或更高版本，在仓库目录执行以下命令。

```sh
python text_merge_gui.py
```
