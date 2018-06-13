Welcome to the python-csv-handler-pyqt5 wiki!

    说实话，GitHub的wiki功能真的很不好用。排版功能差，导入的代码换行，缩进格式无法保留。
也不知道撤销操作如何完成。让人头疼，还是换用其他技术博客网站了。

    这个工具软件，是通过python实现，用来读取，解析特定内容格式的csv文件。将读取的行，列写入csv文件。
为了方便阅读，会在写入的csv文件里面额外添加小标题。

    程序逻辑很简单，使用python提供的csv reader逐行读取csv文件。使用pyqt5实现GUI部分。需要注意的是，
如果没有qt基础，使用pyqt5时很容易遇到问题。例如：在显示弹出窗口的时候，会使用object.show()（或者
object.exec()）。而这个object类型，需要注意，可以是QDialog，也可以是QMainWindow。在没有弄清楚
正确的使用方法前，很多人跟我之前一样，盲目，错误地参考了网上的示例代码，使用了self.show()。

    文章分为三个部分：

### csv file reading and parsing
### result dialog GUI
### process data GUI

# csv file reading and parsing
python csv reader在读取csv文件时，读取的每一行都是一个List。而这个List中的每一个元素都被视作string。
我们不能通过读取文本文件的行结束符"\r\n"（Windows系统）或者"\n"（Linux系统）来确定一行读取完毕。
但我们可以通过len(ListA)确定一行读取的列数。

下面简要列举一下代码中要注意的点：

（1）如果使用到全局的string list，记得在填充元素之前，进行清空操作。
（2）可以根据文件里面的特定信息（如第一行内容）判断文件内容格式是否正常。
在使用特定的行，列内容进行判断的时候，需要确保该行，列是存在的，因为读入
的文件，也可能是错误的。记得添加错误处理(error handling）。示例如下：

 
 由于实在不习惯文本排版工具（如配备的Markdown），更多文档信息，请参考CSDN博客：
https://blog.csdn.net/happy08god/article/details/80620243



