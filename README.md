# 四川大学中文简历模板（Sichuan University Chinese CV Template）

川大学生制作的非官方中文简历模板，适用于科研申请、实习和校招。默认示例为一页 A4，页首配有四川大学校徽，包含教育背景、工作经历、代表作品和技术技能四个栏目。示例人物和经历均为虚构，替换为自己的内容即可使用。

An unofficial, one-page Chinese CV template for Sichuan University students. Edit the sample entries in `main.tex` and compile with XeLaTeX, or open the template directly in Overleaf.

**[在 Overleaf 中打开并创建自己的副本](https://www.overleaf.com/docs?snip_uri=https%3A%2F%2Fgithub.com%2Fshx2005%2Fsichuan-university-cv-template%2Freleases%2Flatest%2Fdownload%2Fchinese-academic-cv-template.zip&engine=xelatex)** · [查看示例 PDF](https://github.com/shx2005/sichuan-university-cv-template/blob/main/preview.pdf) · [下载可上传的 ZIP](https://github.com/shx2005/sichuan-university-cv-template/releases/latest/download/chinese-academic-cv-template.zip)

![模板的单页示例](https://raw.githubusercontent.com/shx2005/sichuan-university-cv-template/main/preview.png)

## 开始填写

如果希望在 GitHub 上维护自己的简历，点击仓库顶部 **Use this template → Create a new repository**。填写真实联系方式时，可将自己的副本设为 **Private**。

1. 点击上面的 Overleaf 链接，登录后在自己的项目中编辑。也可以在 Overleaf 首页选择 **New Project → Upload Project**，上传发布包。
2. 主文件是 `main.tex`。在 **Settings → Compiler** 中选择 **XeLaTeX**，点击 **Recompile**。一键入口已指定 XeLaTeX。
3. 搜索源码里的「填写简历」。先替换姓名、邮箱、电话和主页，再改学校、单位、作品和技能。作品可以写论文、课程设计、开源项目或作品集。
4. 预览无误后下载 PDF。篇幅取决于填写的内容，长标题会自动换行，内容增加时后续条目会下移。想保持一页，可精选两三项经历或删去一个示例作品。

## 常用改法

| 我想修改 | 在源码中操作 |
| --- | --- |
| 增减学校或一段实习 | 复制或删除对应的 `\cventry`、`\cvdetail` 及其要点列表 |
| 更换或隐藏川大校徽 | 默认图片为 `assets/scu-emblem.png`。要更换，请在 `\cvheader[assets/scu-emblem.png]{}` 中修改图片路径；要隐藏，改为 `\cvheader[]{}` |
| 放两枚校徽 | 上传两张图片，使用 `\cvheader[school-a.png]{school-b.png}` |
| 在单位名称左边放标志 | 上传图片，在单位对应的条目使用 `\cventry[company.png]{单位}{团队}{日期}` |
| 替换论文或项目 | 修改 `\cvpaper{链接}{题名}{日期}{署名与状态}{中文介绍}`；链接留空时直接显示题名 |
| 修改技能分类 | 编辑或增删 `\cvskill{类别}{工具或能力}` |
| 调页面留白 | 修改导言区 `geometry` 的四个边距；正文按内容顺序排版 |

中文字体使用 TeX Live 自带的 Fandol，校徽随模板包提供，编译时无需联网下载图片。在本地安装含中文支持的 TeX Live 后，可运行 `xelatex main.tex`。

## 分享给同学

转发本仓库或「在 Overleaf 中打开」链接，每位同学都能从相同示例创建自己的副本。此项目由学生制作并分享。Overleaf 当前的 Gallery 收录规则将简历模板列为不接受的类型；本项目通过其公开导入接口分享。[Overleaf 导入接口](https://www.overleaf.com/devs) · [Gallery 收录说明](https://docs.overleaf.com/templates/submitting-to-the-overleaf-template-gallery)

## 授权

模板源码和说明采用 [LaTeX Project Public License 1.3c](LICENSE)，维护者为 [shx2005](https://github.com/shx2005)。填写简历时可直接替换示例信息，所得简历 PDF 无须展示模板署名。

四川大学校徽用于标识学校，校徽图案不在模板源码的 LPPL 授权范围内。
