### Connect Beacon Extension, disconnect and connect to Kukai

1. open walletbeacon.io
1. Select "Connect Beacon"
1. Beacon modal opens. Select "Beacon Extension"
1. "Confirm" Permission Request in Beacon Extension
1. walletbeacon.io receives permission granted request
1. Select "Done"
1. Load Accounts on walletbeacon.io
1. "Remove" the active account
1. Select "Connect Beacon" again
1. Beacon modal opens. Select Kukai
1. "Confirm" Permission Request in Kukai
1. walletbeacon.io receives permission granted request
1. Select "Done"

### Connect Beacon Extension & sign normal transfer

1. open walletbeacon.io
1. Select "Connect Beacon"
1. Beacon modal opens. Select "Beacon Extension"
1. walletbeacon.io receives permission granted request
1. Select "Done"
1. Create Operation request on walletbeacon.io with the following content
```
[
    {
      "kind": "transaction",
      "amount": "1",
      "destination": "tz1Mj7RzPmMAqDUNFBn5t5VbXmWW4cSUAdtT"
    }
]
```
1. Select "Custom Tezos Operation"
1. "Confirm" operatin in Beacon Extension
1. walletbeacion.io receive "operation broadcasted"
1. transaction is included on the blockchain

### Connect Kukai & sign normal transfer

1. open walletbeacon.io
1. Select "Connect Beacon"
1. Beacon modal opens. Select "Kukai"
1. walletbeacon.io receives permission granted request
1. Select "Done"
1. Create Operation request on walletbeacon.io with the following content
```
[
    {
      "kind": "transaction",
      "amount": "1",
      "destination": "tz1Mj7RzPmMAqDUNFBn5t5VbXmWW4cSUAdtT"
    }
]
```
1. Select "Custom Tezos Operation"
1. "Confirm" operatin in Kukai
1. walletbeacion.io receive "operation broadcasted"
1. transaction is included on the blockchain