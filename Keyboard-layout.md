#Total Layout

This keyboard look very like the main part of an actual keyboard, means it has 5 rows, with _`_ on the top-left corner, and right-ctrl on the bottom-right corner.

-
##Key List

This keyboard has 61 keys total, includes number _0_ to _9_, letter _a_ to _z_, _`[];',./\-=_, _Tab_, _Backspace_, _Enter_, _Caps Lock_, _Space_, both _Shift_, both _Ctrl_, both _Alt_, _Cherry_, _Windows_, _Right Click_

-
##Key Size

Each key is a block, different type of keys has different size, including _letters_, _numbers_, _signs_, _functions_, and function keys has many different size, such like _enter_, _backspace_ etc.

-
###Letter Keys

- padding: 8 ;
- font size: 24 px
- background image: none


#Layout Problem

##Vertical Alignment

- Cannot align block with different font size, even if they have the same height.
Using "_vertical-align: top_" property on the larger-font-blocks has solved that problem, but I don't know why this works.
- Another way to solve this is set the _position_ property of the container key-container div to relative, and set the key element's(p or span or div or anything) _position_ property to absolute, this actually make sense to me.
