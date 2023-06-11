https://github.com/remyroy/ethstaker/blob/main/merge-goerli-prater.md

https://someresat.medium.com/guide-to-staking-on-ethereum-ubuntu-lighthouse-773f5d982e03

geth --syncmode full --http --http.corsdomain "*" --http.api "admin,debug,txpool,personal,eth,net,web3" --maxpeers 1000 --cache 8192

for connect to geth from local network should add param --http.addr 0.0.0.0

geth.service

[Unit] Description=Go Ethereum Client - Geth (Goerli) After=network.target Wants=network.target

[Service] User=goeth Group=goeth Type=simple Restart=always RestartSec=5 TimeoutStopSec=180 ExecStart=geth
--http
--http.addr 0.0.0.0
--http.corsdomain "*"
--http.api "admin,debug,txpool,personal,eth,net,web3"
--maxpeers 1000
--cache 8192
--datadir /var/lib/goethereum
--metrics
--metrics.expensive
--pprof
--authrpc.jwtsecret=/var/lib/ethereum/jwttoken

[Install] WantedBy=default.target
дать права папке чтобы открыть sudo chmod 0777 keystore


--checkpoint-sync-url https://beacon:f0a9e4351d6740a49d19abdf2babe7a3@eth2-beacon-mainnet.infura.io



sudo journalctl -f -u geth.service -o cat | ccze -A sudo journalctl -f -u lighthousebeacon.service -o cat | ccze -A
sudo systemctl start lighthousebeacon.service sudo systemctl status lighthousebeacon.service





----------------------------------------------------
Restart lighthouse node on crash:
sudo systemctl stop lighthousebeacon
sudo bash -c "rm -r /var/lib/lighthouse/beacon/*"
sudo systemctl start lighthousebeacon


install last rust version:
rustup update stable

how update v3.2.1 to v4.1.0:
delete folder /usr/local/bin/lighthouse
download v4.1.0, unpackage, copy to this folder

sudo bash -c "rm -r /var/lib/lighthouse/beacon/*"

start service 

----------------------------------------------------

JSON
localhost:8545
{
	"jsonrpc":"2.0",
	"method":"eth_getBalance",
	"params":[
		"0xFBb1b73C4f0BDa4f67dcA266ce6Ef42f520fBB98", 
		"latest"
	],
	"id":1
}

----

`
{
	"jsonrpc":"2.0",
	"method":"eth_syncing",
	"params":[],
	"id":1
}
`
----
`
{
	"jsonrpc":"2.0",
	"method":"net_peerCount",
	"params":[],
	"id":1
}
`
-------------
`
{
    "jsonrpc":"2.0",
    "method":"eth_accounts",
    "params":[],
    "id":1
    }
`
-------------
`
{
    "jsonrpc":"2.0",
    "method":"shh_newIdentity",
    "params":[],
    "id":1
    }
`



![image](https://github.com/mathewsun/nodes_wiki/assets/2837780/2ca5ff60-a519-4e4a-a876-e1377441c439)






























