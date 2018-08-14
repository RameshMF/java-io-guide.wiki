Java BufferedInputStream class is used to read information from stream. It internally uses buffer mechanism to make the performance fast.

The important points about BufferedInputStream are:

* When the bytes from the stream are skipped or read, the internal buffer automatically refilled from the contained input stream, many bytes at a time.
* When a BufferedInputStream is created, an internal buffer array is created.

## BufferedInputStream class Constructors
* _BufferedInputStream(InputStream in)_ - Creates a BufferedInputStream and saves its argument, the input stream in, for later use.
* _BufferedInputStream(InputStream in, int size)_ - Creates a BufferedInputStream with the specified buffer size, and saves its argument, the input stream in, for later use.

## BufferedInputStream class Methods 
* _int 	available()_ - Returns an estimate of the number of bytes that can be read (or skipped over) from this input stream without blocking by the next invocation of a method for this input stream.
* _void 	close()_ - Closes this input stream and releases any system resources associated with the stream.
* _void 	mark(int readlimit)_ - See the general contract of the mark method of InputStream.
* _boolean 	markSupported()_ - Tests if this input stream supports the mark and reset methods.
* _int 	read()_ - See the general contract of the read method of InputStream.
* _int 	read(byte[] b, int off, int len)_ - Reads bytes from this byte-input stream into the specified byte array, starting at the given offset.
* _void 	reset()_ - See the general contract of the reset method of InputStream.
* _long 	skip(long n)_ - See the general contract of the skip method of InputStream.

## BufferedInputStream class Example

This program is to read file "sample.txt" and print output to console.

The "sample.txt" file contains the below text in it.

Note : This program uses try-with-resources. It requires JDK 7 or later.
```
This is the text content
```
```java
import java.io.BufferedInputStream;
import java.io.FileInputStream;
import java.io.IOException;

/**
 * The class demonstrate the usage of BufferedInputStream class methods.
 * @author javaguides.net
 *
 */

public class BufferedInputStreamExample {
	public static void main(String[] args) {
		try( FileInputStream fin=new FileInputStream("sample.txt");    
			    BufferedInputStream bin=new BufferedInputStream(fin); ){
			int i;    
		    while((i=bin.read())!=-1){    
		     System.out.print((char)i);    
		    }    
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
```
Output:
```
This is the text content
``` 

## Reference
[BufferedInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/BufferedInputStream.html)