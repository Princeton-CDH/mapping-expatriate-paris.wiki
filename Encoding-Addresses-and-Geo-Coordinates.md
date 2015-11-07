## Relevant portions of TEI Guidelines
* [Addresses](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/CO.html#CONAAD)
* [Varieties of Location](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ND.html#NDGEOGva)
* [The residence element](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-residence.html)
* [The person element](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ND.html#NDPERSE)

## Useful Geolocation links
* [Latitude and Longitude](http://www.latlong.net/)

## Sample for Encoding in Personography

```xml
<person>
<persName>
  <forename>Clifford</forename>
  <surname>Wulfman</surname>
</persName>
<residence from="1966" to="1978">
  <placeName>
    <settlement>Huntington</settlement>
    <region type="state">West Virginia</region>
    <country key="US">USA</country>
  </placeName>
  <geo>38.419250 -82.445154</geo>
</residence>
<residence notAfter="1991">
  <placeName>
    <region>the Bay Area</region>
    <region type="state">California</region>
    <country key="US">USA</country>
    <geo>37.827178 -122.291308</geo>
  </placeName>
</residence>
<residence from="2009">
  <address>
    <street>217 Terhune Road</street>
    <settlement>Princeton</settlement>
    <region>New Jersey</region>
    <country key="US">USA</country>
  </address>
  <geo>40.364818 -74.656679</geo>
</residence>
</person>
```