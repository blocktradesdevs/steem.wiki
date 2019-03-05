# create_proposal  
## test cases

1|TEST CASE DESCR.      |	FIELD      | VALUE               |SUGGESTED METHOD RESPONSE| RESULT
-|----------------------|----------------- |--------------------|---- |----
-|_**non-existent `creator`**_| `creator` | **“fake_creator”**	| “Creator account doesn’t exist”| no data created
-|                      |receiver         | “treasury”          ||	
-|                      |start_date       |"2019-03-01T00:00:00"||	
-|                      |end_date         |"2019-04-01T00:00:00"||	
-|                      |daily_pay        |"1500.000 SBD"	||
-|                      |subject          |"this is subject"    ||	
-|                      |url              |“http://url.html”	||
***
2|TEST CASE DESCR.      |	FIELD      | VALUE               |SUGGESTED METHOD RESPONSE| RESULT
-|----------------------|----------------- |--------------------|---- |----
-|_**non-existent `receiver`**_|creator|“blocktrades”| |
-||`receiver`|**“fake_receiver”**|“Receiver account doesn’t exist” | no data created
-||start_date|"2019-03-01T00:00:00"|
-||end_date|"2019-04-01T00:00:00"|
-||daily_pay|"1500.000 SBD"|
-||subject|"this is subject"|
-||url|“http://url.html”|
***
3|TEST CASE DESCR.|FIELD| VALUE|SUGGESTED METHOD RESPONSE| RESULT
-|----------------|-----|------|-------------------------|----
-|_**fault `start_date` string**_|creator|“blocktrades”|
-||receiver|“treasury”|
-||`start_date`|**"2019-13-01T00:00:93"**| “Start date error”| no data created
-||end_date|"2019-04-01T00:00:00"|
-||daily_pay|"1500.000 SBD"|
-||subject|"this is subject"|
-||url|“http://url.html”|
***
4|TEST CASE DESCR.|FIELD| VALUE|SUGGESTED METHOD RESPONSE| RESULT
-|----------------|-----|------|-------------------------|----
-|_**fault `start_date` string format**_|creator|“blocktrades”| 
-||receiver|“treasury”|
-||`start_date`|**"2019-1T00:00:93"**|“Start date error”| no data created
-||end_date|"2019-04-01T00:00:00"|
-||daily_pay|"1500.000 SBD"|
-||subject|"this is subject"|
-||url|“http://url.html”|
***
5|TEST CASE DESCR.|FIELD| VALUE|SUGGESTED METHOD RESPONSE| RESULT
-|----------------|-----|------|-------------------------|----
-|_**fault `end_date` string**_|creator|“blocktrades”| 
-||receiver|“treasury”|
-||start_date|"2019-03-01T00:00:00"|
-||`end_date`|**"2019-14-01T00:88:00"**|“End date error”|no data created
-||daily_pay|"1500.000 SBD"|
-||subject|"this is subject"|
-||url|“http://url.html”|
***
6|TEST CASE DESCR.|FIELD| VALUE|SUGGESTED METHOD RESPONSE| RESULT
-|----------------|-----|------|-------------------------|----
-|_**fault `end_date` string format**_|creator|“blocktrades”|
-||receiver|“treasury”|
-||start_date|"2019-03-01T00:00:00"|
-||`end_date`|**"2019-1T00:88:00"**|“End date error”|no data created
-||daily_pay|"1500.000 SBD"|
-||subject|"this is subject"|
-||url|“http://url.html”|
***
7|TEST CASE DESCR.|FIELD| VALUE|SUGGESTED METHOD RESPONSE| RESULT
-|----------------|-----|------|-------------------------|----
-|_**`start_date` >= `end_date`**_|creator|“blocktrades”|
-||receiver|“treasury”|
-||`start_date`|"2019-**03**-01T00:00:00"|
-||`end_date`|"2019-**02**-01T00:00:00"|“End date earlier than Start date” | no data created
-||daily_pay|"1500.000 SBD"|
-||subject|"this is subject"|
-||url|“http://url.html”|
***
8|TEST CASE DESCR.|FIELD| VALUE|SUGGESTED METHOD RESPONSE| RESULT
-|----------------|-----|------|-------------------------|----
-|_**fault `url`**_|creator|“blocktrades”|
-||receiver|“treasury”|
-||start_date|"2019-03-01T00:00:00"|
-||end_date|"2019-04-01T00:00:00"|
-||daily_pay|"1500.000 SBD"|
-||subject|"this is subject"|
-||`url`|**“fake_url”**| “URL error” | no data created