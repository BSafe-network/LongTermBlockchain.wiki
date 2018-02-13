# Table of Contents

- [Overview](#overview)
- [Scenario](#scenario)
- [Nodes](#nodes)
- [Network](#network)
- [Transaction](#transaction)
- [Procedure](#procedure)
- [Details](#details)
    - [Deploying Full Nodes](#deploying-full-nodes)
        - [Program](#bitcoin-program)
        - [Build](#bitcoin-build)
        - [Configuration](#bitcoin-configuration)
        - [Running](#bitcoin-run)
    - [Deploying SPV Nodes](#deploying-spv-nodes)
        - [Program](#bitcoinj-program)
        - [Build](#bitcoinj-build)
        - [Configuration](#bitcoinj-configuration)
        - [Running](#bitcoinj-run)
    - [Running txrelay](#running-txrelay)
    - [Confirming P2P Network Connection](#confirming-p2p-network-connection)
    - [Preparing Network Measurement](#preparing-network-measurement)
    - [Configuration of Mining](#configuration-of-mining)

# Overview

The goal of this experiment is to measure the performance of modified bitcoin with the functionality of long-term signatures.

Functionalities implemented are the following:

- Change of the hash function used in Proof of Work
- archiveHash
- Change of the key length of ECDSA used in transactions

# Scenario

- Preparing the following 3 blockchain networks, distributing blocks, and measuring the performance.
    - 1) Original version of BSafe.network
    - 2) BSafe.network + PoW Hash Changed
    - 3) BSafe.network + PoW Hash Changed + archiveHash enabled 
- Preparing the following 2 blockchain networks, distributing blocks and transactions by txrelay, and measuring the performance.
    - 4) Original version of BSafe.network
    - 5) BSafe.network + PoW Hash Changed + archiveHash enabled + ECDSA 384bit

# Nodes

- Deploy full nodes (bitcoind) and SPV nodes (bitcoinj) for each scenario.
- At least 2 full nodes and 1 SPV node are required.
- The number of nodes should be the same at all the networks (bsafenetlt1/2/3/4/5).

# Network

- bsafenetlt1: Original version of BSafe.network
- bsafenetlt2: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100
- bsafenetlt3: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100, appending archiveHash from the height of 200

# Transaction

- bsafenetlt4: Original version of BSafe.network with ECDSA 256bit transactions
- bsafenetlt5: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100, appending archiveHash from the height of 200, transactions with ECDSA 384bit

# Procedure

## Scenario 1) - 3)

1. [Deploy full nodes](#deploying-full-nodes)
    - performed by the administrator of each node (at least 2 nodes) 
2. [Deploy SPV nodes](#deploying-SPV-nodes)
    - performed by the administrator of each node (at least 1 node) 
3. [Confirm P2P Network Connection](#confirming-p2p-network-connection)
    - performed by the administrator of each node
4. [Prepare network measurement](#preparing-network-measurement)
    - performed by the administrator of each node
5. [Start mining](#configuration-of-mining)
    - performed by the administrator of the full nodes
6. Stop after the number of blocks reaches to 300.
7. Submit the results of network measurement
    - performed by the administrator of each node

## Scenario 4) - 5)

1. [Deploy full nodes](#deploying-full-nodes)
    - performed by the administrator of each node (at least 2 nodes) 
2. [Deploy SPV nodes](#deploying-SPV-nodes)
    - performed by the administrator of each node (at least 1 node) 
3. [Run txrelay](#running-txrelay)
    - performed by one administrator of all the nodes
4. [Confirm P2P Network Connection](#confirming-p2p-network-connection)
    - performed by the administrator of each node
5. [Prepare network measurement](#preparing-network-measurement)
    - performed by the administrator of each node
6. [Start mining](#configuration-of-mining)
    - performed by the administrator of the full nodes
7. Stop after the number of blocks reaches to 300.
8. Submit the results of network measurement
    - performed by the administrator of each node

# Details

<a name="deploying-full-nodes"></a>
## Deploying Full Nodes

This procedure will be performed by the administrator of each node.

The administrator deploys bitcoin (a modification to the original bitcoin).
The administrator sets the network name (bsafenetlt1/bsafenetlt2/bsafenetlt3/bsafenetlt4/bsafenetlt5) as an option,
and deploys the full nodes for each scenario.

<a name="bitcoin-program"></a>
### Program

- GitHub URL ( https://github.com/BSafe-network/LongTermBlockchain )
    - tag bsafe-long-term-20180130: BSafe.network + PoW Hash Changed + archiveHash enabled
        - bsafenetlt1: Original version of BSafe.network
        - bsafenetlt2: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100
        - bsafenetlt3: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100, appending archiveHash from the height of 200
    - tag bsafe-long-term-201802xx(TBD): BSafe.network + PoW Hash Changed + archiveHash enabled + ECDSA key length changed
        - bsafenetlt4: Original version of BSafe.network with ECDSA 256bit transactions
        - bsafenetlt5: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100, appending archiveHash from the height of 200, transactions with ECDSA 384bit

Programs included
- bitcoind
- bitcoin-cli

<a name="bitcoin-build"></a>
### Build

Extract the source code from GitHub

```
$ git clone https://github.com/BSafe-network/LongTermBlockchain.git
$ cd LongTermBlockchain
$ git checkout bsafe-long-term-20180130 # Use the latest version from the above tag
$ ./autogen.sh
$ ./configure
$ make
$ make install # optional
```
For more information, see https://github.com/bitcoin/bitcoin/blob/master/doc/build-unix.md

Option of the configure:

- --with-incompatible-bdb
    - If there is no existing data file using old bdb, it's easy to use a new version of bdb with this option.

<a name="bitcoin-configuration"></a>
### Configuration

Make directories for each instance
```
$ mkdir bsafenetlt1
```

Create bitcoin.conf
```
$ cat bsafenetlt1/bitcoin.conf
bsafenetlt1=1  # or bsafenetlt12 or bsafenetlt3 or bsafenetlt4 or bsafenetlt5
dnsseed=0
upnp=0

server=1
rpcallowip=0.0.0.0/0

rpcuser=user
rpcpassword=password
seednode=202.16.211.119 # IP address of the seed node
```

NOTE) The administrator should change the IP address of the seed node according to their environment.
The IP address of the seed node described here is the one of Toho University.

<a name="bitcoin-run"></a>
### Running

start bitcoind
```
$ LongTermBlockchain/src/bitcoind -datadir=bsafenetlt1
```

execute a command by bitcoin-cli
```
$ LongTermBlockchain/src/bitcoin-cli -datadir=bsafenetlt1 generate 1
```

The administrator creates a data directory and a configuration file.
```
$ mkdir bsafenetlt1
$ vi bsafenetlt1/bitcoin.conf
$ LongTermBlockchain/src/bitcoind -datadir=bsafenetlt1 --daemon
```

NOTE) Change bsafenetlt1 according to the network.

<a name="deploying-spv-nodes"></a>
## Deploying SPV Nodes

This procedure will be performed by the administrator of each node.

The administrator deploys bitcoinj (a modification to the original bitcoinj).
The administrator sets the network name (bsafenetlt1/bsafenetlt2/bsafenetlt3/bsafenetlt4/bsafenetlt5) as an option,
and deploys the SPV nodes for each scenario.

<a name="bitcoinj-program"></a>
### Program

- GitHub URL ( https://github.com/BSafe-network/LongTermBlockchain-SPV.git )
    - tag bsafe-long-term-20180126: BSafe.network + PoW Hash Changed + archiveHash enabled
        - bsafenetlt1: Original version of BSafe.network
        - bsafenetlt2: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100
        - bsafenetlt3: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100, appending archiveHash from the height of 200
    - tag bsafe-long-term-201802xx(TBD): BSafe.network + PoW Hash Changed + archiveHash enabled + ECDSA key length changed
        - bsafenetlt4: Original version of BSafe.network with ECDSA 256bit transactions
        - bsafenetlt5: Original version of BSafe.network until the height of 100, changing the PoW hash function from the height of 100, appending archiveHash from the height of 200, transactions with ECDSA 384bit

Programs included
- wallet-tool.jar
- txrelay.jar

<a name="bitcoinj-build"></a>
### Build

```
$ sudo apt-get install maven
```

Extract the source code from GitHub and expand

```
$ git clone https://github.com/BSafe-network/LongTermBlockchain-SPV.git
$ cd LongTermBlockchain-SPV
$ git checkout bsafe-long-term-20180126  # Use the latest version from the above tag
$ mvn package -DskipTests
```

<a name="bitcoinj-configuration"></a>
### Configuration

Use tools/target/wallet-tool.jar

#### Create the wallet
```
$ java -jar tools/target/wallet-tool.jar --net=BSAFENETLT1 --peers=202.16.211.119 create
```

NOTE) Change the option BSAFENETLT1 to BSAFENETLT2/BSAFENETLT3/BSAFENETLT4/BSAFENETLT5 according to the network.

After this command, wallet file is generated.

#### Synchronization of the chain
```
$ java -jar tools/target/wallet-tool.jar --net=BSAFENETLT1 --peers=202.16.211.119 sync
```

NOTE) Change the option BSAFENETLT1 to BSAFENETLT2/BSAFENETLT3/BSAFENETLT4/BSAFENETLT5 according to the network.

After this command, bsafenet.chain file is generated.

#### Display the status
```
$ java -jar tools/target/wallet-tool.jar --net=BSAFENETLT1 --peers=202.16.211.119 dump
```

NOTE) Change the option BSAFENETLT1 to BSAFENETLT2/BSAFENETLT3/BSAFENETLT4/BSAFENETLT5 according to the network.

<a name="bitcoinj-run"></a>
### Running

Create a data directory and run the following.
```
$ mkdir bsafenetlt1
$ cd bsafenetlt1
$ java -jar ../tools/target/wallet-tool.jar --net=BSAFENETLT1 --peers=202.16.211.119 create
$ java -jar ../tools/target/wallet-tool.jar --net=BSAFENETLT1 --peers=202.16.211.119 sync
```

NOTE) Change bsafenetlt1 according to the network.

<a name="running-txrelay"></a>
## Running txrelay (TBD)

This procedure will be performed by one administrator of all the nodes.

Run txrelay for bsafenetlt4 or txrelay for bsafenetlt5 (TBD).

<!--
Transfer transactions similar to transactions in the mainnet to the bsafenet by using tools/target/txrelay.jar.

- Start the bitcoind in the mainnet.
- Start the bitcoind in the bsafenet (The wallet and the rpc shall be enabled).

```
$ java -jar tools/target/txrelay.jar 192.168.1.1 8333 localhost 20002 user pass
```

Options are the address and the port (P2P) for the mainnet, the address and the port (P2P) for the bsafenet, rpc user name and rpc password.
-->

<a name="confirming-p2p-network-connection"></a>
## Confirming P2P Network Connection

This procedure will be performed by the administrator of each node.

```
$ LongTermBlockchain/src/bitcoin-cli -datadir=bsafenetlt1 getpeerinfo
```

NOTE) Change bsafenetlt1 according to the network.

If the administrator saves the result, a graph of the P2P network can be drawn later.
It is better to confirm it from time to time, for example, after restart.

<a name="preparing-network-measurement"></a>
## Preparing Network Measurement

This procedure will be performed by the administrator of each node.

Run the following script by cron every minute.
```
#!/bin/sh

DIR=".../bsafenetlt1"
CLI=".../LongTermBlockchain/src/bitcoin-cli -datadir=$DIR"

$CLI getblock `$CLI getbestblockhash` | jq -c . >>bestblock.log
$CLI getnettotals | jq -c . >>nettotals.log
$CLI getpeerinfo | jq -c . >>peerinfo.log
$CLI getnetworkinfo | jq -c . >>networkinfo.log
$CLI getinfo | jq -c . >>info.log
$CLI getmempoolinfo | jq -c . >>mempoolinfo.log
du -s --time $DIR >>datasize.log
```

NOTE) Change bsafenetlt1 according to the network.

After the experiments, the administrator submits all log files.

<a name="configuration-of-mining"></a>
## Configuration of Mining

This procedure will be performed by the administrator of each node.

```
$ LongTermBlockchain/src/bitcoin-cli -datadir=bsafenetlt1 generate 1 100000
```

NOTE) Change bsafenetlt1 according to the network.

The last option (here, 100000) is the range which the nonce will move.
The bigger this number becomes, the more the success probability of mining will be and the easier the mining will be.

The administrator runs this command at an appropriate interval by cron.
The mining speed will be change by the range which the nonce will move, the number of the nodes, and the interval of the mining (set by cron).
The administrator should adjust these parameters.
