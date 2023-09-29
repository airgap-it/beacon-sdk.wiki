## 28. September 2023

### WC2 integration updates

- All issues addressed that were open, waiting for further feedback from Kukai

### Discussion of new tickets

- Beacon UI (mobile) https://github.com/airgap-it/beacon-sdk/issues/594
    - Idea: Load list of wallets dynamically from registry
    - Idea: Use Universal links? Would allow for better onboarding, like Trust Wallet
    - QR codes should be shown as well
    - Decision: Wallet specific deeplinks should be used on Android instead of generic Tezos deeplink

- Show fewer wallets https://github.com/airgap-it/beacon-sdk/issues/595
    - People agree that disallowing wallets is not great
    - Capabilities would be the solution (only show wallets that support a feature, but automatically activate once a new wallet supports it)
    - One possible solutions:
        - Grey out disabled wallets
        - Add a “force” option that still allows users to use it
        - Add a reason why wallets are disabled

- WC2 Errors https://github.com/airgap-it/beacon-sdk/issues/596
    - Add to docs
    - Add existing mapping feature from Beacon to Beacon Docs (error code => human readable errors)

 - Updates on high level roadmap from Beacon

### Discussions

- Matrix 2.0 was released, maybe this can bring improvements to the network
    - Go implementation with better performance

- MetaMask
    - Add Ghostnet? => At least make it fail

- Sign in with Tezos => Investigate Domain binding. WC2 supports it, Beacon does not. Maybe Proof of Event implication?

### Action Points
- [ ] WC2 merge everything, test happy path, share URL with Kukai, release npm beta
- [ ] Share “events” PR / docs with taquito team
- [ ] Check go implementation of matrix node
- [ ] Ticket support in Beacon - coordinate with Taquito
- [ ] Investigate Domain Binding
- [ ] Add high level issues go GitHub
- [ ] Update tickets with what we discussed today