# cli_wallet functional tests proposal

## 1. Functionality tests for expected , proper data.

  ### Data entry (SPS transactions):

 >  ###  create_proposal 
Right data e.g.
1.  `create_proposal "blocktrades" "treasury" "2019-03-01T00:00:00" "2019-04-01T00:00:00" "1500.000 SBD" "this is subject" "mypermalink" true`
    *    _**result**_: proposal created  & broadcasted

1. `create_proposal "blocktrades" "treasury" "2019-03-01T00:00:00" "2019-04-01T00:00:00" "1500.000 SBD" "this is subject" "mypermalink" false`
   *    _**result**_: proposal created but **not** broadcasted



 > ### update_proposal_votes
Right data e.g.
1. `update_proposal_votes "jack789" [3,67,44,1] true true`
   *    _**result**_: proposal approved & broadcasted

1. `update_proposal_votes "jack789" [3,67,44,1] false true`
   *    _**result**_: proposal **not** approved & broadcasted


 > ### remove_proposal 
Right data e.g.
1. `remove_proposal "initminer" [14,25,15] true`
    *    _**result**_: proposals removed , broadcasted

### Data listing (SPS API Plugin): 
 > ### list_proposals
Right data e.g.
 1. `list_proposals "2019-03-01T00:00:00" "end_date" "desc" 10 "active" ""`
    *    _**result**_: listed active proposals ordered by end date **descending**

 1. `list_proposals "2019-03-01T00:00:00" "end_date" "asc" 10 "active" ""`
    *    _**result**_: listed active proposals ordered by end date **ascending**


 > ### find_proposals
Right data e.g.
1. `find_proposals [1,2,3,4]`
   *    _**result**_: list of 4 proposals 1,2,3,4

 > ### list_voter_proposals
Right data e.g.
1. `list_voter_proposals "initminer" "start_date" "desc" 10 "inactive"`
   *    _**result**_: list of inactive voter proposals

## 2. Functionality tests for unexpected / inconsistent data.

###  Data entry (SPS transactions):

***

 >  ### [create_proposal](_create_proposal) 

test cases (_**...to be continued...**_):

1. **missing ANY parameter**
    *    _**exp. response**_:  “Invalid parameter number”	
    *    _**result**_: 	 no action performed

1.  **non-existent `creator`**
    *   e.g.**`creator`**	 = “fake_creator”	
    *    _**exp. response**_:  “Creator account doesn’t exist”	
    *    _**result**_: 	 no data created

1.  **fault `creator` format**
    *   e.g.**`creator`**	 = “bloc--ktrades”	
    *    _**exp. response**_:  type error message	
    *    _**result**_: 	 no data created


1.  **fault `creator` format**
    *   e.g.**`creator`**	 = “bloc--kńńades”	
    *    _**exp. response**_:  type error message	
    *    _**result**_: 	 no data created

1.  **fault `creator` format**
    *   e.g.**`creator`**	 = “bloc--k"ades”	
    *    _**exp. response**_:  type error message	
    *    _**result**_: 	 no data created

1.  **fault `creator` format**
    *   e.g.**`creator`**	 = “ 'blocktrades' ”	
    *    _**exp. response**_:  type error message	
    *    _**result**_: 	 no data created


1.  **fault `creator` format**
    *   e.g.**`creator`**	 = “صقفثلعتعةةغغ ”	
    *    _**exp. response**_:  type error message	
    *    _**result**_: 	 no data created



1. **non-existent `receiver`**
    *  e.g. **`receiver`**	 = “fake_receiver”	
    *    _**exp. response**_:  “Receiver account doesn’t exist”	
    *    _**result**_: 	 no data created

1.  **fault `receiver` format**
    *   e.g.**`receiver`**	 = “5blocktrades”	
    *    _**exp. response**_:  type error message	
    *    _**result**_: 	 no data created


1. **fault `start_date` string**
    *   e.g.**`start_date`**	 = "2019-13-01T00:00:93"	
    *    _**exp. response**_:  “Start date error”	
    *    _**result**_: 	 no data created

1. **fault `start_date` string format**
    *   e.g.**`start_date`**	 = "2019-1T00:00:93"	
    *    _**exp. response**_:  “Start date error"	
    *    _**result**_: 	 no data created

1. **fault `end_date` string**
    *   e.g.**`end_date`**	 = "2019-14-01T00:88:00"	
    *    _**exp. response**_:  “End date error”	
    *    _**result**_: 	 no data created

