# Source snapshot

This book was built from the following commit of [bitcoin/bips](https://github.com/bitcoin/bips). Closed and withdrawn proposals are omitted so the book stays readable. If something here disagrees with upstream, upstream wins.

```
commit 0eb2775bd8fffe05fabc61a6a263db0f9f503a1a
Author: Sivaram <siv2ram@gmail.com>
Date:   Tue Dec 8 01:52:33 2026 +0530

    BIP445: FROST Signing Protocol for BIP340 Signatures (#2070)
    
    * Add BIP FROST Signing for Schnorr threshold signatures
    
    * bip-frost-signing: fix typos, preamble, and title
    
    * python: update secp256k1lab & remove the stub file
    
    * bip-frost-signing: fix formatting and explain more
    
    * python: add license file and re-write to error msg
    
    * bip-frost-signing: add info about OP_CHECKSIGADD and minor edits
    
    * rename bip-frost-signing to bip-0445
    
    Also, add minor fixes in the preamble of the BIP
    
    * python: blame by index, and fix test vector bug
    
    * readme: fix ci failure after rebase
    
    * bip, python: address review comments
    
    - bind signer_ids to det_nonce_hash
    - raise only value erros inside validate_signers_ctx
    - fix spec vs python mismatch, and some typos
    
    * bip, python: refine spec wording, sync reference code and test vectors
    
    * bip, python: support multiple (t, n) vector configs
    
    Also, addressed review comments
    
    * bip: mandate ValidateSignersCtx, and remove inconsistent blame phrase
    
    * bip text: fix optional feature wording
    
    * bip, python: refine spec wording, rename thresh_pk to thresh_pk_xonly, sync vectors
    
    * bip, python: prefix noncecoef hash input with the signer count
    
    * bip, python: replace SignersContext with ThresholdInfo, make session pubshares optional, cap n at 128
    
    * bip, python: add ThresholdInfo vectors and harden nonce derivation
    
    - Add test vectors for ValidateThresholdInfo and the n <= 128 bound
    - DeterministicSign: derive the nonce from the possibly negated secret
      share, and length-prefix aggothernonce in the nonce hash input
    - NonceGen: add optional signer_id (mandatory in CounterNonceGen)
    - Rename my_id to signer_id in Sign, DeterministicSign and
      PartialSigVerifyInternal, and in the test vectors
    - Cite the polynomial-time LDVR attack for large n
    - Regenerate affected test vectors (0.11.0 to 0.12.1)
    
    * bip, python: sync v0.13.0 and v0.14.0 (share negation in noncecoef, aggothernonce decoding fix, length checks)
```
