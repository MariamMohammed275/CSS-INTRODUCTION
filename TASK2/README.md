# QUESTION 2
    <link rel="stylesheet" scr="design.css">
- The attribute name  which is the "scr"in the stylesheet link is wrong.it is supposed to be href not scr. The correct version is;
    <link rel="stylesheet" href="design.css">

    <link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="style">
    - the rel value for google fonts is wrong. its supposed to be stylesheet not style because we are linking it with  <link rel="stylesheet" href="design.css"> and the rel value here is stylesheet.The value has to be of the same name. so the correct version is;
    <link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">

- The opening curly bracket in the bodey selector is missing.

body
    background-color: #f0f0f0;
    font-family: Roboto, sans-serif;
} 
The correct version is;
body {
    background-color: #f0f0f0;
    font-family: Roboto, sans-serif;
}
- The semicolon after the color property is missing.
color: darkblue 
The correct version;
    color: darkblue;
- The colon infront of the font size is missing.
font-size 28px;
The correct version;
    font-size: 28px;