1. **fault `end_date` string format**
    *   e.g.**`end_date`**	 = 	"2019-1T00:00:93"
    *    _**exp. response**_:  “End date error”	
    *    _**result**_: 	 no data created

1. **`start_date` >= `end_date`**
    *   e.g.**`start_date`**	 = 	"2019-03-01T00:00:00"
    *   e.g.**`end_date`**	 = 	"2019-04-01T00:00:00"
    *    _**exp. response**_:  “End date earlier than Start date”	
    *    _**result**_: 	 no data created

1. **`start_date` < NOW**
    *   e.g.**`start_date`**	 <	NOW
    *    _**exp. response**_:  “Start date earlier than NOW”	
    *    _**result**_: 	 no data created

1. **`end_date` < NOW**
    *   e.g.**`end_date`**	 <	NOW
    *    _**exp. response**_:  “End date earlier than NOW”	
    *    _**result**_: 	 no data created


1. **fault `daily_pay` symbol**
    *   e.g.**`daily_pay`**	 = 	“ 10000.000 PLN”
    *    _**exp. response**_:  “Unknown asset symbol”	
    *    _**result**_: 	 no data created

1. **negative `daily_pay` amount**
    *   e.g.**`daily_pay`**	 = 	“-10000.000 SBD”
    *    _**exp. response**_:  “Asset amount cannot be negative”	
    *    _**result**_: 	 no data created

1. **fault `daily_pay` precision**
    *   e.g.**`daily_pay`**	 = 	“10000.0000 SBD”
    *    _**exp. response**_:  “Invalid decimal_places”	
    *    _**result**_: 	 no data created

1. ** `subject` empty**
    *   e.g.**`subject`**: ""
    *    _**exp. response**_: 	
    *    _**result**_: 	 no data created


1. **fault `url` format**
    *   e.g.**`url`**: longer than 256
    *    _**exp. response**_:  “permlink is not valid size”	
    *    _**result**_: 	 no data created

1. **fault `url` format**
    *   e.g.**`url`**: contains "!"
    *    _**exp. response**_:  “Invalid permlink character: !”	
    *    _**result**_: 	 no data created

1. **wrong `broadcast` parameter value **
    *    _**exp. response**_:  error message	
    *    _**result**_: 	 no data created


***



> ### **update_proposal_votes**

test cases (_**...to be continued...**_):

1. **missing ANY parameter**
    *    _**exp. response**_:  “Invalid parameter number”	
    *    _**result**_: 	 no action performed

1.  **non-existent `voter`**
    *   e.g.**`voter`**	 = “fake_voter”	
    *    _**exp. response**_:  “Voter account doesn’t exist”	
    *    _**result**_: 	 no data changed

1.  **fault `voter` format**
    *   e.g.**`voter`**	 = “-blocktrades”	
    *    _**exp. response**_:  type error message	
    *    _**result**_: 	 no data created


1.  **non-existent `proposal_ids` in the array**
    *   e.g.**`proposal_ids`**	 = “[1,2,non-existent-id]”	
    *    _**exp. response**_: 	
    *    _**result**_: 	 updated ok id's proposals

1.  **wrong format of `proposal_ids` in the array**
    *   e.g.**`proposal_ids`**	 = “[1,2,r]”	
    *    _**exp. response**_:  type error mesage	
    *    _**result**_: 	 no data changed

1.  **wrong format of `proposal_ids` in the array**
    *   e.g.**`proposal_ids`**	 = “[1,2,"3"]”	
    *    _**exp. response**_:  type error mesage	
    *    _**result**_: 	 no data changed


1.  **empty `proposal_ids`  array**
    *   e.g.**`proposal_ids`**	 = “[]”	
    *    _**exp. response**_: 	
    *    _**result**_: 	 no data changed

1. **wrong `broadcast` parameter value **
    *    _**exp. response**_:  “Invalid broadcast parameter”	
    *    _**result**_: 	 no data changed


***



> ### **remove_proposal**


test cases (_**...to be continued...**_):

1. **missing ANY parameter**
    *    _**exp. response**_:  “Invalid parameter number”	
    *    _**result**_: 	 no action performed


1.  **`deleter`** not authorised to remove !== **`proposal_creator`**
    *    _**exp. response**_:  "Only proposal owner can remove it..."	
    *    _**result**_: 	 no data changed

