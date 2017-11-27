An even simpler use of markdown
------------------------------------

- Markdown is to enable us to focus on the content -- so focused that we can simply type really fast without clicking. 
    * So, the structure should be very simple and intuitive. 
    * In writing, we treat the text as pure "native" text 100% of the time. 
    * In reading, once we are familiar with the general content, the text format should invite the reader to read the "native" text format. 
    
- It is so simple that ALL should be just lists
    * Headers are lists with underlines and equal signs.
        + We do not use hashes, because underlines and equal signs are much easier for reading. 
            - This leads to a constraint: there are only two levels of headers, which is actually a healthy constraint, because once it is more than two levels, we should use the tree structure of the file system, instead of dealing with it within a file.

    * We do not use "paragraphs", because they are inherently ambiguous and messy. 
        + Typically, we start with un-ordered or ordered lists, then, when necessary, we add headers. As a result, there is no possibility that there are some "free" paragraphs. 


Simple tables and ascii diagrams as code blocks, and inline (a.k.a. span) quotes 
-------------------------------------------------------------------------------------

```
                                     +--------------+ 
  +---------+                        |              | 
  |this is  |                        | a simple     | 
  |an ascii |                        | table        | 
  |diagram  ------------------------>| should be    | 
  |example  |                        | easier --    | 
  +---+-----+                        | the key is   | 
      |                              | mono-space   | 
      |                              | fonts        | 
  +--++-----+                        | in code      | 
  |made via |                        | block        | 
  |vim      |                        |              | 
  |drawit   ------------------------>|              | 
  |         |                        |              | 
  +---------+                        |              | 
                                     +--------------+ 
                                                      
```

- Simple tables and ascii diagrams should be used often in documentations. 
    * Do not often use image links (`![](relative_path.png)`
        + In general, do not often use links, they are fragile. 
        + More specifically, images cannot be modified easily, and, their details cannot be easily version controlled.  

    * "Code block by indent" is too fragile in "native" text 
        + Perhaps it is OK if we can strictly follow the rule "no 'free' paragraph"; but for now, it is better to avoid anything that is not intuitively clear.

- "Inline quotes" are often used because backward slashes are used in file paths for MS Windows.    

    * "Backward slashes" are too tedious to use, because it is used to escape a single symbol


Why github
----------------------

- We want more structure, hence github -- it is Wikipedia in draft

- However, we still need the question-answer-log format, hence wiki



