Welcome to the python-csv-handler-pyqt5 wiki!

    这个工具软件，是通过python实现，用来读取，解析特定内容格式的csv文件。将读取的行，列写入csv文件。
为了方便阅读，会在写入的csv文件里面额外添加小标题。

    程序逻辑很简单，使用python提供的csv reader逐行读取csv文件。使用pyqt5实现GUI部分。需要注意的是，
如果没有qt基础，使用pyqt5时很容易遇到问题。例如：在显示弹出窗口的时候，会使用object.show()（或者
object.exec()）。而这个object类型，需要注意，可以是QDialog，也可以是QMainWindow。在没有弄清楚
正确的使用方法前，很多人跟我之前一样，盲目，错误地参考了网上的示例代码，使用了self.show()。

    文章分为三个部分：

### csv file reading, parsing
### result dialog GUI
### process data GUI

# csv file reading, parsing


