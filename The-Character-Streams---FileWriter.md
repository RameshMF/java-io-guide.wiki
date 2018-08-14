FileWriter creates a _Writer_ that you can use to write to a file.
FileWriter is convenience class for writing character files. The constructors of this class assume that the default character encoding and the default byte-buffer size are acceptable. To specify these values yourself, construct an _OutputStreamWriter on a FileOutputStream_. 

FileWriter is meant for writing streams of characters. For writing streams of raw bytes, consider using a FileOutputStream.



