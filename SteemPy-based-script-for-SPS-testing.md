On this page one can find documentation of steempy based script for Steem Proposal System testing. Script is located in `python_scripts/tests/steempy_sps_tests` directory. 

This script is a command line tool with following options:
```
2019-03-11 19:08:08,244 - SPS Tester via steempy - INFO - Performing SPS tests
usage: steempy_sps_tests.py [-h] [--node-ip NODE_IP] [--node-port NODE_PORT]
                            [--no-erase-proposal]
                            account wif

positional arguments:
  account               Account to create proposals with
  wif                   Private key for accout for proposal generation

optional arguments:
  -h, --help            show this help message and exit
  --node-ip NODE_IP     IP address of steem node
  --node-port NODE_PORT
                        Steem node port
  --no-erase-proposal   Do not erase proposal created with this test
```

Usage is very simple, just set your own parameters and script will:
1. Create proposal.
2. List proposal.
3. Vote for proposal.
4. Delete created proposal.

On each step assert functions are evaluated. In case of error there will be a message printed on screen.