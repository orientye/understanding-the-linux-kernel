# 仓库协作指南

## 内核源码

- 优先查阅仓库旁边的 `../linux`，以内核源码中的对应实现为准。
- 如果本地目录不存在或缺少对应源码，可参考 [Bootlin Elixir](https://elixir.bootlin.com/linux/latest) 或 [Linux 内核上游仓库](https://github.com/torvalds/linux/)。
- 引用源码时，写明函数名，并附上对应文件的 Bootlin Elixir 链接。链接默认使用 `https://elixir.bootlin.com/linux/latest/source/<文件路径>`，其中 `<文件路径>` 相对于内核源码根目录。

## 笔记写作

- 笔记使用 AsciiDoc（`.asc`）。
- 正文以中文为主，内核术语可保留英文原文。
