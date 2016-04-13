Here's the list of cards with "bare dates", followed by the xquery that generated it.

1. aldington.tei.xml
1. alvear.tei.xml
1. antoine-may.tei.xml
1. catel.tei.xml
1. chambaz.tei.xml
1. davet.tei.xml
1. de_vigan.tei.xml
1. de_wendel.tei.xml
1. denis.tei.xml
1. dennis.tei.xml
1. diebold.tei.xml
1. flandrau.tei.xml
1. ford.tei.xml
1. fournier.tei.xml
1. hemingway.tei.xml
1. ottensooser.tei.xml
1. pressly.tei.xml
1. prevost.tei.xml
1. raphael.tei.xml
1. reynolds.tei.xml
1. roditi.tei.xml
1. sage.tei.xml
1. stevens.tei.xml
1. suter.tei.xml
1. tery.tei.xml
1. tournier.tei.xml
1. ullmann_we.tei.xml
1. ulmann_d.tei.xml
1. van_den_bergh.tei.xml
1. van_wyck.tei.xml
1. varney.tei.xml
1. violette.tei.xml
1. visser.tei.xml
1. vogein.tei.xml
1. wallace.tei.xml
1. wang.tei.xml
1. whitman.tei.xml
1. wilder.tei.xml
1. williamson.tei.xml
1. wilson.tei.xml
1. winger.tei.xml
1. wright.tei.xml
1. ybarra.tei.xml
1. yebes.tei.xml
1. zimmer.tei.xml

```
xquery version "3.0";

declare namespace tei="http://www.tei-c.org/ns/1.0";

declare variable $collection := '/db/mep-data/transcriptions/cards';

let $bare_dates := collection($collection)//tei:date[empty(@when) and empty(@from) and empty(@to) and empty(@notBefore) and empty(@notAfter)]
let $docs := 
    for $date in $bare_dates return util:document-name($date)
for $doc in distinct-values($docs)
order by $doc
return $doc
```