1.  **non-existent `proposal_ids` in the array**
    *   e.g.**`proposal_ids`**	 = “[1,2,non-existent-id]”	
    *    _**exp. response**_: 	
    *    _**result**_: 	 removed ok id's proposals

1.  **wrong format of `proposal_ids` in the array**
    *   e.g.**`proposal_ids`**	 = “[1,2,r]”	
    *    _**exp. response**_:  type error mesage	
    *    _**result**_: 	 no data changed

1.  **wrong format of `proposal_ids` in the array**
    *   e.g.**`proposal_ids`**	 = “[1,2,"3"]”	
    *    _**exp. response**_:  type error mesage	
    *    _**result**_: 	 no data changed


1.  **empty `proposal_ids`  array**
    *   e.g.**`proposal_ids`**	 = “[]”	
    *    _**exp. response**_: 	
    *    _**result**_: 	 no data changed

1. **wrong `broadcast` parameter value **
    *    _**exp. response**_:  error message	
    *    _**result**_: 	 no data changed



### Data listing (SPS API Plugin): 

***

 > ### find_proposals

test cases:

1.  **non-existent `id` in the `id_set` array**
    *   e.g.**`id_set`**	 = “[1,2,non-existent-id]”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: displayed data of good ID's

1.  **wrong format of `id` in the `id_set` array**
    *   e.g.**`id_set`**	 = “[1,2,r]”	
    *    _**exp. response**_:  “error message”	
    *    _**result**_: 	 no data displayed

1.  **wrong format of `id` in the `id_set` array**
    *   e.g.**`id_set`**	 = “[1,2,"3"]”	
    *    _**exp. response**_:  “error message”	
    *    _**result**_: 	 no data displayed


1.  **empty `id_set` set array**
    *   e.g.**`id_set`**	 = “[]”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: 	 no data displayed


***


 > ### list_proposals

test cases(_**...to be continued...**_)

1.  **non-existent `start` account**
    *   e.g.**`start`**	 = “fake_start_account”	
    *    _**exp. response**_: 
    *    _**result**_: 	 list start since closest account

1. parameter for **`order_by`** not consistent with **`start`**
    *   e.g.**`start`**	 = “blocktrades” and  **`order_by`** param. = **`by_start_date`**
    *    _**exp. response**_:
    *    _**result**_: list ordered by `creator`

1. fault parameter of **`order_by`** 
    *   e.g.**`order_by`** :"by_kreator"
    *    _**exp. response**_:
    *    _**result**_: list ordered by `creator` 

1. fault parameter of **`order_direction`** 
    *   e.g.**`order_direction`** :"direktion_askending"
    *    _**exp. response**_:
    *    _**result**_: list ordered ascending **?**BARTEK?

1. fault parameter of **`limit`** 
    *   e.g.**`limit`** :"one"
    *    _**exp. response**_: type error message
    *    _**result**_: no data listed 

1. **`limit`** < 0
    *   e.g.**`limit`** :-10
    *    _**exp. response**_: type error message **?*
    *    _**result**_: no data listed 


1. fault parameter of **`status`** 
    *   e.g.**`status`** :"al"
    *    _**exp. response**_:
    *    _**result**_: all data listed **?**BARTEK?






***


 > ### list_voter_proposals

test cases(_**...to be continued...**_)

1.  **non-existent `start` account**
    *   e.g.**`start`**	 = “fake_start_account”	
    *    _**exp. response**_: 
    *    _**result**_: 	 list start from closest account


1. parameter for **`order_by`** not consistent with **`start`**
    *   e.g.**`start`**	 = “blocktrades” and  **`order_by`** param. = **`by_start_date`**
    *    _**exp. response**_:
    *    _**result**_: list ordered by `creator`

1. fault parameter of **`order_direction`** 
    *   e.g.**`order_direction`** :"direktion_askending"
    *    _**exp. response**_:
    *    _**result**_: list ordered ascending **??**BARTEK?

1. fault parameter of **`limit`** 
    *   e.g.**`limit`** :"one"
    *    _**exp. response**_: type error message
    *    _**result**_: no data listed 

1. **`limit`** < 0
    *   e.g.**`limit`** :-10
    *    _**exp. response**_: type error message **?*
    *    _**result**_: no data listed 


1. fault parameter of **`status`** 
    *   e.g.**`status`** :"al"
    *    _**exp. response**_:
    *    _**result**_: all data listed **??**BARTEK?




***


## 3.  Tests of transaction consistency.
       ...to be explicated...

## 4.  Load tests.
       ...to be explicated...