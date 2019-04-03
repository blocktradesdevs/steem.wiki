**Abstract:** In this document we describe testing scripts for SPS.

# Prerequisites
In order for scripts to work on musy first download and install `steempy` library with support for SPS. One can download current version with git command:

`git clone git@github.com:blocktradesdevs/steem-python.git`

Then checkout `sps_support` branch with:

`git checkout sps_support`

Install the library:

`sudo python3 setup.py install`

# Python testing scripts
All scripts can be run in two modes. In the first mode user have to run steemd node by hand in the second the testing script will run selected node by itself, run the test and shutdown the node. For the second node to work one can set some parameters:

`--run-steemd` -- Path to steemd executable. Warning: using this option will erase contents of selected steemd working directory.

`--working_dir` -- Path to steemd working directory. Default is: `/tmp/steemd-data/`

`--config_path` -- Path to source config.ini file. Config file will be copied from locationg given in path to working dir. Default is set to `./steem_utils/resources/config.ini.in`.

## steempy_sps_tests.py
Script performs all available operations with SPS. This script will test: creating proposal, listing proposals in various ways, vote for proposal, list voters for given proposal, remove proposal and will test pagination algorithms.

Usage:
`./steempy_sps_tests.py creator receiver creator-priv-key`

Creator is a account name which will create test proposals, receiver is an account to receive funds from proposal. Creator-priv-key is a private key for creator account. 

## proposal_payment_distribution_test.py
Script will test payments for proposals. This test will: create testing accounts, each account will create one proposal, each account will vote for all proposals. Using debug node api blocks will be produced, payment for proposlas will be verified with expected value.

Usage:
`./proposal_payment_distribution_test.py creator treasury creator-priv-key`

Creator is a account name which will create test accounts, treasury is an account to pay for proposals. Creator-priv-key is a private key for creator account. 

## list_proposals_tests.py
Script will test various combinations of parameters for list_proposals operations. This test will: create proposals and will list_proposals in various ways using varying parameters.

Usage:
`./list_proposals_tests.py creator receiver creator-priv-key`

Creator is a account name which will create test proposals, receiver is an account to receive funds from proposal. Creator-priv-key is a private key for creator account. 

## id_collision_test.py
Manual test for ID collision in situation where several transactions are sent to different API nodes.

Usage:
`./id_collision_test.py <proposal creator> <proposal receiver> <creator private key> <api node 1> <api node 2> ... <api node N>`

For each API node a create_proposal transaction is created and then sent to all API nodes at once. Then API nodes are called for IDs of created proposals. IDs are listed in groups, grouped by API node. Then test waits 5 blocks and checks again for proposal IDs.
