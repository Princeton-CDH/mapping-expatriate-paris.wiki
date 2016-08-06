Every person mentioned in the database should be assigned a _refid_, a unique identifying string that lets processing software link a mention of a person to that person's entry in the personography database.

Refids in MEP take the following form:
```
aaaa.bb
```
where _aaaa_ is the first four letters of the person's last name and _bb_ is the first two letters of the person's first name. For example, _Pauline Alderman's_ refid is
```
alde.pa
```

If there is no known first name, use the last name and a sequence number; For example, for Mrs. and Mr. Smith:

```
smith1
smith2
```

To use a refid in a TEI element, use it as the value of the _ref_ attribute, preceded by a pound sign (#), as in:
```xml
This is <persName ref="#alde.pa">Pauline Alderman</persName>'s card.
```

### Update the prosopography file
Make sure the person is entered in personography.xml.  Open the file and verify that there is a &lt;person&gt; entry with _aaaa.bb_ for an xml:id, as in:
```xml
	<person xml:id="bake.th">
	  <persName>
	    <surname>Baker</surname>
	    <forename>Thornton</forename>
	  </persName>
	</person>

```
