SPS operations in transactions that are signed and broadcast by the wallet. 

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

## **remove_proposal**
TODO