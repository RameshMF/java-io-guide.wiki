Java DataInputStream class allows an application to read primitive data from the input stream in a machine-independent way. Java application generally uses the data output stream to write data that can later be read by a data input stream.

## DataInputStream Constructor
* _DataInputStream(InputStream in)_ - Creates a DataInputStream that uses the specified underlying InputStream.

## DataInputStream Methods
* _int 	read(byte[] b)_ - Reads some number of bytes from the contained input stream and stores them into the buffer array b.
* _int 	read(byte[] b, int off, int len)_ - Reads up to len bytes of data from the contained input stream into an array of bytes.
* _boolean 	readBoolean()_ - See the general contract of the readBoolean method of DataInput.
* _byte 	readByte()_ - See the general contract of the readByte method of DataInput.
* _char 	readChar()_ - See the general contract of the readChar method of DataInput.
* _double 	readDouble()_ - See the general contract of the readDouble method of DataInput.
* _float 	readFloat()_ - See the general contract of the readFloat method of DataInput.
* _void 	readFully(byte[] b)_ - See the general contract of the readFully method of DataInput.
* _void 	readFully(byte[] b, int off, int len)_ - See the general contract of the readFully method of DataInput.
* _int 	readInt()_ - See the general contract of the readInt method of DataInput.
* _long 	readLong()_ - See the general contract of the readLong method of DataInput.
* _short 	readShort()_ - See the general contract of the readShort method of DataInput.
* _int 	readUnsignedByte()_ - See the general contract of the readUnsignedByte method of DataInput.
* _int 	readUnsignedShort()_ - See the general contract of the readUnsignedShort method of DataInput.
* _String 	readUTF()_ - See the general contract of the readUTF method of DataInput.
* _static String 	readUTF(DataInput in)_ - Reads from the stream in a representation of a Unicode character string encoded in modified UTF-8 format; this string of characters is then returned as a String.
* _int 	skipBytes(int n)_ - See the general contract of the skipBytes method of DataInput.

## DataInputStream Example
A program to read each primitive char type from file _sample.txt_.
```java
import java.io.DataInputStream;

import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;

public class DataInputStreamExample {
	public static void main(String[] args) {
		try(InputStream input = new FileInputStream("sample.txt");  
	    DataInputStream inst = new DataInputStream(input);){  
	    int count = input.available(); 
	    
	    byte[] ary = new byte[count];  
	    inst.read(ary);  
	    for (byte bt : ary) {  
	      char k = (char) bt;  
	      System.out.print(k+"-");  
	    }  
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
```
Output:
```
T-h-e-r-e- -i-s- -s-o-m-e- -c-o-n-t-e-n-t- -i-n- -f-i-l-e- -
-n-e-w-l-i-n-e- -a-d-d-e-d- -t-o- -e-x-i-s-t-i-n-g- -f-i-l-e-
-
```
## Reference
[DataInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/DataInputStream.html)