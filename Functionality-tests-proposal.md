# cli_wallet functional tests proposal

## 1. Functionality tests for expected , propper data.

  ### Data entry (SPS transactions):
 >  ###  create_proposal 
 > ### update_proposal_votes
 > ### remove_proposal 

### Data listing (SPS API Plugin): 
 > ### find_proposals
 > ### list_proposals
 > ### list_voter_proposals

## 2. Functionality tests for unexpected / inconsistent data.

###  Data entry (SPS transactions):
>  ### [create_proposal](_create_proposal) 
test cases:

1.  **non-existent `creator`**
    *   e.g.**`creator`**	 = “fake_creator”	
    *    _**exp. response**_:  “Creator account doesn’t exist”	
    *    _**result**_: 	 no data created

1. **non-existent `receiver`**
    *  e.g. **`receiver`**	 = “fake_creator”	
    *    _**exp. response**_:  “Receiver account doesn’t exist”	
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
1. **`end_date` < NOW**
    *   e.g.**`end_date`**	 <	NOW
    *    _**exp. response**_:  “End date earlier than NOW”	
    *    _**result**_: 	 no data created
1. **fault `url`**
    *   e.g.**`url`**	 = 	“fake_url”
    *    _**exp. response**_:  “URL error”	
    *    _**result**_: 	 no data created



> ### **update_proposal_votes**
 *  "voter" : "blocktrades", 
*   "proposal_ids" : [1,2,3], 
*   "approve" : false

test cases:

1.  **non-existent `voter`**
    *   e.g.**`voter`**	 = “fake_voter”	
    *    _**exp. response**_:  “Voter account doesn’t exist”	
    *    _**result**_: 	 no data changed
1.  **non-existent `proposal_ids`**
    *   e.g.**`proposal_ids`**	 = “fake_proposal_ids”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: 	 no data changed


> ### **remove_proposal**
* "proposal_owner" : "blocktrades",
*   "proposal_ids" : [1,2,3]

test cases:

1.  **non-existent `proposal_owner`**
    *   e.g.**`proposal_owner`**	 = “fake_proposal_owner”	
    *    _**exp. response**_:  “Proposal_owner account doesn’t exist”	
    *    _**result**_: 	 no data changed
1.  **non-existent `proposal_ids` in the array**
    *   e.g.**`proposal_ids`**	 = “[1,2,non-existent-id]”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: 	 no data changed
1.  **wrong format of `proposal_ids` in the array**
    *   e.g.**`proposal_ids`**	 = “[1,2,r]”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: 	 no data changed
1.  **empty `proposal_ids`  array**
    *   e.g.**`proposal_ids`**	 = “[]”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: 	 no data changed


### Data listing (SPS API Plugin): 
 > ### find_proposals

 * "id_set" : [list of ids]

test cases:

1.  **non-existent `id` in the `id_set` array**
    *   e.g.**`id_set`**	 = “[1,2,non-existent-id]”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: 	 no data displayed? displayed data of good ID's?

1.  **wrong format of `id` in the `id_set` array**
    *   e.g.**`id_set`**	 = “[1,2,r]”	
    *    _**exp. response**_:  “Id format error”	
    *    _**result**_: 	 no data displayed? displayed data of good ID's?

1.  **empty `id_set` set array**
    *   e.g.**`id_set`**	 = “[]”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: 	 no data displayed

 > ### list_proposals

 * "start" : starting value for a query,
 * "order_by" : results will be sorted by chosen parameter: by_creator, by_start_date, by_end_date, by_total_votes,
 * "order_direction" : results can be sorted ascending and descending (direction_ascending, direction_descending),
 * "limit" : result count will be limited to this value,
 * "status" : show results only with given status (active, inactive, all)

1.  **non-existent `start` account**
    *   e.g.**`start`**	 = “fake_start_account”	
    *    _**exp. response**_:  “Creator account doesn’t exist”	
    *    _**result**_: 	 list start since closest next, previous account? next? previous? empty string?

1. parameter for **`order_by`** not consistent with **`start`**
    *   e.g.**`start`**	 = “start_account” and  **`order_by`** = **`by_start_date`**

'{"jsonrpc":"2.0","id":"2","method":"sps_api.list_proposals","params":{"start":"blocktrades", "order_by":"by_creator", "order_direction":"direction_ascending","limit":1,"status":"all"}}' 

 > ### list_voter_proposals
* "start" : starting value for a query,
*   "order_by" : results will be sorted by chosen parameter: by_creator, by_start_date, by_end_date, by_total_votes,
*   "order_direction" : results can be sorted ascending and descending (direction_ascending, direction_descending),
*   "limit" : result count will be limitied to this value,
*   "status" : show results only with given status (active, inactive, all)


'{"jsonrpc":"2.0","id":"2","method":"sps_api.list_voter_proposals", "params" : {"start" : "blocktrades","order_by":"by_creator", "order_direction":"direction_ascending","limit":10,"status":"all"}}' 

## 3.  Tests of transaction consistency.
       ...to be explicated...

## 4.  Load tests.
       ...to be explicated...