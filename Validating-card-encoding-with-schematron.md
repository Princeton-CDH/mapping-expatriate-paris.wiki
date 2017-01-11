In addition to running the proofing XSLT to check your work, you should now also run your card through the new schematron validation script in mapping-expatriate-paris/schemas/.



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