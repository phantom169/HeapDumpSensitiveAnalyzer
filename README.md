# HeapDumpSensitiveAnalyzer
HeapDump 敏感信息分析工具（Java 8+）

## 用法

只有这一种写法，不需要任何其它参数：

```
java -jar HeapDumpSensitiveAnalyzer.jar <heapdump文件>
```

## 示例

```
java -jar HeapDumpSensitiveAnalyzer.jar heapdump
java -jar HeapDumpSensitiveAnalyzer.jar heapdump.hprof
java -jar HeapDumpSensitiveAnalyzer.jar D:\dump\heapdump.zip
```

- 自动识别 HeapDump / HPROF 及各版本（1.0 / 1.0.1 / 1.0.2 / 1.0.3，4/8 字节 ID，JDK 1.4+ 各版本）
- 后缀可省略；gzip /zip 压缩包自动解压；也可直接给目录（挑其中最大的 dump）
- 解析完在窗口中打印全部内容，最后汇总各种敏感信息
- 同时在当前目录生成 `<文件名>_report.txt`（UTF-8 带 BOM，记事本直接打开）
- 同时导出全部字符串 `<文件名>_strings.txt`（UTF-8，每行一条，可直接 grep）
