## 文件结构（未完成）

HN 格式的内容数据分为两部分：页面索引和页面数据。页面索引给出各页面的页码、页面数据地址等信息；页面数据则分为两部分，一部分是页面文字（数据格式未知），另一部分是页面的图像数据（数据格式分析未完成）。

### 页面索引

紧接 HN 格式的大纲项目数据，数据格式如下：

```c
struct page_index {
    int text_offset;    // 页面文字偏移量
    int text_length;    // 页面文字数据长度
    short images_per_page;
    short unknown_index2;
    int unknown[2] = {0, 0};
}
```
*注：其中 `images_per_page`值为从 1 开始的整数。 `unknown_index2` 似与页面的页码有关。*

### 页面数据

#### 页面文字

数据格式未知。

详情请见：[HN-格式的页面数据](HN-格式的页面数据)

#### 页面图像

每个页面的图像数据紧接文字数据，即 `text_offset + text_length` 为该页面图像数据的起始偏移量，数据格式如下：

```c
struct page {
    int page_type;     // 图像类型
    int image_offset;  // 图像数据起始偏移量
    int image_length;  // 图像数据长度
}
```

其中，当 `page_type` 为 1, 2 时，已确定图像数据以完整的 JPEG 文件交换格式储存。其他取值所代表的意义，如下表所示：

|page_type|图像数据格式|
|:---:|---|
|0|JBIG 压缩|
|1|JPEG|
|2|JPEG|
|3|JBIG2 压缩|
|4|JPEG 2000|

推测的依据是 Android 版本 CAJViewer 中 `libreaderex.so` 库文件反编译源码中如下的代码段：

```c
switch (v6) {
case 3:
    result = CImage::DecodeJbig2(v7, v8, 0);
    break;
case 1:
case 2:
    result = CImage::DecodeJpeg((char *)v7, v8, 0, (unsigned int)(v6 - 1) <= 0, a5, a6);
    break;
case 0:
    result = CImage::DecodeJbig(v7, v8, 0);
    break;
case 4:
    result = CImage::DecodeJpeg2000(v7, v8, 0, a5, a6);
    break;
default:
    goto LABEL_2;
}
```
目前 `page_type` 为 0, 1, 2, 3 的情况可成功提取页面图像， `page_type` 为 4暂时没有在样本中遇到。
