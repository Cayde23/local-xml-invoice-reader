# 本地 XML / OFD 发票阅读器

**v0.4.0** · 在浏览器中离线查看电子发票，按价税合计批量重命名。无需账号或服务器。

[下载免安装版 ZIP](https://github.com/Cayde23/local-xml-invoice-reader/raw/refs/heads/main/XML%E5%8F%91%E7%A5%A8%E9%98%85%E8%AF%BB%E5%99%A8-%E5%85%8D%E5%AE%89%E8%A3%85%E7%89%88.zip) · [下载源码 ZIP](https://github.com/Cayde23/local-xml-invoice-reader/raw/refs/heads/main/XML-invoice-reader-source.zip) · [更新记录](RELEASE_NOTES.md)

## 快速开始

1. 解压免安装包，用桌面版 Microsoft Edge 或 Google Chrome 打开 `XML发票阅读器.html`。
2. 拖入一张或多张 XML / OFD 即可预览。批量改名建议直接拖入一个文件夹并点击“允许读写”，也可以点“打开并授权文件夹”。
3. 点击列表行、上一张或下一张切换预览。选中金额或内容输入框可逐张编辑命名用的文字。打印和另存 PDF 只针对当前预览。
4. 选择统一命名规则，核对每行预计的新名称，再点击“批量重命名”。勾选仅控制批量范围，“仅重命名本张”只处理当前预览。

默认名称为 `139.00.xml`。可选发票号码、类别、内容，例如 `139.00_普通发票_餐饮.xml`。重名自动追加 `（2）`、`（3）` 等编号，实际结果取决于执行时的目录内容。

## 文件与隐私

- 每批最多 200 个文件、合计 512 MB。目录导入只扫描当前层。批量改名要求所选文件在同一目录。
- 阅读器在本机解析发票。勾选“记住上次文件夹”后，浏览器仅保存最近的目录引用。可点击“忘记文件夹”清除记录。权限确认与保存期限由浏览器控制。
- **改名会修改源目录。** 程序先写入新文件并校验内容，再移除原文件。操作期间请勿同时修改目录。若移除失败，请按提示检查两份文件。

## 支持范围

- XML 支持 EInvoice 通用字段、商品明细、税额检查和原文核对。单个 XML 上限 10 MB、5,000 行明细。
- OFD 支持常见文本、路径、图像及模板，单个文件上限 64 MB。特殊字体、裁剪、印章等可能显示不完整。无法可靠识别总额时请核对票面后手动补填。
- 票面供阅读核对，不提供税务查验或数字签名验证。目录授权、记忆和打印效果可能因浏览器设置而异。

## 本地构建与测试

解压 `XML-invoice-reader-source.zip` 后在源码根目录执行以下命令。构建使用 Python 3.10+，测试使用 Node.js 24。运行免安装版无需安装这些工具。

```sh
python tools/build.py
python tools/test_reader.py
node tools/test_batch.js
python tools/package.py
python tools/package_v4.py
```
