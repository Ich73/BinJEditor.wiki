## General
BinJ Editor can handle six different types of files:
  * `.binJ` and `.e`: These files contain multiple texts and can be directly read by the 3DS games.
  * `.savJ` and `.savE`: These are project files used by BinJ Editor. They contain the original texts, the edited texts, the decoding table that is needed to understand the binary data and additional information about the original file.
  * `.patJ` and `.patE`: These files contina only information about the edited texts and can be used to share translations without distributing the original data.

## Menubar
![Menubar](https://user-images.githubusercontent.com/44297391/91468747-b5221380-e892-11ea-9f4a-e6f2b3d5bb61.png)

**File**
  * `Open...`: Open a `.savJ` or `.savE` project file.
  * `Save` and `Save As...`: Save the current project to a `.savJ` or `.savE` file.
  * `Close`: Close the current file.
  * `Import...`: Read the data from a `.binJ` or `.e` file.
  * `Export...`: Save the current project to a `.binJ` or `.e` file. This saves the edited texts where given, the original texts otherwise.
  * `Apply Patch...`: Use the data from a `.patJ` or `.binJ` resp. `.patE` or `.e` file to override the current edited texts.
  * `Create Patch...`: Save the current edited texts to a `.patJ` or `.patE` file. This file does not contain any of the original data.

**Edit**
  * `Decoding Table`: Change the decoding table to use for interpreting the binary data. More information about [Decoding Tables](https://github.com/Ich73/BinJEditor/wiki/Decoding-Tables).
  * `Go to Line...`: Opens a dialog where you can enter a line number to switch to.

**View**
  * `Hide Empty Texts`: Some `.binJ` and `.e` files contain texts with no data. This option can be used to show/hide them.
  * `Scale Rows to Contents`: When enabled the height of all rows is automatically set to fit the content.
  * `Alternating Colors`: When enabled every other row is colored differently.
  * `Expert Mode`: When enabled two columns for original bytes and edited bytes are shown, when disabled only original and edited text are shown.

**Tools**
  * `Send via FTP...`: You can use [Luma](https://github.com/LumaTeam/Luma3DS) to patch any 3DS game without the need of installing a patched `.cia` file. This option opens a dialog to directly send the current file to the 3DS using FTP. More information about this option can be found [below](#ftp-client).
  * `Search in Files...`: This option opens a dialog to search all files in a given directory for a specified text. More information about this option can be found [below](#search-dialog).

**Settings**
  * `Language`: This lets you change the language of the program.
  * `Separator Token...`: Change the separator token used for reading `.binJ` and `.e` files. More information can be found in [BinJ Format](https://github.com/Ich73/BinJEditor/wiki/BinJ-Format) and [E Format](https://github.com/Ich73/BinJEditor/wiki/E-Format).

**Help**
  * `About BinJ Editor...`: Shows an about dialog containing the link to this repository.
  * `Check for Updates...`: Checks this repository for new releases of the software.

## Editing
![Editing](https://user-images.githubusercontent.com/44297391/115964655-cf95b500-a525-11eb-9cb1-2927d1f42cd8.png)

You can edit the translation by entering either text into the last column or, if expert mode is enabled, byte values into the second to last column.  
You can copy texts by using `Ctrl+C`, paste texts by using `Ctrl+V`, cut texts by using `Ctrl+X` and clear cells by using `Delete`. You can even copy and paste multiple rows of text at the same time and copy text to or from spreadsheets.  
If you double click any original bytes or original text cell where no translation is given the original is copied.  
The rows of the table can be sorted by column by clicking the column headers. Sorting bytes is helpful to sort texts by length.  
The data can be filtered by entering text into the `Filter` text field which supports wildcard matching using `*`.  
You can move to the next non-translated row by holding `Shift` and pressing `Enter`.  
  
> [!NOTE]
> You may notice things like `[LF]` or `[#0B]` in the text. Those are special values used to include special symbols or variables like the player's name in texts. `[LF]` is used to start a new line of text. It is recommended to always include the same special characters in the translation as found in the original texts. More information on Special Symbols can be found in [Decoding Tables](https://github.com/Ich73/BinJEditor/wiki/Decoding-Tables#special-symbols).


## FTP Client
![FTP Client](https://user-images.githubusercontent.com/44297391/115964638-ba208b00-a525-11eb-9d57-8f21612a3722.png)

You can use [Luma](https://github.com/LumaTeam/Luma3DS) to patch any 3DS game without the need of installing a patched `.cia` file. This option opens a dialog to directly send the current file to the 3DS using FTP. For this to work your 3DS needs a FTP Server application, for example [FTPD](https://github.com/mtheall/ftpd), and your 3DS and your PC need to be connected to the same network.  
  
You have to specify the following settings:
  * `3DS IP`: The local IP address of your 3DS. FTPD displays it on the top screen (e.g. [**192.168.1.1**]:5000).
  * `Port`: The port the FTP Server is listening. FTPD displays it on the top screen (e.g. [192.168.1.1]:**5000**).
  * `User`: The registered username. In FTPD you can configure this in the settings by opening the Menu (Y) and selecting Settings. (This can be left blank to connect unauthorized.)
  * `Password`: The registered password. This value can be configured the same way as the username can. (This can be left blank to connect unauthorized.)
  * `Title ID`: The ID of the game you want to patch.
  * `Directory`: The directory where the file you want to send is located inside the RomFS folder. It is automatically chosen depending on the filename and extension of the current file.
  * `Filename`: The name the file should be given after sending. This defaults to the name of your current file.

After that you simply click the `Send` button and the file will be transmitted.


## Search Dialog
![Search Dialog](https://user-images.githubusercontent.com/44297391/115964649-c86ea700-a525-11eb-9a02-eeca061cb549.png)

This option opens a dialog to search all files in a given directory for a specified text. It can search all files listed [above](#general).  
  
You have to specify the following settings:
  * `Search for`: The string you want to search for. If you enable `Regex` you can enter a Regular Expression which by default is case-sensitive, if you disable that option you can enter a case-insensitive search string with wildcard matching using `*`.
  * `Directory`: The directory (including sub-directories) you want to search. By clicking `...` you can choose a directory using a file dialog.
  * `Filter`: An additional filter for file names that supports wildcard matching using `*`.
  * `Files`: The file types you want to search.
  * `Table`: The decoding table to use when reading the files. Note that when searching save files the decoding table stored in the save is being ignored. More information about [Decoding Tables](https://github.com/Ich73/BinJEditor/wiki/Decoding-Tables).

After that you simply click the `Search` button to start the search. You can click `Cancel` anytime to stop the search.  
You can then jump to a search result by double clicking it which will open the file and go to the given line.
