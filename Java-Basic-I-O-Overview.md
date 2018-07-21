Java I/O Guide focuses on I/O Streams, a powerful concept that greatly simplifies I/O operations. This guide also looks at serialization, which lets a program write whole objects out to streams and read them back again. Then the lesson looks at file I/O and file system operations, including random access files.

Most of the classes covered in the I/O Streams section are in the java.io package. Most of the classes covered in the File I/O section are in the java.nio.file package.

## I/O Streams
1. Byte Streams
1. Character Streams
1. Buffered Streams
1. Data Streams
1. Object Streams

I/O Streams
An I/O Stream represents an input source or an output destination. A stream can represent many different kinds of sources and destinations, including disk files, devices, other programs, and memory arrays.

Streams support many different kinds of data, including simple bytes, primitive data types, localized characters, and objects. Some streams simply pass on data; others manipulate and transform the data in useful ways.

No matter how they work internally, all streams present the same simple model to programs that use them: A stream is a sequence of data. A program uses an input stream to read data from a source, one item at a time:

Reading information into a program.
Reading information into a program.

A program uses an output stream to write data to a destination, one item at time:

Writing information from a program.
Writing information from a program.

### OutputStream
Java application uses an output stream to write data to a destination, it may be a file, an array, peripheral device or socket.

### InputStream
Java application uses an input stream to read data from a source, it may be a file, an array, peripheral device or socket.

## Java IO Purposes and Features
Java IO contains many subclasses of the InputStream, OutputStream, Reader and Writer classes. The reason is, that all of these subclasses are addressing various different purposes. That is why there are so many different classes. The purposes addressed are summarized below:

* File Access
* Network Access
* Internal Memory Buffer Access
* Inter-Thread Communication (Pipes)
* Buffering
* Filtering
* Parsing
* Reading and Writing Text (Readers / Writers)
* Reading and Writing Primitive Data (long, int etc.)
* Reading and Writing Objects

## Java IO Class Overview Table
diagram here

## OutputStream Hierarchy
diagram

InputStream Hierarchy
diagram

<table width="100%" cellspacing="0" cellpadding="5" style="border: 1px solid #aaaaaa;">
    <tbody><tr><td class="borderRightCell">&nbsp;</td>
        <td class="borderRightCell" colspan="2">Byte Based</td>
        <td colspan="2">Character Based</td>
    </tr>
    <tr><td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomRightCell">Input</td>
        <td class="borderBottomRightCell">Output</td>
        <td class="borderBottomRightCell">Input</td>
        <td class="borderBottomCell">Output</td>
    </tr>
    <tr><td class="borderBottomRightCell">Basic</td>
        <td class="borderBottomRightCell">InputStream</td>
        <td class="borderBottomRightCell">OutputStream</td>
        <td class="borderBottomRightCell">Reader<br>InputStreamReader</td>
        <td class="borderBottomCell">Writer<br>OutputStreamWriter</td>
    </tr>
    <tr><td class="borderBottomRightCell">Arrays</td>
        <td class="borderBottomRightCell">ByteArrayInputStream</td>
        <td class="borderBottomRightCell">ByteArrayOutputStream</td>
        <td class="borderBottomRightCell">CharArrayReader</td>
        <td class="borderBottomCell">CharArrayWriter</td>
    </tr>
    <tr><td class="borderBottomRightCell">Files</td>
        <td class="borderBottomRightCell">FileInputStream<br>RandomAccessFile</td>
        <td class="borderBottomRightCell">FileOutputStream<br>RandomAccessFile</td>
        <td class="borderBottomRightCell">FileReader</td>
        <td class="borderBottomCell">FileWriter</td>
    </tr>
    <tr><td class="borderBottomRightCell">Pipes</td>
        <td class="borderBottomRightCell">PipedInputStream</td>
        <td class="borderBottomRightCell">PipedOutputStream</td>
        <td class="borderBottomRightCell">PipedReader</td>
        <td class="borderBottomCell">PipedWriter</td>
    </tr>
    <tr><td class="borderBottomRightCell">Buffering</td>
        <td class="borderBottomRightCell">BufferedInputStream</td>
        <td class="borderBottomRightCell">BufferedOutputStream</td>
        <td class="borderBottomRightCell">BufferedReader</td>
        <td class="borderBottomCell">BufferedWriter</td>
    </tr>
    <tr><td class="borderBottomRightCell">Filtering</td>
        <td class="borderBottomRightCell">FilterInputStream</td>
        <td class="borderBottomRightCell">FilterOutputStream</td>
        <td class="borderBottomRightCell">FilterReader</td>
        <td class="borderBottomCell">FilterWriter</td>
    </tr>
    <tr><td class="borderBottomRightCell">Parsing</td>
        <td class="borderBottomRightCell">PushbackInputStream<br>StreamTokenizer</td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomRightCell">PushbackReader<br>LineNumberReader</td>
        <td class="borderBottomCell">&nbsp;</td>
    </tr>
    <tr><td class="borderBottomRightCell">Strings</td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomRightCell">StringReader</td>
        <td class="borderBottomCell">StringWriter</td>
    </tr>
    <tr><td class="borderBottomRightCell">Data</td>
        <td class="borderBottomRightCell">DataInputStream</td>
        <td class="borderBottomRightCell">DataOutputStream</td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomCell"><br></td>
    </tr>
    <tr><td class="borderBottomRightCell">Data - Formatted</td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomRightCell">PrintStream</td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomCell">PrintWriter</td>
    </tr>
    <tr><td class="borderBottomRightCell">Objects</td>
        <td class="borderBottomRightCell">ObjectInputStream</td>
        <td class="borderBottomRightCell">ObjectOutputStream</td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomCell">&nbsp;</td>
    </tr>
    <tr><td class="borderBottomRightCell">Utilities</td>
        <td class="borderBottomRightCell">SequenceInputStream<br></td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomRightCell">&nbsp;</td>
        <td class="borderBottomCell">&nbsp;</td>
    </tr>
</tbody></table>