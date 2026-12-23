# Tamarin model: first contact with out-of-band binding confirmation (OBC)

This repository contains the Tamarin model accompanying the paper
*Peer DIDs for Interoperable End-to-End Encrypted Messaging*
(R. Rhouma, D. A. Cordova Morales, A. S. Wazan).

## Context

The paper proposes an architecture for first contact between users of different messaging
providers. Alice looks up Bob by phone number; Bob's provider (RP) returns the peer DID registered
for that number, and Alice verifies Bob's keys against the DID. To avoid trusting RP for the binding
between the phone number and the DID, Alice sends an encrypted challenge by SMS to Bob's number, and
Bob's wallet signs it in his approval of the contact request.

The model (`obc_first_contact.spthy`) checks that this out-of-band binding confirmation works:
when Alice accepts a DID for Bob's phone number, it is the DID that the owner of that number
registered, even if RP is malicious, unless SMS for Bob's number are also compromised.

## Expected results

Running

```bash
tamarin-prover --prove obc_first_contact.spthy
```

with Tamarin 1.10.0 and Maude 3.5 gives (about 11 s):

```
executable (exists-trace): verified (11 steps)
key_binding (all-traces): verified (21 steps)
bob_approved (all-traces): verified (32 steps)
two_channels (all-traces): verified (27 steps)
challenge_secret (all-traces): verified (5 steps)
session_key_secret (all-traces): verified (21 steps)
attack_when_both_compromised (exists-trace): verified (16 steps)
```

| Lemma | Meaning |
|---|---|
| `executable` | An honest run completes (sanity check). |
| `key_binding` | If Alice accepts a DID for Bob's number, the owner of that number registered it, even with a malicious RP, unless Bob's SMS were compromised. |
| `bob_approved` | The owner of Bob's number approved this very request (same `q`, same `h`, Alice's phone number). |
| `two_channels` | Breaking key binding requires both a malicious RP and a compromised SMS channel. |
| `challenge_secret` | The challenge `n` stays secret unless Bob's SMS are compromised. |
| `session_key_secret` | The session key of an accepted run stays secret. |
| `attack_when_both_compromised` | "verified" here means an attack **was found**, as expected: with both channels compromised, the adversary can answer in Bob's place. |
