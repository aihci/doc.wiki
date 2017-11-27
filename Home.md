A simple use of markdown
===========================

- The key is, markdown is to enable us to focus on the content, type fast without clicking. 
    * In writing, we treat the text as pure "native" text 100% of the time. 
    * In reading, once we are familiar with the general content, again, the text format should allow or even invite people to read the "native" text format. 
    * As a result, the structure should be very simple and intuitive 

- It is so simple that ALL should be just lists
    * Headers are lists with underlines and equal signs.
        + We do not use hashes, because underlines and equal signs are much easier for reading. 
            - This leads to a constraint: there are only two levels of headers, which is actually a healthy constraint, because once it is more than two levels, we should use the tree structure of the file system, instead of dealing with it within a file.

    * We do not use "paragraphs", because they are inherently ambiguous and messy. 
        + Typically, we start with un-ordered or ordered lists, then, when necessary, we add headers. As a result, there is no possibility that there are some "free" paragraphs. 


Simple tables and ascii art diagrams and code block, and inline (a.k.a. span) quote 
=====================================================================================================

```
                                     +--------------+ 
  +---------+                        |              | 
  |this is  |                        |              | 
  |an ascii |                        |              | 
  |diagram  ------------------------>|              | 
  |         |                        |              | 
  +---+-----+                        |              | 
      |                              |              | 
      |                              |              | 
  +--++-----+                        |              | 
  |made via |                        |              | 
  |vim      |                        |              | 
  |drawit   ------------------------>|              | 
  |         |                        |              | 
  +---------+                        |              | 
                                     +--------------+ 
                                                      
```

- Simple tables and ascii art diagrams should be used often in documentations. 
    * Do not often use image links (`![](relative_path.png)`
        + In general, do not often use links, they are fragile. 
        + Also, images cannot be modified easily, and their details cannot be easily version controlled.  

- We often need inline quotes, because the backward slashes are used in file paths for MS Windows.    

- "Code block by indent" is too fragile in native text 
    * Perhaps it is OK if we can strictly follow the rule "no 'free' paragraph"; but for now, it is better avoid anything that is not intuitively clear.

- "Backward slashes" are too tedious to use, because it is used to escape a single symbol


Why github
===========================

We want more structure, hence github -- it is Wikipedia in draft
-------------------------------------------------------------------

However, we still need the question-answer-log format, hence wiki
-------------------------------------------------------------------



