This wiki will present way of using two new cli_wallet functions for worker proposal purpose.

**0. Introduction.**

A worker proposal system allows Steem users to publicly propose work that they are willing to do in exchange for pay. More info about Worker proposal is on https://steemit.com/blocktrades/@blocktrades/proposing-a-worker-proposal-system-for-steem

**1. Cli wallet proposal function description.**

To handle worker proposal, there have been added two new functionalities in cli_wallet : 
* **create_proposal** - this call will create new proposal,
* **update_proposal_votes** - this call will update already existing worker proposals,

Both functions will be available in interactive mode. 

**2. Cli wallet proposal function usage.**

Below shall be described usage examples of new functions. 

**2.1 Usage example of _create_proposal_.**

Syntax is as follows : 

*   **create_proposal** creator receiver start_date end_date daily_pay subject url

where : 
  * **create_proposal** - function call name,
  * **creator** - account that create the proposal,
  * **receiver** - account that will be funded,
  * **start_date** - start date of proposal,
  * **end_date** - end date of proposal,
  * **daily_pay** - the amount of SBD that is being requested to be paid out daily,
  * **subject** - briefly description of proposal of its title,
  * **url** - link to page with description of proposal.

Usage example :

_create_proposal "blocktrades" "treasury" "2019-03-01T00:00:00" "2019-04-01T00:00:00" "1500.000 SBD" "this is subject" "http://url.html"_

_create_proposal "blocktrades" "blocktrades" "2019-03-01T00:00:00" "2019-04-01T00:00:00" "1600.000 SBD" "hello" "http://url2.html"_

_create_proposal "blocktrades" "null" "2019-03-01T00:00:00" "2019-04-01T00:00:00" "1700.000 SBD" "hello" "http://url3.html"_

_create_proposal "blocktrades" "ann17" "2019-03-01T00:00:00" "2019-04-01T00:00:00" "1800.000 SBD" "hello" "http://url4.html"_

Please notice, that in `Testnet` mode, `SBD` asset should be changed to `TESTS`. 

**2.2 Usage example of _update_proposal_votes_.**

Syntax is as follows : 

*   **update_proposal_votes** voter [set of worker_proposal_id] approve

where:
  * **update_proposal_votes** - function call name,
  * **voter** - voiting account,
  * **[set of worker_proposal_id]** - array with proposal ids,
  * **approve** - set if proposals should be approved or not.

Usage example :

_update_proposal_votes "jack789" [3,67,44,1] true_

_update_proposal_votes "jack789" [1] false_

**2.3 Common requirements.**

All arguments in _create_proposal_ and _update_proposal_votes_ are required. If there will be not enough arguments wallet will display error message and no action will be performed.