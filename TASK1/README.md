# QUESTION 1
- The paragraph displays an Orange color because its an inline styling and an inline styling overides external and internal css styling .
- I added the  green color to the external css file. Although the paragraph uses an inline style (color: orange), the external stylesheet rule containing !important takes over and overrides it, the !important declaration increases the priority of a CSS rule above the other styling rules. Therefore the paragraph displays green color.
- Its not possible because the internal style block contains 
 p {
            color: red;
    }
     and it can be changed from red to blue, but the paragraph would still remain orange beacuse of the inline style which overrides the internal stlye because of the its higher priority.