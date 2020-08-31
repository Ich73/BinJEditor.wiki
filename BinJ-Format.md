## Basic Structure

A `.binJ` file contains mutliple texts stored in binary and is constructed as follows.

||
|---|
|`<prefix>`|
|`<pointer>`|
|`<text>[SEP]`|
|`<text>[SEP]`|
|...|

#### `<prefix>`
This block probably contains information about the size of the data, but I haven't checked this since it is not needed to change it in order to change the texts. I just checked that this block is necessary. If you do know what this part is for, please let me know by creating an [Issue](https://github.com/Ich73/BinJEditor/issues).

#### `<pointer>`
This block contains pointers that hold the address of the texts. Each pointer is constructed out of four bytes in little endian encoding. 
   
_Example_:  
`<pointer> = 2A 00 00 00 58 1F 00 00`  
The pointer consists of eight bytes so there are two pointers: `2A 00 00 00` and `58 1F 00 00`.  
Converting little endian to big endian (the 'normal way'): `00 00 00 2A` and `00 00 1F 58`.  
Removing leading zeros: `2A` and `1F 58`.  
This gives the addresses of the two texts: `0x2a` and `0x1f58`.

#### `<text>`
The text can be encoded in any possible encoding: `ASCII`, `UTF-8` etc. But most games probably use another, not standardized, encoding. This is the reason why BinJ Editor uses custom decoding tables. More on them can be found in [Decoding Tables](https://github.com/Ich73/BinJEditor/wiki/Decoding-Tables).

#### `[SEP]`
This is the separator token used to tell individual texts appart. It can be one or multiple bytes long. You most likely want to use `E3 1B`.


## Notes for Parsers
This section contains some things you should know when writing your own `.binJ` parser.
  * The pointer holds the address of the first byte from the text it points to.
  * There may be multiple pointers holding the same address.
  * There may be `[SEP]` tokens that do not correspond to a pointer, i.e. a text may contain a `[SEP]` token. This is most likely the case when the `.binJ` file includes comments from the developers.
  * A pointer may be one byte off. (I don't know why. It just was the case once.)
  * The `<pointer>` block may contain the `[SEP]` token, i.e. a `[SEP]` token does not automatically show the beginning of a text.
