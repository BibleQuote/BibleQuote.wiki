# Module encoding rules

1. Read encoding from HTM file meta tag
2. (If #1 is not present) Read `DefaultEncoding` parameter from `bibleqt.ini` file
3. (If #2 is not present) Check if BOM flag is present in HTM file.
   - If flag is `UTF16 BOM` read module as `UTF16`.
   - If flag is `UTF8 BOM`, read as UTF8.
4. (If #3 is not present) Read module as ANSI.