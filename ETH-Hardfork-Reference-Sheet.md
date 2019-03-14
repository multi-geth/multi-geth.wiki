# Ethereum (Foundation) Hardforks

https://github.com/ethereum/EIPs/search?q=Hardfork&unscoped_q=Hardfork

## Homestead
https://github.com/ethereum/EIPs/blob/master/EIPS/eip-606.md

Specification

- Codename: Homestead
- Activation:
  - Block >= 1,150,000 on Mainnet
  - Block >= 494,000 on Morden
  - Block >= 0 on future testnets
- Included EIPs:
  - [EIP 2](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-2.md) (Homestead Hard-fork Changes)
  - [EIP 7](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-7.md) (DELEGATECALL)
  - [EIP 8](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-8.md) (Networking layer: devp2p Forward Compatibility Requirements for Homestead)

# DAO
https://github.com/ethereum/EIPs/blob/ed621645c8f3bc5756492f327cda015f35d9f8da/EIPS/eip-779.md

## Tangerine Whistle
https://github.com/ethereum/EIPs/blob/a15edb61bbf564cfe61b3dcaa42150d6a93401c8/EIPS/eip-608.md

Specification

- Codename: Tangerine Whistle
- Aliases: EIP 150, Anti-DoS
- Activation:
  - Block >= 2,463,000 on Mainnet
- Included EIPs:
  - [EIP 150](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-150.md) (Gas cost changes for IO-heavy operations)

## Spurious Dragon
https://github.com/ethereum/EIPs/blob/a15edb61bbf564cfe61b3dcaa42150d6a93401c8/EIPS/eip-607.md

Specification

- Codename: Spurious Dragon
- Aliases: State-clearing
- Activation:
  - Block >= 2,675,000 on Mainnet
  - Block >= 1,885,000 on Morden
