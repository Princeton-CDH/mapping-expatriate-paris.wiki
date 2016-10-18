General



Tasks



Remove enclosing <ab> tags

On many cards, the encoders have wrapped the contents of card surfaces (<div type="recto|verso">) in an <ab> element, to capture stray text during the first-pass encoding so that the file would validate. Now that we are encoding borrowing events with <ab ana="#borrowingEvent"> elements, these enclosing <ab> elements must be removed, because <ab> elements do not nest.

When you remove the enclosing <ab> tags, Oxygen will likely complain, because bare text has now been exposed in places it is not allowed. Now is the time to encode those lightly: almost always in a <note> element.


Encode Borrowing Events

In most cases, the components of each borrowing event (the <date ana="#checkedOut">, <bibl ana="#borrowedItem">, and <date ana="#returned"> elements) have already been tagged. Check carefully to make sure they have been tagged correctly; sometimes <date> elements will have been incorrectly identified.