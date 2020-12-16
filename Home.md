## 关于本项目

本项目的目标是转换中国知网 `.caj` 格式的文献为**可选择文本、包含完整大纲信息**的 PDF 文件，使用 Python3 编写。

就目前所知，知网下载到的后缀为 `caj` 的文件内部结构其实分为两类：CAJ 格式和 HN 格式。目前本项目初步支持 CAJ 格式文件的转换，HN 格式仅支持基本文件信息和大纲信息的读取，但在文件内容结构的分析上也取得了一些微小的进展。关于本项目的使用请查阅 [README](https://github.com/JeziL/caj2pdf)。

## 目录

- [CAJ 和 HN](https://github.com/JeziL/caj2pdf/wiki/CAJ-%E5%92%8C-HN)
- [文件基本信息与大纲](https://github.com/JeziL/caj2pdf/wiki/%E6%96%87%E4%BB%B6%E5%9F%BA%E6%9C%AC%E4%BF%A1%E6%81%AF%E4%B8%8E%E5%A4%A7%E7%BA%B2)
  - [页面数和大纲项目数](https://github.com/JeziL/caj2pdf/wiki/%E6%96%87%E4%BB%B6%E5%9F%BA%E6%9C%AC%E4%BF%A1%E6%81%AF%E4%B8%8E%E5%A4%A7%E7%BA%B2#%E9%A1%B5%E9%9D%A2%E6%95%B0%E5%92%8C%E5%A4%A7%E7%BA%B2%E9%A1%B9%E7%9B%AE%E6%95%B0)
  - [大纲项目](https://github.com/JeziL/caj2pdf/wiki/%E6%96%87%E4%BB%B6%E5%9F%BA%E6%9C%AC%E4%BF%A1%E6%81%AF%E4%B8%8E%E5%A4%A7%E7%BA%B2#%E5%A4%A7%E7%BA%B2%E9%A1%B9%E7%9B%AE)
- [CAJ 格式的页面内容](https://github.com/JeziL/caj2pdf/wiki/CAJ-%E6%A0%BC%E5%BC%8F%E7%9A%84%E9%A1%B5%E9%9D%A2%E5%86%85%E5%AE%B9)
  - [文件结构](https://github.com/JeziL/caj2pdf/wiki/CAJ-%E6%A0%BC%E5%BC%8F%E7%9A%84%E9%A1%B5%E9%9D%A2%E5%86%85%E5%AE%B9#%E6%96%87%E4%BB%B6%E7%BB%93%E6%9E%84)
  - [caj2pdf 的实现细节](https://github.com/JeziL/caj2pdf/wiki/CAJ-%E6%A0%BC%E5%BC%8F%E7%9A%84%E9%A1%B5%E9%9D%A2%E5%86%85%E5%AE%B9#caj2pdf-%E7%9A%84%E5%AE%9E%E7%8E%B0%E7%BB%86%E8%8A%82)
- [HN 格式的页面内容](https://github.com/JeziL/caj2pdf/wiki/HN-%E6%A0%BC%E5%BC%8F%E7%9A%84%E9%A1%B5%E9%9D%A2%E5%86%85%E5%AE%B9)
  - [文件结构（未完成）](https://github.com/JeziL/caj2pdf/wiki/HN-%E6%A0%BC%E5%BC%8F%E7%9A%84%E9%A1%B5%E9%9D%A2%E5%86%85%E5%AE%B9#%E6%96%87%E4%BB%B6%E7%BB%93%E6%9E%84%E6%9C%AA%E5%AE%8C%E6%88%90)
- [libReaderEx 分析](Analysing-libreaderex)
- [参考资料](https://github.com/JeziL/caj2pdf/wiki/%E5%8F%82%E8%80%83%E8%B5%84%E6%96%99)
