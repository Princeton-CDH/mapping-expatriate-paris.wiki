In addition to running the proofing XSLT to check your work, you should now also run your card through the new schematron validation script in mapping-expatriate-paris/schemas/.  There are two methods you can use.

## Create a Validation Scenario

In Oxygen, 

open mapping-expatriate-paris/schemas/libcards.sch
open a libcard file (any one will do for this task)
from the "red checkmark menu" (to the left of the red validate button), click on the downward-pointing triangle to the right of the checkmark and select "Configure validation scenario(s)"

You'll get a big pop-up window titled "Configure Validation Scenario(s)". Click on the "New" button.

You'll get _another_ pop-up window, this one titled "New scenario". It will probably have the name of the library card you're editing in the "Name" field; change that to "libcards" (or whatever you like).

Keep the Storage Options as they are.

The main part of this pop-up window is a table, with the following headings at the top:
URL of the file to validate   |   File type   |   Validation engine   |   Automatic validation   |   Schema
------------------------------+---------------+-----------------------+--------------------------+---------

The table will contain a single row; the first field will contain ${currentFileURL}. Leave that as it is.

The only thing you're going to change is the schema (the last field). To do this, click on the tiny gear icon at the very
right-most end of the row.  

That will bring up -- yes -- _another_ pop-up window. Here, click on the button to select "Use custom schema". Next, click on the downward-pointing arrow to the right of the text field labeled "URL:". Select the item at the top, which should end with something like `mapping-expatriate-paris/schemas/libcards.sch`. Click on `OK`.

Now you're nearly done. Click on `OK` to close the "New scenario" window. Click on `Save and close` to finish.

***
To use your new validation scenario to check your work, make sure you have your card's window selected and, instead of clicking on the wrench to "configure transformation scenario," click on the downward-pointing triangle to the right of the red checkmark and choose, again, "configure validation scenario." This time, though, you'll simply select the scenario you've created and click on the `Apply Associated` button.

## Add a Processing Instruction to the TEI file
Edit the top of the card file and add
```
<?xml-model href="../../../schemas/libcards.sch"?>
```
For example:
```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="../../../schemas/libcards.rnc" type="application/relax-ng-compact-syntax"?>
<?xml-model href="../../../schemas/libcards.sch"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0" xmlns:xi="http://www.w3.org/2001/XInclude">
```

That's it! Now, if you've got more than one #checkedOut date in a borrowingEvent or stray @ana attributes in dates or bibls in notes, you'll get a red warning, just as you do when you accidentally make the file invalid.

As before, *do not submit a pull request until all the red warnings are gone*.

Let me know if you have questions!