Starts with the Oracle announcement
- contains information to create the locking points

Three locking points k1, k2, and k3.

Alice and Bob each have a payment secret and a public payout hash

Alice blinds the locking points

Alice constructs the payout structure
- encodes public hash with weight
- Alice - Alice public payout hash || 1
- Bob - Bob public payout hash || 1
- Split - Bob || 1 || Alice || 1
- Pair each of these with a blinded locking point
- combine this with the timeout branch to create a merkle root  

Oracle reveals locking secret

## DLC Secrets

Each proof in a DLC will have a a DLC secret as defined in [nut-dlc](https://github.com/cashubtc/nuts/blob/a86a4e8ce0b9a76ce9b242d6c2c2ab846b3e1955/dlc.md)

## DLC Funding

1. participants create proofs (mint or swap) that have the DLC secret kind
- commit funds to a specific dlc
2. untrustred funder collects these proofs from all participants

### Funding token
I think there is one of these for each participant and they contain the above DLC proofs
- locked using a [SCT](https://github.com/cashubtc/nuts/blob/a86a4e8ce0b9a76ce9b242d6c2c2ab846b3e1955/sct.md#SCT)
Two spending conditions:
- DLC secret
- backup secret (optional for now) (used for reclaiming if the funder fails at their job)

#### Conditions:
- funder can only use this for funding a dlc with the matching root
- total must meet funding amount

### Registering DLC with mint

- POST /v1/dlc/fund `PostDlcRegistrationRequest`
- get back an error and resolve the dispute
- `200 OK` from mint with funding proof (optional for now)

#### Funding proof
Includes a signature from the mint that can be used to prove to all DLC participants this dlc is funded

### Settling the DLC

- oracle published attestation revealing scalar `ki` where `Ki = ki * G`
- DLC particpants compute `ki_`
- POST `/v1/dlc/settle`

### Claiming Payouts

- `POST /v1/dlc/payout` with the `dlc_root`, `outputs` (their claimed money), and ?proof? they can claim. The payout pubkey has to be in the dlc's payouts and needs a signature
 
How to sign for that pubkey? What is that pubkey? Is that `Ki`?

