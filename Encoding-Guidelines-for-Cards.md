Quick summary of steps

1. Clean up the teiHeader
  1. Tag the person's name in the title:

  ``` xml
<title>An Encoded Transcription of a Borrower's Card: <persName ref=#"REFE.ID">PERSON</persName></title>
  ```
(To learn about refids, see [[Composing refids for people|Composing refids for people]])

  2. Mark yourself as the encoder:
  ``` xml
<respStmt xml:id="cwulfman">
    <persName>Wulfman, Cliff</persName>
    <resp>encoder</resp>
</respStmt>
  ```

  3. Update the &lt;profileDesc&gt; to include the cardholder:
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