There are 3 types of file that KETAKA-Lite handles:
* PB file, a customized page break file format with .xml file extension but it does not follow standard XML format. Only pb tag will be treated as a page breaker, other tags will be stripped.

* Raw text file, file with .txt file extension.
* Image file, standard JPEG.

Several importing scenarios would be:
* A: Only one raw text file, an untitled bamboo with one page with raw text will be generated.
* B: Only images, an untitled bamboo with image pages will be generated.
* C: Only images and a raw text file, an untitled bamboo with pages will be made and raw text will be put in the first page.
* D: Only PB files, an untitled bamboo with text pages will be generated.
* E: PB files and images, an untitled bamboo with pages will be generated. 
* F: PB files, one text file without images, raw text will be stored in program, release to editor when raw text button is clicked.
* G: Same as F, but with images

Notice:
* Not allow duplicated PB ids to be imported.
* The program will warn for non-continuous page numbers.

Imported package will be generated in ~/Library/Application Support/ketaka-lite/docs
