# Quick summary of steps

**Always do a sync before you start working**

1. Copy card from raw/ to transcriptions/
2. Clean up the teiHeader
  1. Tag the person's name in the title:

  ``` xml
<title>An Encoded Transcription of a Borrower's Card: <persName ref="#REFE.ID">PERSON</persName></title>
  ```
(To learn about refids, see [[Composing refids for people|Composing refids for people]])

  2. Mark yourself as the encoder:
  ``` xml
<respStmt ana="#cwulfman">
    <persName>Wulfman, Cliff</persName>
    <resp>encoder</resp>
</respStmt>
  ```
 
  2. Insert the &lt;xi:include&gt; element after the &lt;msDesc&gt; element so Oxygen knows about the xml:ids of people in the personography file:
  ```xml
</msDesc>
<xi:include href="../../personography.xml" xpointer="expats" parse="xml">
          <xi:fallback>
            <listperson>
              <head>People not available</head>
              <person/>
            </listperson>
          </xi:fallback>
        </xi:include>
```
  2. Update the &lt;profileDesc&gt; to include the cardholder:
  ``` xml
   </fileDesc>
   <profileDesc>
      <textClass>          
        <classCode scheme="http://vocab.getty.edu/aat/">300026802</classCode> <!-- library cards -->
      </textClass>
    	<particDesc>
    		<person role="cardholder" ana="#alde.pa"><persName>Pauline Alderman</persName></person>
    	</particDesc>
    </profileDesc>
  	```
4. Add card &lt;div&gt; structure
  1. Add &lt;div type="card"&gt;
  2. Add &lt;div type="recto"&gt; and &lt;div type="verso"&gt;. Make sure you include the &lt;pb&gt; elements at the top of each surface div.

5. Tag dates, names, addresses, and book titles (see below).
6. Verify in previewer.

# Addressing Questions from the Initial Transcriptions (<unclear/>)
  1. Add a new <change> element under the <revisionDesc>, above the previous <change> notation (most recent on top)
  2. Identify yourself and the date of your revision
``` xml
  <revisionDesc>
    <change who="#cwulfman" when="2016-01-27">
      <ab>
        Noting the change you made... i..e. Three <unclear/> __==> Three Marriages__
      </ab>
    </change>
    <change (previous encoder's or transcriber's comments there...)...
    ...
  </revisionDesc>
```

# Tagging Dates
Tag dates using the &lt;date&gt; element, and _always_ include the @when attribute. You should be able to infer year and month from context.
```xml
  <date when="1939">1939</date>
  <date when="1939-03">March 1939</date>
  <date when="1939-03-15">15th of this month</date>
```

# Tagging Names
Tag names using the &lt;persName&gt; element (note the camel-case in the name, which is important: __persname__ is not the same as __persName__).  When the person is recorded in personography.xml, include a reference to the person using the @ref attribute, giving that attribute the value of the person's @xml:id prefixed with a pound sign (#).
  ```xml
  <persName ref="#beac.sy">Sylvia Beach</persName>
  <persName ref="#beac.sy" full="init">SB</persName>
  ```

# Tagging Book Titles
Tag books and authors using the &lt;bibl&gt; tag. The author is not always present; sometimes there will be additional information about the book.
  ```xml
  <bibl><title>The Sound and the Fury</title></bibl>
  <bibl><title>The Sound and the Fury</title> by <author>William Faulkner</author></bibl>
  <bibl><title>The Sound and the Fury</title> by <author>William Faulkner</author> 1st ed.</bibl>
  ```