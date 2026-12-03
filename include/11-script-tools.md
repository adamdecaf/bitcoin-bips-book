# Scripts, Miniscript, and Policy

The last chapter is the practical layer on top of script: how wallets build standard multisig, how they sort keys and inputs so two implementations produce the same transaction, how a sender asks for replace-by-fee, how a presigned transaction leaves a hook for fee bumping, and how a descriptor wallet describes a whole policy instead of a single script.

BIP 11 is M-of-N standard transactions, the original multisig that P2SH later made usable. BIP 67 sorts the public keys so two wallets independently derive the same P2SH address. BIP 69 sorts inputs and outputs lexicographically so a transaction has a canonical order. BIP 125 is opt-in full replace-by-fee — the signal that a transaction may be replaced with a higher fee. BIP 433 is Pay to Anchor, the keyless output that lets anyone bump a presigned transaction with CPFP — the other half of fee bumping, and the pattern Lightning and other layer 2 systems lean on.

BIP 388 sits at the end. Wallet policies are how a descriptor wallet talks about accounts, change, and multisig templates as one object. Descriptors themselves live in the earlier chapter; I did not repeat BIP 380 here.

Miniscript, BIP 379, is now deployed and lives at the end of the descriptors chapter, because descriptors are what carry it. Go back to it when you want the structured language that sits between a policy and a script.

In this chapter:

- BIP 11 — M-of-N Standard Transactions
- BIP 67 — Deterministic P2SH multisig through public key sorting
- BIP 69 — Lexicographical Indexing of Transaction Inputs and Outputs
- BIP 125 — Opt-in Full Replace-by-Fee Signaling
- BIP 433 — Pay to Anchor (P2A)
- BIP 388 — Wallet Policies for Descriptor Wallets
