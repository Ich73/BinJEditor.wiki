## Basic Structure

_Special thanks to [Frank Colmines](https://github.com/Colmines92) for figuring this out._

An `.e` file contains mutliple text and code segments stored as a gzip compressed binary file. The uncompressed contents are as follows.

||
|---|
|`<magic_number>`|
|`<header>`|
|`<script>`|
|`<script>`|
|...|

#### `<magic_number>`
Four fixed bytes defining the file format: `53 43 52 00`.

#### `<header>`
This 4x1024 byte block contains pointers that hold the addresses of some scripts. Each pointer is constructed out of four bytes in little endian encoding. Pointers with the value of `0xFFFFFFFF` do not point towards a script. All other values point to the first byte of a script where a pointer of `0x00` shows the first byte after the `<header>` meaning the absolute pointer value is always `<address> + 4 + 4*1024`.
   
_Example_:  
`<header> = D0 0D 00 00  FF FF FF FF ...`  
Split the header into 4 byte blocks: `D0 0D 00 00`, `FF FF FF FF` etc.  
The second pointer can be ignored since its value is `0xFFFFFFFF`.  
Converting little endian to big endian (the 'normal way'): `00 00 0D D0` etc.  
This gives the address for the first pointer: `0xdd0` or absolute `0x1dd4`.

#### `<script>`
Each script consists of three parts.
||||
|---|---|---|
| `<type>` | `<length>` | `<code>` |

The `<type>` of a script defines how the `<code>` needs to be interpreted. More on that below.  
The `<length>` of a script is the total amount of bytes the whole script takes (`<type>` + `<length>` + `<code>`).  
The `<code>` of a script depends on its `<type>`.  
  
**Text Scripts**  
Any script with a `<type>` of `0x43`, `0x44`, `0x59`, `0x5A`, `0x84` or `0x85` is a text script.  
The `<code>` of a text script is structured as follows.
||||
|---|---|---|
| `<text>` | `[SEP]` | `<ZeroPadding>` |

The `<text>` is encoded in binary using a not standardized encoding. More on those encoding tables can be found in [Decoding Tables](https://github.com/Ich73/BinJEditor/wiki/Decoding-Tables).  
The separator token `[SEP]` is used to define the end of a text. It can be one or multiple bytes long. You most likely want to use `E3 1B`.  
The `<ZeroPadding>` are null bytes (`00`) added to make the length of the code divisible by four.  
For empty texts no separator token and no zero padding is added.

**Code Scripts**  
Any script with a `<type>` of `0x0409`, `0x040A`, `0x040C` or `0x040E` is a text script.  
The `<code>` of a text script is structured as follows.
|||
|---|---|
| `<pointer>` | `<data>` |

The `<pointer>` is a pointer to another script and works the same way as the pointers in the [`<header>`](#header).  
The `<data>` is arbitrary binary code data.


## Notes for Parsers
This section contains some things you should know when writing your own `.e` parser.
  * There may be multiple pointers holding the same address.
  * Some texts may not be terminated with the `[SEP]` token and `<ZeroPadding>`.
  * Some texts may contain the `[SEP]` token more than once.


## Algorithm Example

_Example by [Frank Colmines](https://github.com/Colmines92)._

#### Loading .e Files
```
1.   Load the file into memory.

2.   Check the magic number (first 4 bytes) to know if the file is compressed or not.
     compressedHeader = { 0x1F, 0x8B, 0x08, 0x00 };
     uncompressedHeader = { 0x53, 0x43, 0x52, 0x00 };

3.   If the file is compressed, decompress it into memory. (It is gzip compressed.)

4.   Check if the magic number is equal to the uncompressedHeader, else it is not a valid file and processing can be stopped.

5.   Read the header (next `0x1000` bytes).
     They are an Int32 array of pointers to scripts.
     Iterate through each item and add them to an Int32 array.
     They will be used later when saving the output file.

6.   The next part is the body of the file.
     The hole body has the same basic structure: Int32 offset, Int32 codeLength, byte[codeLength] code.
     So we can define some sort of struct as follows:
     
     Script {
         Int32 scriptType
         Int32 codeLength
         byte[] code
         Int32 originalOffset // used for saving the file later
         Int32 newOffset // used when saving the file later
     }
     
     Iterate over the body until EOF and create a new Script:
     
     {
         newScript.originalOffset = current reader position - 0x1004 (subtract length of header + magic number)
         newScript.scriptType = ReadInt32
         newScript.codeLength = ReadInt32 - 0x08 (subtract length of script type + code length)
         newScript.code = ReadBytes(newScript.codeLength)
     }
     
     Now, that all the script data is filled, add it to the array.

Note:
     Scripts with scriptType equal to 0x43, 0x44, 0x59, 0x5A, 0x84 and 0x85 are text scripts.
     We can add its code to e.g. a list. We will need to process it with a decoding table to display
     the bytes as actual readable text. 0xE31B is the separator token, so when this token is reached
     we don't process the 0xE31B nor the bytes that could lie beyond (usually zeros). When we edit
     them we should always have in mind that codeLength must be multiple of 4, so if it is not, we
     just add zeros to the end of the byte[]. We don't have to update the Int32 codeLength, as we
     will calculate the byte[] code length when saving the file later.
```

#### Saving .e Files
```
1.   Write the uncompressedHeader = { 0x53, 0x43, 0x52, 0x00 } to the output stream.

2.   Create an Int32 counter variable (posiiton) with initial value 0.
     Iterate through the array from step 6 above and update it's content's new offsets as follows:
     
     scripts[i].newOffset = position
     position += scripts[i].codeLength + 0x08 (the 8 we subtracted at step 6 above)
     
     In this step nothing will be written to the output.

3.   Update the header pointers.
     Iterate through the Int32 array created at step 5 above.
     
     If
         stored pointer is -1 (0xFFFFFFFF) we write -1 (0xFFFFFFFF) to the output and process the next pointer.
     Else
         iterate through the scripts array.
         If the stored pointer is equal to the originalOffset of a script in the array,
         this means that was the script it was originally pointing to, so we write the scripts
         newOffset the the output.

4.   Adjust the scripts' code pointers.
     Iterate through the scripts array.
     
     If scriptType is equal to 0x0409, 0x040A, 0x040C or 0x040E,
     the first four bytes of the code as an Int32 are a pointer to another script.
     Iterate again through the scripts array to see if there is a script whose originalOffset is
     equal to the offset referenced by the above script.
     If it exists, change the first four bytes of above script to the newOffset of found script.
     To do so, convert the In32 newOffset to an array of bytes and replace the first four bytes.

5.   Now that every pointer is corrected, start saving the file.
     Iterate through the scripts array and for each iteration:
     
     Write In32 scriptType to the output.
     Write Int32 codeLength + 0x08 to the output.
     Write byte[] code to the output.

6.   Compress the output stream with gzip.

7.   Save the output stream to a file.
```
