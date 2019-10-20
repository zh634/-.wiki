##
java io中的流实际上就分为两类
字节流 字符流

节点流：可以从或向一个特定的地方（节点）读写数据。如FileReader.

文 件 FileInputStream FileOutputStrean FileReader FileWriter 文件进行处理的节点流。

处理流：是对一个已存在的流的连接和封装，##通过所封装的流的功能调用实现数据读写。##如BufferedReader.处理流的构造方法总是要带一个其他的

流对象做参数。一个流对象经过其他流的多次包装，称为流的链接。

BufferedInputStrean BufferedOutputStream BufferedReader BufferedWriter-

#写入文件
Fileoutputstream

## FileOutputStream（），每次程序运行后会产生一个新的文件，如果这个新的文件在相同目录下已经有同名文件存在，则覆盖掉该文件，只显示本次执

行的结果。

## 使用FileWriter（）时，每次程序运行后如果产生的文件在相同目录下有同名文件存在，则在原来文件内容后面续写，而不是覆盖。

FileReader是用来读取字符文件的便捷类。此类的构造方法假定默认字符编码和默认字节缓冲区大小都是适当的。要自己指定这些值

## 将内容从文件中输出
Fileinputstream  printstream 


InputStreamReader  一个字节流中的字节解码成字符
OutputStreamWrite  一个字符流中的字节解码成字节流

 BufferedReader br = new BufferedReader(new FileReader(new File("e:/log.txt")))

#获取路径
 File file = context.getFilesDir();

 filename = file.getAbsolutePath() + File.separator + filename;

通常在IO的继承树中，继承自Filter开头的流或者转化流都是处理流，其他的都是节点流

PrintWriter PrintStream在输出字符，将字符转换为字节时采用的是系统默认的编码格式，这样当数据传输另一个平台，而另一个平台使用另外一个编码格式解码时

就会出现问题，存在不可控


getCacheDir() ----> /data/data/package name/cache/
2、getFilesDir() ----> /data/data/package name/files/
3、getExternalCacheDir() ----> 外部存储路径/Android/data/package name/cache/
4、getExternalFilesDir() ----> 外部存储路径/Android/data/package name/files/
5、getExternalStorageDirectory() ----> 非scared路径的外部存储路径