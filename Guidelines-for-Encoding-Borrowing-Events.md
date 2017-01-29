# General

## Using Git and GitHub
This year, we will be elaborating our use of git and GitHub to manage our work. We will be creating a _branch_ for each borrower's card and using [pull requests](https://help.github.com/articles/about-pull-requests/) to manage review and incorporation of edits.

1. Check out your branch
1. Update from master
1. Commit as usual while you are working

When you are finished with the card, you will create a pull request (I will go over this with the encoders in class today)

**Please** do not check in files that are not valid. The little square in the upper-righthand corner of the Oxygen editor should be green. If it is red, something is wrong with your file and you need to fix it before you commit.

## Using Card Images
You can access the set of card images in the Library's image browser from campus or via VPN at this URL:

[http://diglib.princeton.edu/tools/ib/pudl0123/825298](http://diglib.princeton.edu/tools/ib/pudl0123/825298)


# Tasks

## Remove enclosing `<ab>` tags

On many cards, the encoders have wrapped the contents of card surfaces (`<div type="recto|verso">`) in an `<ab>` element, to capture stray text during the first-pass encoding so that the file would validate. Now that we are encoding borrowing events with `<ab ana="#borrowingEvent">` elements, these enclosing `<ab>` elements must be removed, because `<ab>` elements do not nest in the standard TEI schema.

When you remove the enclosing `<ab>` tags, Oxygen will likely complain, because bare text has now been exposed in places it is not allowed. Now is the time to encode those lightly: almost always in a `<note>` element.


## Encode Borrowing Events

In most cases, the components of each borrowing event (the `<date ana="#checkedOut">`, `<bibl ana="#borrowedItem">`, and `<date ana="#returned">` elements) have already been tagged. Check carefully to make sure they have been tagged correctly; sometimes `<date>` elements will have been incorrectly identified.

Enclose the appropriate elements with `<ab>` tags and add an `ana` attribute with the value `#borrowingEvent` to the opening tag. This process can be facilitated with _code templates_.

## Title @corresp values

Check these carefully. 

## Encode bare notes

Interspersed with the borrowing events are often notes of various sorts: some of them are subscription events (we may tag them later); some are prose notes; some are columns of figures.  Tag all of these as `<note>` elements.

## Encoding deletions

On many of the cards there is a long angled cross-out across the entire face of the card; I suspect she crossed them out when they were “retired”. Those we can ignore, I think.

Dates and titles that have clearly been crossed out because of a scribal error (someone wrote down the wrong date, crossed it out, and then wrote in the correct one) or editorial change (someone came to the counter with one book and then changed her mind) should be captured in a `<del>` element:

`<note><del>blah blah blah</del> refund 7F</note>`

or

`<bibl><title><del>Moby Dick</del></title></bibl>`

## Proofing with XSLT Stylesheets
Be sure to run the proofing stylesheet before submitting a pull request.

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

## Things to watch out for
 Make sure `returned` dates are properly identified; the auto-tagger sometimes codes them mistakenly as `checkedOut`.

Remove stray `@ana` attributes for items that do not belong in borrowing events (e.g., they are in notes; they are events that were canceled; etc.)