SPS API plugin provides RPC api for creating, updating and querying worker proposals in STEEM. It provides following methods:

1. **create_proposal** - this method allows to create new proposal. 
This method expects following json structure as parameter:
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

Curl example:
`curl --data-binary '{"jsonrpc":"2.0","id":"2","method":"sps_api.create_proposal", "data" : {"creator":"blocktrades", "receiver":"treasury", "start_date":"2019-03-01T00:00:00", "end_date":"2019-04-01T00:00:00", "daily_pay":"1500.000 SBD", "subject":"this is subject", "url":"http://url.html"}}' http://127.0.0.1:8751`

2. **update_proposal_votes** - this method allows to vote on working proposals. Argument of this method is a json structure as follows:
```
{
  "voter" : "blocktrades", 
  "proposal_ids" : [1,2,3], 
  "approve" : false}
}
```

Curl example:
curl --data-binary '{"jsonrpc":"2.0","id":"2","method":"sps_api.update_proposal_votes", "data" : {"voter" : "blocktrades", "proposal_ids" : [1,2,3], "approve" : false}}' http://127.0.0.1:8751

3. **get_proposals** - this method allows to list all working proposal in the system. This method has no parameters, and returns a list of proposals as a list of structures from 1.

Curl example:
`curl --data-binary '{"jsonrpc":"2.0","id":"2","method":"sps_api.get_proposals"}' http://127.0.0.1:8751`

4. **get_voter_proposals**