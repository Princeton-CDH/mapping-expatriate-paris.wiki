# Quick summary of steps

1. Copy card from raw/ to transcriptions/
2. Clean up the teiHeader
  1. Tag the person's name in the title:

  ``` xml
<title>An Encoded Transcription of a Borrower's Card: <persName ref=#"REFE.ID">PERSON</persName></title>
  ```
(To learn about refids, see [[Composing refids for people|Composing refids for people]])
  1.Mark yourself as the encoder:
  ``` xml
<respStmt xml:id="cwulfman">
    <persName>Wulfman, Cliff</persName>
    <resp>encoder</resp>
</respStmt>
  ```
  2. Update the &lt;profileDesc&gt; to include the cardholder:
  ``` xml
<profileDesc>
      <textClass>          
        <classCode scheme="http://vocab.getty.edu/aat/">300026802</classCode> <!-- library cards -->
      </textClass>
    	<particDesc>
    		<person role="cardholder" ana="#alde.pa"><persName>Pauline Alderman</persName></person>
    	</particDesc>
    </profileDesc>
  	```
3. Add card &lt;div&gt; structure
  1. Add &lt;div type="card"&gt;
  1. Add &lt;div type="recto"&gt; and &lt;div type="verso"&gt;. Make sure you include the &lt;pb&gt; elements at the top of each surface div.

4. Tag dates, names, and book titles (see below).
5. Verify in previewer.

# Tagging Dates
Here's stuff about tagging dates.

# Tagging Names
Here's stuff about tagging names.

# Tagging Book Titles
And here's stuff about tagging book titles.