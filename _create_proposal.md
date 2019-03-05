# create_proposal method test scenario

## (missing, unexpected, inconsistent data entries)

### 1. Initial conditions:

* test creator e.g.   : “blocktrades” created/exists
* test receiver e.g. : “treasury” cretaed/exists

### 2. Expected data structure and types:
 {
   "creator":      string, 

   "receiver":    string, 

   "start_date": date iso string, 

   "end_date":  date iso string, 

   "daily_pay":  asset, 

   "subject":      string, 

   "url":             string (permlink)
 }

### 3. Expected data example:
{
  "creator":"blocktrades", 

  "receiver":"treasury", 

  "start_date":"2019-03-01T00:00:00", 

  "end_date":"2019-04-01T00:00:00", 

  "daily_pay":"1500.000 SBD", 

  "subject":"this is subject", 

  "url":"http://url.html"
}


### [4. Test cases:](_create_proposal_cases)