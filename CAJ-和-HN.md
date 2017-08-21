## 文件格式标识符

就目前所知，`.caj` 文件内部结构有两种不同的类型，通过文件头部的字符进行标识，分别为 `CAJ` (43 41 4A) 和 `HN` (48 4E)。

|变量|偏移地址|类型|值|
|---|---|---|---|
文件类型标识|0x0|char[]|43 41 4A 或 48 4E|

## 两种文件格式的异同

CAJ 和 HN 格式的文件，都包含相同结构的**页面数、大纲项目数**和**大纲项目内容**三部分信息，只是偏移地址有所不同。这部分在[文件基本信息与大纲](https://github.com/JeziL/caj2pdf/wiki/%E6%96%87%E4%BB%B6%E5%9F%BA%E6%9C%AC%E4%BF%A1%E6%81%AF%E4%B8%8E%E5%A4%A7%E7%BA%B2)中一并说明。

CAJ 和 HN 格式的文件具体页面数据的结构不同，分别在 [CAJ 格式的页面内容](https://github.com/JeziL/caj2pdf/wiki/CAJ-%E6%A0%BC%E5%BC%8F%E7%9A%84%E9%A1%B5%E9%9D%A2%E5%86%85%E5%AE%B9)和 [HN 格式的页面内容](https://github.com/JeziL/caj2pdf/wiki/HN-%E6%A0%BC%E5%BC%8F%E7%9A%84%E9%A1%B5%E9%9D%A2%E5%86%85%E5%AE%B9)中说明。