- Included EIPs:
  - [EIP 155](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-155.md) (Simple replay attack protection)
  - [EIP 160](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-160.md) (EXP cost increase)
  - [EIP 161](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-161.md) (State trie clearing)
    - replaces [#158](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-161.md), comment: https://github.com/ethereum/EIPs/issues/158#issuecomment-347024694
  - [EIP 170](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-170.md) (Contract code size limit)
    + core/vm: Make MaxCodesize non-retroactive: https://github.com/ethereum/go-ethereum/pull/15072


## Byzantium
https://github.com/ethereum/EIPs/blob/a15edb61bbf564cfe61b3dcaa42150d6a93401c8/EIPS/eip-609.md

Specification

- Codename: Byzantium
- Aliases: Metropolis/Byzantium, Metropolis part 1
- Activation:
  - Block >= 4,370,000 on Mainnet
  - Block >= 1,700,000 on Ropsten testnet
- Included EIPs:
  - [EIP 100](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-100.md) (Change difficulty adjustment to target mean block time including uncles)
  - [EIP 140](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-140.md) (REVERT instruction in the Ethereum Virtual Machine)
  - [EIP 196](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-196.md) (Precompiled contracts for addition and scalar multiplication on the elliptic curve alt_bn128)
  - [EIP 197](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-197.md) (Precompiled contracts for optimal ate pairing check on the elliptic curve alt_bn128)
  - [EIP 198](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-198.md) (Precompiled contract for bigint modular exponentiation)
  - [EIP 211](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-211.md) (New opcodes: RETURNDATASIZE and RETURNDATACOPY)
  - [EIP 214](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-214.md) (New opcode STATICCALL)
  - [EIP 649](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-649.md) (Difficulty Bomb Delay and Block Reward Reduction)
  - [EIP 658](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-658.md) (Embedding transaction status code in receipts)

EIP 609 "Hardfork Meta: Byzantium": https://github.com/ethereum/EIPs/blob/master/EIPS/eip-609.md

__Notes__

- ETH go-ethereum "v1.7.0 Megara": https://github.com/ethereum/go-ethereum/releases/tag/v1.7.0
- Rebranding Metropolis->Byzantium commit: https://github.com/ethereum/go-ethereum/commit/5bbd7fb390a539a7183bccc5f2b75b4e564ed398#diff-156efa78dc448fdfa68c12b1e83916c2
- Tracking through conversations, renames, and replacement EIPs<sup>[Appendix.Byzantium](#Appendix.Byzantium)</sup>


## Constantinople
https://github.com/ethereum/EIPs/blob/19bdaa2e50f364ca271f8b2996a6bf8f9afd1aaf/EIPS/eip-1013.md

Specification

- Codename: Constantinople
- Aliases: Metropolis/Constantinople, Metropolis part 2
- Activation:
  - Block >= ~~7,080,000~~ 7,280,000 on the Ethereum mainnet
  - Block >= 4,230,000 on the Ropsten testnet
- Included EIPs:
  - [EIP 145](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-145.md): Bitwise shifting instructions in EVM
  - [EIP 1014](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1014.md): Skinny CREATE2
  - [EIP 1052](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1052.md): EXTCODEHASH Opcode
  - [EIP 1234](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1234.md): Delay difficulty bomb, adjust block reward
  - ~~[EIP 1283](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1283.md): Net gas metering for SSTORE without dirty maps~~
    + This was canceled due to security concerns in implementation. See https://medium.com/ethereum-cat-herders/a-post-mortem-report-the-constantinople-ethereum-hard-fork-postponement-dd780d7ae63d for a full postmortem.

## Petersburg

> This fork deactivates EIP 1283. See Constantinople notes and references above for further detail.

- Codename: Petersburg
- Activation:
  - Block >= 7,280,000 on ETH mainnet
  - Block >= 4,939,394 on ETH testnet (Ropsten)


----

### Appendix.Byzantium

- EIP 98: Removal of intermediate state roots from receipts (#14750).
  + EIP 98 "Remove medstate from receipts": https://github.com/ethereum/EIPs/issues/98
  + ETH PR "core, ethclient: implement Metropolis EIP 98": https://github.com/ethereum/go-ethereum/pull/14750/files
    - [`config.IsMetropolis`](https://github.com/karalabe/go-ethereum/blob/50f71a5024ed1ab1b3bcb5667f39bc02cadbe0ce/core/state_processor.go#L108)
      + [`config.IsByzantium`](https://github.com/karalabe/go-ethereum/blob/master/core/state_processor.go#L105)
    - [`metropolisReceiptRLP`](https://github.com/karalabe/go-ethereum/blob/50f71a5024ed1ab1b3bcb5667f39bc02cadbe0ce/core/types/receipt.go#L102)
    - > [EIP #98 corresponds to #658. We will call PR #658 EIP #98 and incorporate EIP #98 changes into PR #658.](https://github.com/ethereum/EIPs/issues/98#issuecomment-318670322)
    - [Closing issue. Please direct discussion of EIP 98 to pull request 658 per 'this comment'.](https://github.com/ethereum/EIPs/issues/98#issuecomment-326594672)
        + ['this comment'](https://github.com/ethereum/EIPs/pull/658#issuecomment-326594093)
    - EIP 658 "Embedding transaction status code in receipts": https://github.com/ethereum/EIPs/pull/658

- Expanded by EIP 658: Embedding transaction return data in receipts (#15014).
  + ETH PR "core: add status as a consensus field in receipt": https://github.com/ethereum/go-ethereum/pull/15014/files
  + EIP 658: "Embedding transaction status code in receipts": https://github.com/ethereum/EIPs/pull/658

- EIP 100: Change difficulty adjustment to target mean block time including uncles (#14733).\
  + ETH PR 14733: "consensus/ethash, core: implement Metropolis EIP 100": https://github.com/ethereum/go-ethereum/pull/14733
  + EIP 100 "Change difficulty adjustment to target mean block time including uncles": https://github.com/ethereum/EIPs/issues/100
  
- EIP 198, EIP 212 (197) and EIP 213 (196): Precompiled contracts for modular exponentiation; elliptic curve addition, scalar multiplication and pairing (#14959, #14993).
  + ETH PR "core/vm: metropolis precompiles": https://github.com/ethereum/go-ethereum/pull/14959
    - EIP 197 "DRAFT: Precompiled contracts for pairing function check": https://github.com/ethereum/EIPs/issues/197
      + > Replaced by #212: https://github.com/ethereum/EIPs/issues/197#issuecomment-279394186
        - EIP 212 "Precompiled contract for pairing check.": https://github.com/ethereum/EIPs/pull/212
    - EIP 213 "Precompiled contracts for addition and scalar multiplication on the elliptic curve alt_bn128": https://github.com/ethereum/EIPs/issues/213
      + > "Replaces #196": https://github.com/ethereum/EIPs/pull/213#issue-105894869
  + ETH PR "core/vm, crypto/bn256: fix bn256 use and pairing corner case": https://github.com/ethereum/go-ethereum/pull/14993

- EIP 214 (116): Expanding the EVM with static contract calls (#14978).
  + ETH PR "core/vm: implement metropolis static call opcode": https://github.com/ethereum/go-ethereum/pull/14978
  + EIP 214 "New opcode: STATICCALL": https://github.com/ethereum/EIPs/pull/214
    - > "Replaces #116": https://github.com/ethereum/EIPs/pull/214#issue-105897195
      + EIP 116 "New opcode: STATIC_CALL": https://github.com/ethereum/EIPs/issues/116

- EIP 211: Expanding the EVM with dynamically sized return data (#14981).
  + ETH PR "core/vm: implement RETURNDATA metropolis opcodes": https://github.com/ethereum/go-ethereum/pull/14981
  + EIP 211 "Propose RETURNDATACOPY and RETURNDATASIZE.": https://github.com/ethereum/EIPs/pull/211 

- EIP 206 (140): Expanding the EVM with cheap state revertals (#14983).
  + ETH PR "core/vm: implement REVERT metropolis opcode": https://github.com/ethereum/go-ethereum/pull/14983
  + EIP 206: "REVERT instruction": https://github.com/ethereum/EIPs/pull/206
    - > "Replaces #140": https://github.com/ethereum/EIPs/pull/206#issue-104869591
      + EIP 140 "New opcode: REVERT ("cheap throw")": https://github.com/ethereum/EIPs/issues/140

- EIP 649: Delaying the difficulty bomb and reducing the block reward (#15028).
  - ETH PR "consensus, core, tests: implement Metropolis EIP 649": https://github.com/ethereum/go-ethereum/pull/15028
  - EIP 649 "EIP-649: Byzantium Difficulty Bomb Delay and Block Reward Reduction": https://github.com/ethereum/EIPs/pull/669
    - > Meta #609 (Byzantium). https://github.com/ethereum/EIPs/pull/669#issue-129915270
      + EIP 609 "Add meta EIP for Metropolis/Byzantium": https://github.com/ethereum/EIPs/pull/609
    - > Closes #186 (Replaced). https://github.com/ethereum/EIPs/pull/669#issue-129915270
      + EIP 186 "Reduce ETH issuance before proof-of-stake": https://github.com/ethereum/EIPs/issues/186
    - > Closes #649 (Implemented). https://github.com/ethereum/EIPs/pull/669#issue-129915270
      + EIP 649 "Metropolis Difficulty Bomb Delay": https://github.com/ethereum/EIPs/issues/649

- EIP 684: Preventing overwriting contracts (Byzantium prep) (#15039).
  - ETH PR "core, tests: implement Metropolis EIP 684": https://github.com/ethereum/go-ethereum/pull/15039
    + > [Note, this PR is retroactively activated for all past transactions too. Please take care reviewing it.](https://github.com/ethereum/go-ethereum/pull/15039#issue-137634094)
  - EIP 684 "Prevent overwriting contracts": https://github.com/ethereum/EIPs/issues/684
    + > [Currently this is not an issue because there is no way to create a contract with the same address twice without spending >2^80 computational effort to find an address collision, but with #86 this will change. Hence it is important to have correct behavior for this situation in the long term. This can be safely applied retroactively for simplicity, because currently creating a contract with the same address twice is computationally infeasible.](https://github.com/ethereum/EIPs/issues/684#issue-249664889)
      - EIP 86 "Proposed initial abstraction changes for Metropolis": https://github.com/ethereum/EIPs/issues/86
        + > [This document is outdated; see #208 for current details.](https://github.com/ethereum/EIPs/issues/86#issue-145324865)
          - EIP 208: "Abstraction of transaction origin and signature.md": https://github.com/ethereum/EIPs/pull/208
