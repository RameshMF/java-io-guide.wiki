ByteArrayOutputStream is an implementation of an output stream that uses a byte array as the destination. 
## ByteArrayOutputStream Constructors
* _ByteArrayOutputStream()_ - Creates a new byte array output stream.
* _ByteArrayOutputStream(int size)_ - Creates a new byte array output stream, with a buffer capacity of the specified size, in bytes.

In the first form of constructor , a buffer of 32 bytes is created. In the second, a buffer is created with a size equal to that specified by numBytes. 

The buffer automatically grows as data is written to it. The data can be retrieved using _toByteArray(_) and _toString()_.

Closing a _ByteArrayOutputStream_ has no effect. The methods in this class can be called after the stream has been closed without generating an _IOException_.

## ByteArrayOutputStream Methods
* _void 	close()_ - Closing a ByteArrayOutputStream has no effect.
* _void 	reset()_ - Resets the count field of this byte array output stream to zero, so that all currently accumulated output in the output stream is discarded.
* _int 	size()_ - Returns the current size of the buffer.
* _byte[] 	toByteArray()_ - Creates a newly allocated byte array.
* _String 	toString()_ - Converts the buffer's contents into a string decoding bytes using the platform's default character set.
* _String 	toString(String charsetName)_ - Converts the buffer's contents into a string by decoding the bytes using the named charset.
* _void 	write(byte[] b, int off, int len)_ - Writes len bytes from the specified byte array starting at offset off to this byte array output stream.
* _void 	write(int b)_ - Writes the specified byte to this byte array output stream.
* _void 	writeTo(OutputStream out)_ - Writes the complete contents of this byte array output stream to the specified output stream argument, as if by calling the output stream's write method using out.write(buf, 0, count).

## ByteArrayOutputStream Example
Let's write an example to demonstrate usage of ByteArrayOutputStream class.This program uses try-with-resources. It requires JDK 7 or later.

```java
import java.io.*;
class ByteArrayOutputStreamDemo {
    public static void main(String args[]) {
        ByteArrayOutputStream f = new ByteArrayOutputStream();
        String s = "This should end up in the array";
        byte buf[] = s.getBytes();
        try {
            f.write(buf);
        } catch (IOException e) {
            System.out.println("Error Writing to Buffer");
            return;
        }
        System.out.println("Buffer as a string");
        System.out.println(f.toString());
        System.out.println("Into array");
        byte b[] = f.toByteArray();
        for (int i = 0; i < b.length; i++) System.out.print((char) b[i]);
        System.out.println("\nTo an OutputStream()");
        // Use try-with-resources to manage the file stream.
        try (FileOutputStream f2 = new FileOutputStream("test.txt")) {
            f.writeTo(f2);
        } catch (IOException e) {
            System.out.println("I/O Error: " + e);
            return;
        }

        System.out.println("Doing a reset");
        f.reset();
        for (int i = 0; i\ < 3; i++) f.write('X');
        System.out.println(f.toString());
    }
}
```
When you run the program, you will create the following output. Notice how after the call to reset( ), the three X’s end up at the beginning.
```
Buffer as a string
This should end up in the array
Into array
This should end up in the array
To an OutputStream()
Doing a reset
XXX
```
## Reference
[ByteArrayOutputStream Javadoc 8](https://docs.oracle.com/javase/8/docs/api/java/io/ByteArrayOutputStream.html)