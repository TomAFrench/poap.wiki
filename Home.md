This auto check-in model works on a modified versions of the POAP protocol with some minor changes

## How does a claim work?

POAP attestation protocol works by deploying a signer in the venue of the event. The signer is to be deployed on an private ip, that's only accessible by those who are on the local wifi network. Thus, if you can reach the signer, that "attests" that you are on the venue for that event.

**Setup:**

1. Event organiser connects to location wifi and sets up the [`signer`](https://github.com/TomAFrench/poap/tree/dev/signer). They enter an event contract address (`event_addr`) and a private key which is listed as an admin for that address (`admin_pk`) (This private key does not need funds and can be set up before and burnt after the event)
2. The `signer` will make a call to the  [`server`](https://github.com/TomAFrench/poap/tree/dev/server) passing its local ip address (`local_ip`) and `event_addr` which are signed by the `admin_pk`.
3. The `server` verifies `admin_pk` against the event contract to check its admin status. If it is an admin then it updates a record on the backend with `local_ip`.

The signer is now ready to accept check-ins

**Checking in:**

1. The user enters the claim url on the client app: `https://checkin.kickback.events/claim/{my-event}`
2. The client app obtains the _signer ip_ from the _backend api_; and tests it can connect to it. (subject to change)
3. The client app obtains the user's _address_ from the user's wallet (Metamask for example)
4. The client app asks the user to signed a claim request made up of the event contracts and user's addresses.
5. The client app sends the claim request to the signer. 
6. The signer service receives the claim request, validates it's for the correct event and the user is registered for the event. If so, then it cryptographically signs the request with an admin key to make a receipt.

Now that the receipt has the signature of both parties, it acts as a proof of attendance.

This receipt is then shared between several parties:

1. The signer sends the receipt to the Kickback servers so that the user is marked as checked in on the website.
2. The signer also saves a local copy of the receipt in case Kickback is uncontactable.
3. The signer sends a copy of the receipt back to the user so that they can verify that they have been correctly checked in.


The fact that this message has been signed by both parties proves that the user and admin have met. (Attacks described below)

**After event:**

1. Event admin goes to `kickback.events/event/[event_addr]/admin` where they can query the received attendance proofs.
2. Event admin submits addresses to contract as currently.

## Why should I track attendance like this?

**Strengths:**

- No specialised equipment
- Users can verify their proof of attendance instantly
- Fits into current check-in flow

**Weaknesses:**

- Malicious event admins who allows remote connections to `signer` could allow non-attending users to gain proof of attendance. (Same as currently)
- A remote user could remotely check in with a colluding person present at the event making calls to `signer` and passing the response back to the user to be signed and submitted. **Could maybe be mitigated with a TOTP solution al a [NukeManDan's solution](https://github.com/NukeManDan/kickback-checkin-display)** 
- Still possible for admins to maliciously omit addresses from submission to contract (although Kickback/users would have proof of this) **Can be fixed with smart contract changes as below**.

### Notes:

- The `server` needn't store `local_ip` if the event organiser uses a simple qr code to direct the users to this address. (however it is needed for a check in button on the website)
- With smart contract changes `server` can be removed entirely by allowing users to directly submit proofs to the event contract.