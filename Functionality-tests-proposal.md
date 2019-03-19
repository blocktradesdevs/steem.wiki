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
1.  **non-existent `proposal_ids`**
    *   e.g.**`proposal_ids`**	 = “fake_proposal_ids”	
    *    _**exp. response**_:  “Proposals not found”	
    *    _**result**_: 	 no data changed



### Data listing (SPS API Plugin): 
 > ### find_proposals
 > ### list_proposals
 > ### list_voter_proposals

## 3.  Tests of transaction consistency.
       ...to be explicated...

## 4.  Load tests.
       ...to be explicated...