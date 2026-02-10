# Fungible Asset transfer

Fungible assets are always managed and transfered between Asset Wallets, which reside on the Blockchain Core.

Each wallet has its own settings, such as owner and delegates, and security thresholds that require specific user authentication when 

Steps for Transfer (origin wallet id, destination wallet id, amount):

1. Check transaction creator is allowed to operate with origin wallet;
2. Check origin wallet balance is higher to desired amount;
3. Check origin wallet security settings:
   - If identity verification is required, create a nonce challenge and return to sender. Put transfer operation in PENDING_VERIFICATION state;
   - If user validation is not required, go ahead to step 4
4. If auto-accept transfers requirements are met (e.g. it is set to ‘anybody’ or creator is in contact list), perform balance transfer and put transfer in COMPLETED state;
5. Otherwise, perform balance transfer and emit event for the beneficiary to accept the transfer. In the meantime, put transfer in PENDING_ACCEPTANCE

```plantuml
 @startuml
title Asset Transfer flow
actor "Sender" as Sender
participant "Sender Agent" as SA
participant "Core Gateway" as CG
participant "Asset Transfer Contract" as BTC
participant "Receiver Agent" as RA
actor "Receiver" as Receiver

Sender -> SA: Select balance transfer \nfrom a wallet to another
SA -> CG: Asset Transfer Request \n(src wallet, dest wallet, amount)
CG -> BTC: Tx (CreateBalanceTransfer, \nsrc wallet, dest wallet, amount)
BTC -> BTC: Check conditions

alt  Identity Verification Required
CG  <-- BTC : Rx: PENDING_VERIFICATION. Challenge code
SA  <-- CG : Response: PENDING_VERIFICATION. Challenge code
...
note over SA
Identity Verification flow
including challenge code as nonce
end note
...
SA -> CG: Update Asset Transfer
CG -> CG: Verify VC
CG -> BTC: Update Asset Transfer
end
BTC -> BTC: Complete balance transfer

alt Receiver acceptance required
CG <-- BTC : Rx: PENDING_ACCEPTANCE
BTC -> CG: Emit event: asset transfer request
CG -> RA: Event: Asset transfer request
RA -> Receiver: Notification: Asset transfer request
Receiver <-- RA: Accept transfer
CG <- RA: Update Asset Transfer
CG -> BTC: Update Asset Transfer
CG  <-- BTC : Rx: PROCESSING
RA  <-- CG : Response: PROCESSING
else
CG  <-- BTC : Rx: PROCESSING
SA  <-- CG : Response: PROCESSING
end
BTC -> CG: Emit event: asset transferred
CG -> RA: Event: Asset Transferred
CG -> SA: Event: Asset Transferred
RA -> Receiver: Notification: Asset transferred
SA -> Sender: Notification: Asset transferred


@enduml
```