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