Reads text from a character-input stream, buffering characters so as to provide for the efficient reading of characters, arrays, and lines. 

_BufferedInputStream_ class is used to read buffered byte stream that is raw byte. _BufferedReader_ class is used to read character stream.

In general, each read request made of a Reader causes a corresponding read request to be made of the underlying character or byte stream. It is therefore advisable to wrap a BufferedReader around any Reader whose _read()_ operations may be costly, such as FileReaders and InputStreamReaders. For example, 
```java
 BufferedReader in = new BufferedReader(new FileReader("foo.in"));
```
## BufferedReader class Constructors
* _BufferedReader(Reader in)_ - Creates a buffering character-input stream that uses a default-sized input buffer.
* _BufferedReader(Reader in, int sz)_ - Creates a buffering character-input stream that uses an input buffer of the specified size.

## BufferedReader class Methods
* _void 	close()_ - Closes the stream and releases any system resources associated with it.
* _Stream<String> 	lines()_ - Returns a Stream, the elements of which are lines read from this BufferedReader.
* _void 	mark(int readAheadLimit)_ - Marks the present position in the stream.
* _boolean 	markSupported()_ - Tells whether this stream supports the mark() operation, which it does.
* _int 	read()_ - Reads a single character.
* _int 	read(char[] cbuf, int off, int len)_ - Reads characters into a portion of an array.
* _String 	readLine()_ - Reads a line of text.
* _boolean 	ready()_ - Tells whether this stream is ready to be read.
* _void 	reset()_ - Resets the stream to the most recent mark.
* _long 	skip(long n)_ - Skips characters.
## BufferedReader class Example
This program reads a text file named "sample.txt" and print output to console.
The "sample.txt" contains below text in it.
```
This is the text content
```
```java
import java.io.BufferedReader;

import java.io.FileReader;
import java.io.IOException;

/**
 * The class demonstrate the usage of BufferedReader class methods.
 * @author javaguides.net
 *
 */
public class BufferedReaderExample {
	public static void main(String[] args) {
		try (FileReader fr = new FileReader("sample.txt");
				BufferedReader br = new BufferedReader(fr);) {
			String sCurrentLine;

			while ((sCurrentLine = br.readLine()) != null) {
				System.out.println(sCurrentLine);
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
[BufferedReader Javadoc 8](https://docs.oracle.com/javase/8/docs/api/java/io/BufferedReader.html)