Most entries are ```subscriptions``` or ```renewals```.
For example, you might see "D 50 S. Miss Stockton 1m 1v  25" (Subscription Miss Stockton, 1 month 1 volume, paid 25, Deposit 50)
Which you would encode like this:
```xml
                     <event type="subscription">
                        <p>S. <persName ref="#stockton">Miss Stockton</persName>
                           <measure type="duration" unit="month" quantity="1">1 m</measure>
                           <measure type="frequency" unit="volume" quantity="1">1 vol</measure>
                           <measure type="price" unit="franc" quantity="25">25</measure>
                           <measure type="deposit" unit="franc" quantity="50">D 50</measure>
                        </p>
                     </event>
```
A ```renewal``` (indicated by "S. R." or "S. r." usually) would look very similar, except the event type will be "renewal," and often renewals don't have a deposit.

You'll also see refunded deposits, usually on the left-page of a double page spread (although not always!) and often a name, or list of names, under the heading "D. R." or "D. refunded".

For example, you might see "D. R. Vettard 50", which you would encode like this:

```xml
                     <event type="reimbursement">
                        <p>D. R. <persName ref="#vettard">Vettard</persName>
                           <measure type="reimbursement" unit="franc" quantity="50">50</measure>
                        </p>
                     </event>
```
The event type ```supplement``` should be used when a patron is borrowing "extra" books or "extending" their subscription. 
For example, "S extended extra vol Mr Kelley 8" would look like this:

```xml
<event type="supplement">
 <p>S extended <persName ref="#kelley">Mr Kelley</persName>
  <measure type="frequency" unit="volume" quantity="1">extra vol</measure>
  <measure type="price" unit="franc" quantity="8">8</measure>
 </p>
</event>
```
Finally, we have added the event type ```overdue``` because occasionally there are entries for patrons paying fines on overdue books.

So "S. Overdue Wegg 12.50" would look like this:

```xml
                  <event type="overdue">
                     <p> S. Overdue <persName ref="#wegg"> Wegg</persName>                        
                        <measure type="price" unit="franc" quantity="12.50">12.50</measure>
                     </p>
                  </event>
```
In addition to these different subscription "events" you'll sometimes see different types of subscription noted in the entry, such as "Prof.," "Stud." or "Student," or  "AdL" (Amis des Livres). We have also seen subscriptions designated as simply "a" or "b". Please encode subscription categories like this:

```xml
<rs type="subcat">AdL</rs>
```