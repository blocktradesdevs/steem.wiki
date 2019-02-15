SPS API plugin provides RPC api for creating, updating and querying worker proposals in STEEM. It provides following methods:

## **create_proposal** 
This method allows to create new proposal. Method expects following json structure as parameter:
```
{
  "creator":"blocktrades", 
  "receiver":"treasury", 
  "start_date":"2019-03-01T00:00:00", 
  "end_date":"2019-04-01T00:00:00", 
  "daily_pay":"1500.000 SBD", 
  "subject":"this is subject", 
  "url":"http://url.html"
}
```

Result of the call is a structure holding id of created proposal:
```
{
  "id" : id of the proposal
}
```

Curl example:
`curl --data-binary '{"jsonrpc":"2.0","id":"2","method":"sps_api.create_proposal", "data" : {"creator":"blocktrades", "receiver":"treasury", "start_date":"2019-03-01T00:00:00", "end_date":"2019-04-01T00:00:00", "daily_pay":"1500.000 SBD", "subject":"this is subject", "url":"http://url.html"}}' http://127.0.0.1:8751`

### **update_proposal**
This method is used to update selected fields of created proposal. Method expects following json structure as parameter:
```
{
  "id" : proposal id,
  "field_name" : name of the field for modification,
  "field_value" : new value for the field
}
```
Result of the call is a structure holding proposal data after modification:
```
{
  "id" : proposal id,
  "creator":"blocktrades", 
  "receiver":"treasury", 
  "start_date":"2019-03-01T00:00:00", 
  "end_date":"2019-04-01T00:00:00", 
  "daily_pay":"1500.000 SBD", 
  "subject":"this is subject", 
  "url":"http://url.html",
  "total_votes" : number of votes
}
```

Curl example: TODO

## **update_proposal_votes**
This method allows to vote on working proposals. Argument of this method is a json structure as follows:
```
{
  "voter" : "blocktrades", 
  "proposal_ids" : [1,2,3], 
  "approve" : false
}
```

Curl example:
`curl --data-binary '{"jsonrpc":"2.0","id":"2","method":"sps_api.update_proposal_votes", "data" : {"voter" : "blocktrades", "proposal_ids" : [1,2,3], "approve" : false}}' http://127.0.0.1:8751`

## **find_proposal**
This method allows to show proposal with given id. This method expects following json structure as parameter:
```
{
  "id" : id of the proposal
}
```

Result of the call is a structure holding proposal data with given id:
```
{
  "id" : proposal id,
  "creator":"blocktrades", 
  "receiver":"treasury", 
  "start_date":"2019-03-01T00:00:00", 
  "end_date":"2019-04-01T00:00:00", 
  "daily_pay":"1500.000 SBD", 
  "subject":"this is subject", 
  "url":"http://url.html",
  "total_votes" : number of votes
}
```

Curl example: TODO

## **list_proposals** 
This method allows to list all working proposal in the system. This method expects following json structure as parameter:

```
{
  "order_by" : results will be sorted by field name given with this parameter,
  "order_direction" : results can be sorted ascending and descending (direction_ascending, direction_descending)
  "active" : show results only with flag active set to (active == 1, inactive == 0, all == -1)
}
```

Result of the call is a vector of structures holding proposal data:
```
[{
  "id" : proposal id,
  "creator":"blocktrades", 
  "receiver":"treasury", 
  "start_date":"2019-03-01T00:00:00", 
  "end_date":"2019-04-01T00:00:00", 
  "daily_pay":"1500.000 SBD", 
  "subject":"this is subject", 
  "url":"http://url.html",
  "total_votes" : number of votes
}]
```

Curl example:
`curl --data-binary '{"jsonrpc":"2.0","id":"2","method":"sps_api.list_proposals","data":{"order_by":"creator", "order_direction":"direction_ascending","active":1}}' http://127.0.0.1:8751`

## 4. **list_voter_proposals**
This method allows to list all working proposals voted by `voter`. This method expects following structure as parameter:
```
{
  "voter" : "blocktrades",
  "order_by" : results will be sorted by field name given with this parameter,
  "order_direction" : results can be sorted ascending and descending (direction_ascending, direction_descending),
  "active" : show results only with flag active set to (active == 1, inactive == 0, all == -1)
}
```

Result of the call is a vector of structures holding proposal data:
```
[{
  "id" : proposal id,
  "creator":"blocktrades", 
  "receiver":"treasury", 
  "start_date":"2019-03-01T00:00:00", 
  "end_date":"2019-04-01T00:00:00", 
  "daily_pay":"1500.000 SBD", 
  "subject":"this is subject", 
  "url":"http://url.html",
  "total_votes" : number of votes
}]
```

Curl example:
`curl --data-binary '{"jsonrpc":"2.0","id":"2","method":"sps_api.list_voter_proposals", "data" : {"voter" : "blocktrades","order_by":"creator", "order_direction":"direction_ascending","active":1}}' http://127.0.0.1:8751`
