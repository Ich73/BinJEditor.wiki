## Introduction

Decoding tables are used to decode the binary data of a `.binJ` file.  
  
BinJ Editor comes with two decoding tables:
  * [`DQM2-00040000000cf500.txt`](https://github.com/Ich73/BinJEditor/blob/master/Table/DQM2-00040000000cf500.txt) for _Dragon Quest Monsters 2: Cobi and Tara's Marvelous Mysterious Key_
  * [`DQMT-0004000000074600.txt`](https://github.com/Ich73/BinJEditor/blob/master/Table/DQMT-0004000000074600.txt) for _Dragon Quest Monsters: Terry's Wonderland 3D_
  
If you find any mistakes in those tables or want to add a table for another game, let me know by creating an [Issue](https://github.com/Ich73/BinJEditor/issues) or [Pull Request](https://github.com/Ich73/BinJEditor/pulls).


## Basic Structure
A decoding table is a simple `.txt` text file. Every line defines how to convert a binary value to a unicode character or is a comment. The different types are shown in the following table.

| Format | Description | Examples |
| --- | --- | --- |
| `<bytes>;<char>` | Decode every `<bytes>` with the character `<char>`. <br> The bytes are given as a hex value. | `0D;A`<br>`46;È`<br>`E01B;ジ`<br>`E11F;⇒` |
| `<bytes>;(<char>)` | Only use this conversion when _reading_ bytes to text, not the other way around. <br> This should be used for duplicate encodings of the same character. | `DE;(1)`<br>`E04E;(=)` |
| `<bytes>;[<name>]` | The character is a special symbol. <br> The text can be any arbitrary name for the character. | `E315;[LF]`<br>`E20D;[SlimeSymbol]`<br>`E308;[#08]` |
| `#<comment>` | The line is a comment and is not processed by the parser. | `# a-z` |
| ` ` | Blank lines are possible as well. | ` ` | 
