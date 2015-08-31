Below is an example of an import package.
```
dulwa
├── dulwa-001-001b.jpg
├── dulwa_PB.csv
├── dulwa_RTF.rtf
```
If you don't have a folder, you can upload files directly.
The import system will try to find a bamboo name from the given files.

Notice that the folder name should be exactly the same as bamboo name.
Image file type should be standard JPEG and file extension should be .jpg
Image filename should consist of bamboo name, volume number and page number.
For example, `dulwa-001-001b.jpg` is a good one with correct naming.

Page break file should be valid CSV file format. Filename should be the bamboo name as prefix and _PB as suffix.
Each row have two columns, page number and text content. You can find a sample [here](https://goo.gl/yvPckY)

The raw text file which has no page break should be named as {bambooName}_RTF.rtf and has to be valid Rich Text Format.

Imported package will be generated in ~/Library/Application Support/ketaka-lite/docs
