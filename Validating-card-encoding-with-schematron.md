In addition to running the proofing XSLT to check your work, you should now also run your card through the new schematron validation script in mapping-expatriate-paris/schemas/.


## Add a Processing Instruction to the TEI file

_Note: as of February 2017, the schematron processing instruction should now be present on all card TEI files._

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

## Workflow for adding new schematron rules

* Create a new feature branch from develop
* Make sure validation is passing on all current files; to do this with the data-build, use `invoke validate_xml` (May also be possible to use the project-level validation in OxygenXML)
* Add the new schematron rule to libcards.sch
* Run validation on all files to identify any that fail; you may want to test the validation on a few files in Oxygen to check that the rule is operating correctly.
* If the error can be fixed programmatically, do so (e.g., write a new identity transform XSLT that fixes just the element or attribute that needs to be adjusted)
* Use OxygenXML batch transform to convert all the cards so that they pass the new schematron rule.  As much as possible, take care to avoid adding extraneous changes (e.g. whitespace), so that the differences in file versions are as meaningful and readable as possible.
* Open a pull request from the feature branch to develop for someone to review the xml changes and merge in.
