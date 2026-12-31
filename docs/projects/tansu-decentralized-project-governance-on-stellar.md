---
title: "Tansu - Decentralized project governance on Stellar"
canonical_id: daoip-5:scf:project:tansu_-_soroban_versioning
parent: Public Good Projects
proposal_issue: 105
proposer: tupui
category: "Governance Tools"
budget: "$50,000 in XLM"
health_endpoint: https://app.tansu.dev
---

# Tansu - Decentralized project governance on Stellar

<!-- markdownlint-disable MD036 -->

_Tansu provides cryptographic proof of code integrity and transparent governance for open-source
projects._

<!-- markdownlint-enable MD036 -->

|                         |                                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------------- |
| **Category**            | Governance Tools                                                                                   |
| **Website**             | <https://tansu.dev>                                                                                |
| **Repository**          | <https://github.com/Consulting-Manao/tansu>                                                        |
| **Membership**          | <https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV>     |
| **CI and releases**     | <https://radicle.network/nodes/radicle.consulting-manao.com/rad:z3ED6BrnmzhAEy7tuYggC9u4mZ1PD>     |
| **First Released**      | October 2025                                                                                       |
| **Intake**              | <https://github.com/SCF-Public-Goods-Maintenance/scf-public-goods-maintenance.github.io/issues/88> |
| **Budget Requested**    | $50,000                                                                                            |
| **Maintenance Reserve** | $12,000                                                                                            |
| **Other**               | $38,000                                                                                            |

## Project Description

<!-- markdownlint-disable MD034 -->

Tansu is a governance and versioning layer for open source projects, built on the Stellar blockchain.
It brings transparency, security, and decentralized decision-making to software development by
combining on-chain project tracking, a powerful voting platform, and a flexible membership system. It
integrates well with the Neural Quorum Governance score making it a great tool for the Stellar
community. It is the first platform to offer anonymous voting on Stellar.

<!-- markdownlint-enable MD034 -->

## Team & Experience

<!-- markdownlint-disable MD034 -->

It's been mostly me, Pamphile Tupui Roy [LinkedIn](https://www.linkedin.com/in/tupui). I am a Pilot
and delegate. I have contributed to the Stellar developer documentation, helped with hackathons and
participated in multiple Stellar Enhancement Proposals (co-authored SEP-52 and SEP-53). I am also
active in the Python sphere, acting as maintainer of SciPy (2M+ daily downloads) and SALib, and
serving on the Scientific Python Steering Committee. I know what it means to develop open source
solutions, what backward compatibility and maintenance truly mean.

I have been working on Tansu in my free time since around May 2024. I got some help there and there
from friends and hired a few people along the years mostly to do frontend related tasks.

Now, I am a Principal Engineer at [The Aha Co](https://www.theaha.co/)
([GitHub](https://github.com/theahaco) | [LinkedIn](https://www.linkedin.com/company/aha-labs-dev)).
We are advising many projects on Stellar as an official integration partner as well as part of the
architect program. We are more than 15 devs and still growing strong. Depending on the task, I will
leverage 1 to 2 people from the team. Mostly, but not limited:

- Chad Ostrowski ([GitHub](https://github.com/chadoh),
  [LinkedIn](https://www.linkedin.com/in/chadoh), Discord @chadoh) on the architecutre and general
  flow.
- Willem Wyndham ([GitHub](https://github.com/willemneal),
  [LinkedIn](https://www.linkedin.com/in/willem-wyndham), Discord `@sirwillem`), to review my work on
  smart contracts.
- Hugo Heer ([GitHub](https://github.com/hugo-heer),
  [LinkedIn](https://www.linkedin.com/in/hugo-heer-b29a0419b)), a frontend guru.

<!-- markdownlint-enable MD034 -->

## Retroactive Impact

<!-- markdownlint-disable MD034 -->

In Q4 2026, the Public Goods Award moved to mainnet. Stellar Pilots voted anonymously with
NQG-weighted ballots on the `stellarpgq4` project of the mainnet contract. 23 projects were approved
for a total of $581,100, with a median ask of $20,000. 28 Pilots voted, with a median of 20 voters
per proposal. Across the three rounds held on Tansu, $1,485,100 was approved: $451,000 in Q2,
$453,000 in Q3 and $581,100 in Q4.

The membership of the Stellar community went to mainnet on 20 October as
[Stroopies](https://stroopies.org): a soulbound membership with verified Discord, GitHub and email.
Promotions are voted by the Pilots on Tansu, and the round's project takes its voting power from the
membership contract, which serves the NG scores of a contract we operate.

Version 3 of the Tansu contract went live on mainnet on 5 October, with a separate executor for
proposal outcomes, and version 4 on 15 November. A maintainer can veto a proposal, which only rejects
it. Ballots are temporary entries, so a proposal takes up to 1,000 votes. Since then, a proposal can
also be executed early once a quorum of maintainers voted, and a vote can carry a comment. Both wait
for the next release.

Releases moved to Radicle. A release is built in a pinned container, checked as a Radicle job,
tagged, published on Radicle with its artifacts and registered on the Stellar Registry. Radicle is
also the CI: the only GitHub workflow left is the SBOM that PG Atlas reads.

The dApp was redesigned on a design system of its own: tokens and fonts, a kit of controls, dark
mode, and new project, proposal and member pages. The upload worker was hardened: it pins files only
for a transaction that landed, checks every block it stores, and limits uploads per account. A
security policy and `security.txt` are published.

Part of the quarter went to work that was not planned: NQG was reworked as NG, a contract of our own
whose scores operators set, the Public Goods round moved onto it, Stroopies got its art, its
operators and encrypted trust lists, and we set up a self-hosted Radicle CI node with Ansible, shared
with other projects through `radicle-ci-cd`.

I kept taking part in the Drips Waves. Fifteen `Stellar Wave` issues were closed this quarter, 62 in
total.

<!-- markdownlint-enable MD034 -->

## Past Deliverables

<!-- markdownlint-disable MD034 -->

### 2026 Q4

| Budget allocation | Reserved | Actual  |
| ----------------- | -------- | ------- |
| Maintenance       | $12,000  | $30,000 |
| Other             | $38,000  | $20,000 |

#### Q4 D1: Public Goods Award

Proof of completion:

- Q4 round on mainnet: [`stellarpgq4`](https://app.tansu.dev/project/?name=stellarpgq4&tab=proposals)
  on the mainnet contract
  [`CDXINK2T3P46M4LWK35FVIXXHJ2XHAS4FOVCGVPJ63YV5OVTM24IY5BI`](https://stellar.expert/explorer/public/contract/CDXINK2T3P46M4LWK35FVIXXHJ2XHAS4FOVCGVPJ63YV5OVTM24IY5BI).
  24 anonymous proposals, created on 21 and 22 October. Voting ended on 28 and 29 October and the
  proposals were executed on 30 October and 2 November: 23 approved, one cancelled. 23 projects
  approved for $581,100, median ask $20,000 (from $6,600 to $50,000), 28 Pilots voting with a median
  of 20 per proposal. Mainnet transactions: the project registered on 19 October
  [`a6590ea9…`](https://stellar.expert/explorer/public/tx/a6590ea9edc8fafb8c1233015a2523617df152c2532d42f4d3f39fabdc87189d),
  the first proposal created
  [`c2d59a80…`](https://stellar.expert/explorer/public/tx/c2d59a8037abffbae01d00abb2c78449e395eb24291cf96ce81e41af442a0c18),
  the first vote on it
  [`00fdd3ca…`](https://stellar.expert/explorer/public/tx/00fdd3ca76183c001663c30f6185662d3579905a7a18d7708b780df6f359f620)
  and an execution on 30 October
  [`96fb24d2…`](https://stellar.expert/explorer/public/tx/96fb24d2c5495c32e6c4dc24d021322156bd46f4e0ccd6bd56952b881bcaea77).
- Tally: `tools/tally.py` checks the votes of a whole round off chain, independently of the contract
  and the dApp, and executes the proposals that pass
  [`8165374`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/816537493cbe6664c2407ea15f9df4625d5d0f82).
- NQG for Public Goods: the round's project takes its voting power from the membership contract
  [`CDC5ZX53…`](https://stellar.expert/explorer/public/contract/CDC5ZX53PWDPVS5AGZPHJ6WHFPB66AZFFEHK4NCFH2AR7ZZQUKOGJFGB),
  which serves the scores of our NG contract
  [`CBPNFDJB…`](https://stellar.expert/explorer/public/contract/CBPNFDJBDV5VUHZAJU77HVGD42SVL3GKQZZCIBEYGJ3Q5Y3RW54SUDR3)
  [`dd0f6e3`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/dd0f6e31b7033715fcd4b592708baac7561ad0b9),
  [`12dd84d`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/12dd84de5ebc7d51c1de7bb87401252bede62ee8),
  [`984cc51`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/984cc51a4998d84b4ab8c8ad8060b2d436486f91).
  The handover of the NQG from SDF and SCF, and how we operate it, are internal documents that we
  cannot share publicly: only SDF can. A zkVM prover of the scores was contributed
  [`1137d7f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/1137d7f111ed8d3865d3226a6376d09963e59225).
- Q1 2027 round: [`stellarpg2027q1`](https://app.tansu.dev/project/?name=stellarpg2027q1) registered
  on the mainnet contract on 18 December
  [`0dedd51e…`](https://stellar.expert/explorer/public/tx/0dedd51e30c7e492c2602cd2654dffee1320065a151b207a803ddbff2d12fd65).
  Its voting weights come from the membership contract, set on 31 December
  [`613a46df…`](https://stellar.expert/explorer/public/tx/613a46dffcc1dba963d97d2f1af2c1f943fc2208c97df33c814ee5cce773b01b).
- Nouns Builder: we keep working with the team in the background, and their work is not ready yet.
  More to share later
  [32e2f07](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/32e2f0739c61e8b739fc45053848b0b59f74a19d).

#### Q4 D2: Stellar membership

Proof of completion:

- Mainnet deployment: live since 20 October at [stroopies.org](https://stroopies.org)
  [`4171cab`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/4171cab9d4ec87f5293ad46ebf8a20f15882eeae),
  contract
  [`CDC5ZX53…`](https://stellar.expert/explorer/public/contract/CDC5ZX53PWDPVS5AGZPHJ6WHFPB66AZFFEHK4NCFH2AR7ZZQUKOGJFGB).
  Pilots claim their membership with their Discord role. Newcomers whose address voted in past rounds
  are warned
  [`5da12fa`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/5da12face647a77e8d7d3b6602b0b64bd5bc5691).
- Roles: two roles, Verified and Pilot, on a general ladder
  [`9961b4f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/9961b4f9f39c0f6523edde54b4704150d499e22f).
- Promotions: voted by the Pilots on Tansu and applied by an operator
  [`d6270f6`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/d6270f6d7fef3b8afeb6371b0f3b1cfdf7c662eb),
  [`05b96b7`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/05b96b7c3126414917e5905917cc21b2ee76b8ef).
  A Pilot can explain their vote with a comment
  [`e2b836b`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/e2b836b86addc2641c112ee70f581c6190e3b222).
  We completely reworked and rethought promotions, which was more work than planned: operators now
  set NG scores and there are only two roles. A promotion is approved on testnet,
  [Member #3 to Pilot](https://testnet.tansu.dev/proposal/?id=0&name=stellarmembers4), and mainnet
  follows the new model.
- Neurons: decided on the membership side, which now holds the scores
  [33d6cff](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/33d6cff5b33baf6171b686f51167eeb302407cd4).
- Security: a further audit run, its fixes deployed and the contracts upgraded on mainnet
  [`47b4047`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/47b40472e179a7c241fe0ff8cb4cb233895fa704).
- SCF data sync and Discord: held by a legal question. We have a path forward and keep working on it
  with SDF. In the Tansu dApp, the voting dialog shows a Pilot's voting weight, read from the
  membership contract; the role is not shown there yet.

#### Q4 D3: Governance features

Proof of completion:

- Veto: a maintainer rejects a proposal before it executes, with a reason on IPFS, its own event and
  a ledger entry
  [`4a0eeb2`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/4a0eeb22d7551aab28d016d0de1bf055b0dd449e),
  [`eb56ce6`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/eb56ce6ef258ee925eba878f3b4d017cd5de5f00),
  [`964948b`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/964948bf7e9098ab9a6c322c3647efc8be4c8461),
  [`9fd66eb`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/9fd66ebd6b96f8ebadec3f38831a8e7f0a1b9021).
  Live on mainnet with v4.
- Quorum: a proposal executes early once the project's threshold of maintainers voted
  [`301e939`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/301e9392cf9f122b0897f819bd6f7acc6de1c313),
  a Drips Wave contribution
  [ac49183](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/ac49183173e1d1c2246a19b5658a0b1bb0b1546a).
- Batch voting: findings published on the issue, on the limits per transaction, a router on today's
  contract and what a round of 100 proposals needs
  [5e66d44](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/5e66d444403b940e78213acf9dbecb789dde49de).
  They were inconclusive, so no router was built.
- Delegation: discussed and set aside for now
  [159e843](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/159e843c44e7bbf3619422e43b7f3a861f26544c):
  trusting a delegate does not extend to whom they trust, and the design is not settled.
- Governance settings: voting period and execution delay editable in the dApp
  [`08c95bf`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/08c95bf0baa8d9741420f6cb2ae1a69e28b41424).
- Outcome simulation: each outcome call is simulated in the form as the executor makes it, and a call
  that would fail blocks the form
  [`e5f5bac`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/e5f5bacda30f986e4458cf70b7c9819e8e7de92f).
- Vote comments: a vote can carry a comment, shown below the proposal
  [`da60c3f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/da60c3f27c254e909765edd5629df08363757f55).
- Redesign (stretch): a full redesign of the dApp, on a design system and a UI kit. There is no
  separate audit report: the redesign was done directly
  [`ef1e928`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/ef1e9282904bb959275be81584b6271b130cc5aa),
  [`9472ce0`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/9472ce08e94a7bad9e7bb12ad698cee1cffaf59f),
  new pages
  [`db03844`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/db03844421d90cd65128739adc7d0f4bba05b609),
  [`8e1630e`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/8e1630e42c09dc04e401f300dc7fde8c823a8545),
  [`2e0f621`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/2e0f621d098cc1df632f1632b8e4dd859084af59),
  with community contributions
  [`da5da0f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/da5da0fca4eb8a4fdee9012163f3d71e82adaa7f),
  [`afb5a35`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/afb5a35f0245457e825c3c740696ec5c71bfa179).
- Maintainer and project pages: after the redesign, three issues from the first weeks of use were
  closed. A maintainer's name on Radicle is a label, not an alias
  [ac17902](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/ac179024e83d2419c5d26d13399a97dec4691995),
  [`86e9438`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/86e9438d54a67918d14680ccab440b2fa9faa8c0);
  logos and pictures stand on a tile they can be seen on, white or dark for light artwork
  [ba4e1ed](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/ba4e1edf0f94f28ce3cf977534d0a060535a1dd5),
  [`0fc2f80`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/0fc2f806691f2aa4278183f3bf1293966fcb0875);
  the project's settings stand in a card of their own, with the README button styled as a button
  [45ea0c7](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/45ea0c7f9a28b24cfb672084f79029ac741c8b7f),
  [`5f17d67`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/5f17d67e779b3a0cdd0c654e50f233b2b121762e).
  All three came as community patches, one of them finished by us.

#### Q4 D4: Maintenance, Security and Operations

Proof of completion:

- Mainnet v3: v3.0.0 live on 5 October, with the executor, a separate contract that runs the outcome
  calls, released with it
  [`09f9ffb`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/09f9ffb794c74182e5a539c04193a886380f4040),
  [`64ec4f4`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/64ec4f46902260b3d19ec2590771ff1d9d45bced).
  Finalized
  [`45a6c22b…`](https://stellar.expert/explorer/public/tx/45a6c22bb7c0733ff2c1e138b5df7442221e559928379e5c907ee440ec2ba87f),
  data migrated
  [`1d4e45f4…`](https://stellar.expert/explorer/public/tx/1d4e45f4df7d5d233bf9ed5ffead28d94b8da15f60dd8abd3e1de664f8b7d215)
  [`58240e5`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/58240e5a636f79dfbe28219e301db49a9d437bf9)
  and the contract unpaused
  [`a29eb831…`](https://stellar.expert/explorer/public/tx/a29eb83130a2c1dd4002c84e4bb8d54c01636249993ed44dde2b1511b9d9e119).
- Mainnet v4: v4.0.0 uploaded
  [`a0d73538…`](https://stellar.expert/explorer/public/tx/a0d73538b01977ff3d4b6569394dc4937780a05e3d1abafc1845587388f1bf46),
  proposed
  [`d4a6af54…`](https://stellar.expert/explorer/public/tx/d4a6af54873eb012a5077fde05ab6d969a1d894853db50716965c90d68260f25),
  finalized
  [`53b618d1…`](https://stellar.expert/explorer/public/tx/53b618d1fd67b066c57085d5e0a55377c4f1ad74cada036fe0548d59a8bd9a1a)
  and the contract unpaused
  [`1265af79…`](https://stellar.expert/explorer/public/tx/1265af79bda548c5f119c893e0d38debfdb8ddec5a4f892b3abeb0bc835dc5d3).
  No TTL extension was needed: the code and the instance are live until about March 2027 (read from
  the ledger on 18 December), past the Q1 2027 vote, after which we plan other deployments. Ballots
  are now temporary entries that expire 14 days after the execution time, so a vote leaves no rent to
  renew
  [`2652b3d`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/2652b3d644dd19a3fdfec1f8974f3dc838521c4c)
- Scale: a proposal takes up to 1,000 votes, as ballots are temporary entries and seeds are group
  scalars
  [`394d1b0`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/394d1b088635489e313efba72491aefdb1ef3ab8).
- Releases from Radicle: built in a pinned container and checked as a Radicle job before the tag
  [`673eab5`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/673eab59027f1a029b3d585fc062a81820c83cf2),
  [`cd7677d`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/cd7677d46c87b51ea83277c9cacfcca9101903fe).
  Radicle is the CI
  [`40c0c84`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/40c0c841b2d9ed605a3b0c3ba19424394807d283),
  [`cbeb941`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/cbeb94177064650c5ebd51baf1ea9d67db96d9b4).
- Stellar Registry: registration of a release is a Radicle job
  [`4e01ee2`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/4e01ee2ba6f3e7e9890c823680b239e9a2ea0144),
  [`ff5a1d4`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/ff5a1d42787c9db5d3ddc21110869cf875b97a98).
  `tansu` 4.0.0 published
  [`c5ae0ed9…`](https://stellar.expert/explorer/public/tx/c5ae0ed97e15424e8f9f3ed8e94db1d54ce1c8c68614f32e122b3d1364ff1267).
- Tally: see D1
  [`8165374`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/816537493cbe6664c2407ea15f9df4625d5d0f82).
- Conflicts of interest: a script lists the votes cast by addresses declared as conflicted
  [`5c2fd77`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/5c2fd7704d985347a13b3272a98d69d5eace661b).
  Adding the proposer automatically was worked on but not decided: it is a design question more than
  code.
- Token-weighted votes: removed from the contract and the dApp. A project that wants token weight
  links a contract that holds the tokens and answers a weight, through `set_nqg_contract`, and the
  docs, the paper and the Terms say how. It is live on testnet
  [`3322939`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/3322939ba594da03a08d78ee364c15ebd3fa5702).
- Security: pre-audit of v4
  [`d29c688`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/d29c688b268add0a9f5772af3ea36e25965b7985);
  upload worker hardened
  [`89403ce`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/89403ceca4480a9a5fa7e2d88a8fc38b027704a2),
  [`0b8f922`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/0b8f92276e9ba1cccdddd0d67ea721d6c2b652d7);
  security policy and `security.txt`
  [`d814884`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/d8148845a1de84af8656709393a4f7b194679044).
  Audit Bank: we were told not to submit yet. The audit preparation continued, with the audits run
  again with AI-assisted reviews
  [`331f91f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/331f91fe33fb48d9042976c80fd66d8ca66df348),
  [`352c797`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/352c797142fcc34542f4554f6b8843ea290918d9),
  [`47b4047`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/47b40472e179a7c241fe0ff8cb4cb233895fa704).
  A December pre-audit of the contracts and the dApp followed, with its fixes: only the build's own
  scripts run and no wallet opens in a frame
  [`d0bd9a9`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/d0bd9a92389bbbf0a3ed8156fa92cdf720a2e701),
  the dApp signs a deposit only for the calls that take one
  [`4558891`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/455889113ed5736ef6deb1858bcb4276afd77900),
  the upload worker decodes a CAR without an array of its characters
  [`01127c3`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/01127c3f27ba9908065d1a43f85189a291e355c9),
  and the round tools leave outcome calls to the dApp
  [`58b4d2b`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/58b4d2b4e2fa3b92d603e2d0b6c5851223976448).
  The report is
  [`8c66128`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/8c66128a409a4f22147c61393f46fe05ed4df694).
- Dependencies: Soroban SDK 30
  [`12cbab5`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/12cbab551eead96a42fcd0a66ab49d27b19bbb4c),
  updates in one make target
  [`7dcd359`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/7dcd35956765896a7245846df724a504c6ba3098),
  a CVE fix
  [`c69616b`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/c69616b81076f9c9c00201120a63e2d7fc757cf1),
  patched transitive dependencies
  [`73e6fea`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/73e6fea598b312a7553de0e211ec656c6914f39f).
- Drips Wave: 15 `Stellar Wave` issues closed this quarter, 62 in total, for example
  [#257](https://github.com/Consulting-Manao/tansu/issues/257),
  [#259](https://github.com/Consulting-Manao/tansu/issues/259),
  [#260](https://github.com/Consulting-Manao/tansu/issues/260).

#### Q4 Work not planned

- NG: NQG reworked as NG, one contract of our own whose scores operators set
  [`dd0f6e3`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/dd0f6e31b7033715fcd4b592708baac7561ad0b9),
  [`e66bd34`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/e66bd34de02cdfe6a4cc5798e2269f46c8510fc1),
  [`12dd84d`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/12dd84de5ebc7d51c1de7bb87401252bede62ee8),
  [`984cc51`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/984cc51a4998d84b4ab8c8ad8060b2d436486f91).
- PG migration: the round's project weighs its votes with the membership contract
  [`253d6da`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/253d6da173c1b1293bae659d3ddc5a64bf3fdbfb),
  and its ballots are exported before a contract upgrade
  [`a9c404d`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/a9c404d375721b78f22a15e02f236d74c5a7a641).
- CI node: a self-hosted Radicle CI node, set up with Ansible and shared with other projects in
  [`radicle-ci-cd`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z3ED6BrnmzhAEy7tuYggC9u4mZ1PD)
  [`651cbcd`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z3ED6BrnmzhAEy7tuYggC9u4mZ1PD/commits/651cbcd08160c5ec99749d660048f6f0acdf5a6a),
  [`078e0c5`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z3ED6BrnmzhAEy7tuYggC9u4mZ1PD/commits/078e0c5487dd53ecc5f3d5162ddc73580f685040),
  [`6dd8ec2`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z3ED6BrnmzhAEy7tuYggC9u4mZ1PD/commits/6dd8ec27f02bf034d2b531f9a4fb50799d716d67),
  [`fe31a86`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z3ED6BrnmzhAEy7tuYggC9u4mZ1PD/commits/fe31a863d0f6dbe07bd3946b8300d44e88557459).
- Stroopies: operators control NG scores, and the roles are now two tiers, Verified and Pilot
  [`12dd84d`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/12dd84de5ebc7d51c1de7bb87401252bede62ee8),
  [`9961b4f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/9961b4f9f39c0f6523edde54b4704150d499e22f).

- Stroopies art: the membership became Stroopies. An art contract draws each member's Stroopy, whose
  look follows the role, and the token carries its traits and events as SEP-50 asks
  [`f828fb1`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/f828fb1178710f7f722610541efc2cadd3e426c9),
  [`0d79068`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/0d790688090ac24c45a16c912e4e5835788df7ca),
  [`f2a05a4`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/f2a05a46f273a631c3b9d6116a4877df2d5bef36);
  the app and the legal pages carry the name, served at [stroopies.org](https://stroopies.org)
  [`86c70a3`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/86c70a3d64801fd5faf5a9c3cc07f3efc5372231),
  [`42d3bc3`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/42d3bc30fbe0fa1c09ffc155e46fa190a65f4285).
- SEP-50: the standard for non-fungible tokens that Stroopies implements, which we co-author, moved
  to v0.2.0 on 17 December, drawn from running it on mainnet: `u32` token ids recommended,
  `token_uri` documented with a `metadata` event, and events named after the operation they announce
  ([#2042](https://github.com/stellar/stellar-protocol/pull/2042)). We asked for its Final Comment
  Period ([#2085](https://github.com/stellar/stellar-protocol/pull/2085)).
- Stroopies operators: the admin manages operators, who edit the promotion settings and apply the
  result of each vote, in two panels, `/admin` and `/operator`
  [`57edb2f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/57edb2f17d56654ffbe93d8ae3302664c88fe20d),
  [`89e5d97`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/89e5d97f5bc63181700d72bedae98b61fa316711),
  [`7540a3f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/7540a3f776ef3df916edb40c4d335e1908bef659).
  A request whose vote was revoked is closed, and the maintainer of the Tansu project can revoke a
  promotion vote
  [`c1e3317`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/c1e33175cc9a9f2eb632c622370eadcfa7814276),
  [`3614fdf`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/3614fdffc39606dc955b98c4812edc0547c562b2).
- Trust lists: a member keeps an encrypted list of the members they trust, which feeds the trust
  graph of NG
  [`2ccbca5`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/2ccbca56bb68ffe2f48c042d3eee29da6437461b),
  [`3299afe`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/3299afea5a585ddb10069567406b1a58a94182e3).
- Stroopies worker and security: clients limited by IP and relayed smart accounts counted, one claim
  per provider so that a Pilot's claim cannot lend its role to another Discord account
  [`7c40962`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/7c409623448b420a1b3bf62715c150b5086edd05),
  [`cbd6630`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/cbd6630d7060b53604dffd12d85debd2a62e3c99).
  The audit runs ended with the fixes deployed and both contracts upgraded on mainnet
  [`9472339`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/94723393776aa2c623b66bdbeb20028fd7bd9de9),
  [`6f0ad69`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/6f0ad69f13b6b6b7381719f70330ac0df797b01b).
  The December round fixed the worker, which takes only what the app uploads and accepts sign-ins
  from stroopies.org only
  [`07881cb`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/07881cbcfbf7470ad4eaba8d6ed7b578eaa427f8),
  IPFS text reads and handles
  [`77b5c13`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/77b5c13d37bcbe8eb29066470b62a1c829c59e4c),
  and the request of a revoked promotion
  [`91e9694`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/91e96944b39ea30d897064d8de593ca29df04147).
  The last audit report before Q1 is
  [`3d07f16`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/3d07f16c484085f24d240dac66ddc36377f18e0e).
- Stroopies reliability: transient failures retried with backoff and RPC failover, a send of unknown
  outcome settled by asking the ledger for its hash
  [`9ffac06`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/9ffac067aa6238b356398b7fa3fd4f7441e680b1),
  [`8aad8f1`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/8aad8f147d2cbd89c45f7a89791ac0006c14b93e),
  contracts that ask for 4 KiB and 128 KiB of stack, not 1 MiB
  [`83adf9c`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/83adf9c33141b494f21522d13c46ce2c09062fb7),
  and the contract extends the TTL of its own instance and code with each change
  [`cb44460`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/cb44460e811df0d2767f0e48b121d3974daa355c),
  [`33c92b4`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/33c92b47d4840d47cb5d2d9d5e352f3908da9996).
- Stroopies dependencies: Soroban SDK 30, Stellar SDK 17 and Stellar Wallets Kit 2.8
  [`c061592`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/c061592521ca5f1189e64976c03a8c6ffed08e3a),
  [`5b9c245`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/5b9c24596eb2341a614ac4fa6d8171e05616eecf),
  [`8f05155`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/8f051550f5f728adfea3382ac3e1c16b56c9ac22).
  Later brought to the latest releases
  [`90ab1da`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/90ab1da2b1210aa0c26b5e278666b5f0ae800218).
- Tansu dApp reads and writes: proposals and project pages read from the ledger
  [`5c474a7`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/5c474a7dc8cb365b7fcfa66f81fbc0e1858f166b),
  [`ec2de64`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/ec2de643a7b1a62654781438e9e6a8fe9aa78dd1),
  IPFS reads paced and retried
  [`f6d3b55`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f6d3b55e314edf22dc9621ed6ec7ba7a79f24a4a),
  a write that landed keeps its files until they upload
  [`2632767`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/263276738e23731b97d97d089f127adf7b3c774f),
  and activity lists refreshed after a write
  [`188efb2`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/188efb23872c693e6a46f4a02b1aa14503035b7d).
  Maintainers follow anonymous votes while they run
  [`2545534`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/254553477ae637744ead51ebe391d462016c3d0c);
  donors pick the maintainer who receives a donation
  [`8610365`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/8610365f9ab20047294f43dd313e2a9e03070a0d);
  a member removes a project from its own record
  [`302933a`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/302933aa723f49622226df9743b6f1a66e3414e2);
  user Markdown drops raw HTML
  [`140d9e9`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/140d9e998e5db021b5424ad9111ea38a77f2e984);
  a new version is offered without a service worker
  [`9a77e75`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/9a77e7584cf875fe80e37a0b82c246ac921de8eb).
- Tooling: the dApp's journeys run on a local network with this branch's contracts
  [`074efc4`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/074efc46cd44383c7dbe6e82207ea3fe77a216ec),
  Dependabot is replaced by a dependency update flow on Radicle
  [`27269b0`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/27269b0b1fded5b4cba5a5fd8654f52182f1eca3),
  the GitHub workflows are gone
  [`93bfd00`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/93bfd0097f52e59fac0381d3f5cb2613a0435011),
  the pre-push hook is one call to the Stellar CLI
  [`f9896df`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f9896df17af9bf560012a4f51c0bcd5575736381),
  the release scripts are a toolkit shared through `radicle-ci-cd`
  [`8f52bed`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z3ED6BrnmzhAEy7tuYggC9u4mZ1PD/commits/8f52bed7ce47bc0cd5ca0d8eada7c09140f92fb1),
  and the runbook records each mainnet admin action
  [`68df9ba`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/68df9ba6dfbe16506959ecafb0a47f84725bd7f1).

### 2026 Q3

#### Q3 D1: Public Goods Award

Proof of completion:

- Q3 round: [`stellarpgq3`](https://testnet.tansu.dev/governance/?name=stellarpgq3) on the testnet
  contract
  [`CBXKUSLQPVF35FYURR5C42BPYA5UOVDXX2ELKIM2CAJMCI6HXG2BHGZA`](https://stellar.expert/explorer/testnet/contract/CBXKUSLQPVF35FYURR5C42BPYA5UOVDXX2ELKIM2CAJMCI6HXG2BHGZA).
  19 anonymous proposals, 17 approved on 11 August and a revised Stellarlight proposal approved on 23
  September. 18 projects approved for $453,000, median ask $16,500, 22 Pilots voting with a median of
  17.5 per proposal. Stellarlight is counted once, at its revised budget.
- Program NQG score: each Tansu project sets its own NQG contract, read as a `u32` weight
  [`f0aef91`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f0aef910d7fe48b2d6f74ba55479f6abe977f123).
  The membership contract answers it with a member's NQG
  [`2e6166f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/2e6166fecfa74a3dcb7a7f0d2ad15e9e7d14b534),
  [`825e3d7`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/825e3d71a2f79edb19484ed8494e47f83b8c0656),
  so a program's score plugs in per project.
- SCF NFT and Neurons, met and exceeded: membership rebuilt as
  [`stellar-membership`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV)
  [`ccc3d5f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/ccc3d5fb1399ec0886ba1c7db00b1649caae2e90)
  and moved out of Tansu
  [`07b55bd`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/07b55bda37b2f5408fa52d69113b98285b370f5c),
  [`f1631dc`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f1631dcae8ed7a1978d58bd5fc06efa687ec861e).
  On top of the sync with the source of truth, it adds recovery, several operators
  [`7d00ec2`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/7d00ec2aa89c47f112d7dbd61777ce9769a2a820),
  promotions to the next role voted by the Pilots on Tansu
  [`d85c76b`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/d85c76b0ec2561fc446ad14735073ba43ce25850),
  two audit passes
  [`2b7565f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/2b7565f32052946bff0838e2de5d69d9393530a3),
  [`166d59c`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/166d59c756227e3f8eab0feda7b55cac36986ee8)
  and full documentation
  [`6f80468`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV/commits/6f80468b14c96c306559c80bac42b1e87950c172).
  Deployed on testnet. Mainnet with SCF's member data follows with SDF.
- Mid-grant reviews: the grant review process was worked out with the working group. An AI layer
  takes over the repetitive steps of the reviews.
- Nouns Builder: postponed, as their work is not ready. We held calls with the team to work on the
  topic and support them.

#### Q3 D2: Stellar Registry

Proof of completion:

- Registry governed by Tansu: Tansu-DAO-gated registry manager
  ([stellar-registry/contracts#5](https://github.com/stellar-registry/contracts/pull/5)), verified
  end to end on testnet: proposal, vote, `trigger`, publish.
- Proposals from the Registry: the Registry's web app creates Tansu proposals
  ([stellar-registry/ui#67](https://github.com/stellar-registry/ui/pull/67),
  [#68](https://github.com/stellar-registry/ui/pull/68)).
- Templates and name resolution in the dApp: 7 proposal templates and outcome templates, including a
  Registry publish
  [`8f5c61e`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/8f5c61e8326d6d9dea06b6d36c9cdb9089f573a6),
  [`9b7535b`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/9b7535b53f3d7189768ae8ef3b0067578370594c),
  and the Registry's own proposal forms. Registry names resolve to addresses when the proposal is
  created
  [`85e7a6b`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/85e7a6baba813a3cdb1287cea3726164329d4901),
  and the name is checked again at execution, with a warning if it now points elsewhere
  [`ba43800`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/ba43800a793217fd542aab1ae8d7ac2d43904b0a).
- Contract lifecycle: documented in
  [Acting on other contracts](https://tansu.dev/docs/developers/governance#acting-on-other-contracts)
  [`dfba035`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/dfba0358bde72cb88f6d8bb34e38fac5d27e664f).
  Outcomes now run from a separate executor contract, so they never act with Tansu's own authority
  [`f490db1`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f490db1250085ba889cd049b70e585cec11f4684).

#### Q3 D3: Governance features

Proof of completion:

- Evidence in the dApp: SBOM, CVE and attestation evidence uploaded and listed per commit
  [`c21688c`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/c21688cd3bbcaabd7974c4067583fb627dffce8f),
  [`242cfad`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/242cfad14480f45e7cc24b4b9e15dafad3839941).
- Endorsement: maintainers attest a commit or an evidence artifact until it is final
  [`6c47a83`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/6c47a833f591a6ae37affcc495933065b2e48da4),
  documented in [Code Finality](https://tansu.dev/docs/developers/code_finality)
  [`958f391`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/958f391d7adac05721aac5a7e6f8181cb77fbe71).
- Governance configuration: voting period, execution delay and finality threshold per project
  [`2f97539`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/2f97539ab7fb2a2ee46573906495d82b4267131f),
  [`4ee9d62`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/4ee9d627fc6bf6411363248ba6b73c1f391bb890),
  [`258923e`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/258923e6d978724053a50c789932ac2a827e4628);
  NQG weight per project
  [`f0aef91`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f0aef910d7fe48b2d6f74ba55479f6abe977f123);
  token-weighted proposals reserved to maintainers
  [`a9b9334`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/a9b9334c15a7fb5136e121830cf912ff7622c715).
- Collateral: voting no longer takes collateral
  [`526395e`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/526395e941a6e1ec3f573f66446952d9eb05c4f7).
  Sybil resistance relies on voting weight, NQG score or badges, and at most 20 weight-1 votes per
  proposal
  [`720e640`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/720e640c1b43659c510cc51952cbf5ed15a4c9c9).
  Documented in
  [Spam and Sybil resistance](https://tansu.dev/docs/developers/governance#spam-and-sybil-resistance)
  [`dfba035`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/dfba0358bde72cb88f6d8bb34e38fac5d27e664f).
- Discussions: rendered on proposals
  [`844f8c1`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/844f8c19de4ceda4695ded88cac858b22de4a325),
  and produced from the GitHub thread by this repository's
  [`pg-award-proposal-onchain.yml`](https://github.com/SCF-Public-Goods-Maintenance/scf-public-goods-maintenance.github.io/blob/main/.github/workflows/pg-award-proposal-onchain.yml)
  workflow.

#### Q3 D4: Maintenance, Security and Operations

Proof of completion:

- Passkey wallets: Nido smart accounts and GHOSTSIG
  [`c66c39c`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/c66c39c5c1f231470371f7c373cdffdd7fbd02bd),
  [`5c21a20`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/5c21a20a8223cb84eca2a78108b4435d3689d43a),
  [`95d3741`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/95d374155fba765fc79fb6fccf71ba68b084d7c7).
- Result types: not needed, by design. Every failure is a typed error of one enum. Soroban reports a
  typed panic and a returned `Err` the same way to the caller, `Error(Contract, #code)`, and rolls
  back both. The dApp maps each code to a message, kept in sync with the contract by a lint check.
  Changing every entry point to return `Result` would change every signature and binding, and users
  would see the same errors.
- Storage and TTL: users pay for what they use, by design. An archived entry is restored
  automatically, data intact, by the next transaction that touches it, which pays for it. Extending
  TTL in the contract would make every caller pay rent for data they may never read, or need a
  treasury and a keeper forever. Documented for operators in the runbook
  [`51b3318`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/51b3318def2c34a4a8954760e768ae94928ca0b3).
- Audit-bank prep: fresh pre-audit of the contracts
  [`afcd58f`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/afcd58f3bd361a3b255226f8a76a7d0a07686d25),
  fixes
  [`f490db1`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f490db1250085ba889cd049b70e585cec11f4684)
  to
  [`f8985ff`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f8985ff045c7de78e6f9c30dc6d70eabf31722ef),
  and the status of each finding
  [`ef1e095`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/ef1e095d44b5c20ed8c5561dec837291686710f2).
  A second pre-audit after the fixes
  [`55ace02`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/55ace02f5388f0fca9be52f99db3fd3c51df5764)
  finds 0 Critical, 0 High and 2 Medium issues, and rates the contracts close to audit-ready.
  Operations runbook
  [`51b3318`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/51b3318def2c34a4a8954760e768ae94928ca0b3).
- Dependencies: `soroban-sdk` 28.0.0
  [`7d9b274`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/7d9b2743ed91b98b3324506c15a9b6593cd0a78a),
  Protocol 28
  [`30984c2`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/30984c2828ddddc3031c12c23102e22bbd30070b),
  every dApp dependency updated
  [`90b7a62`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/90b7a626185fe1b708d5f19541176c959caa8e30),
  [`f07f86c`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f07f86c0d6eb8c9264d7a51725ef6bbf77c05655),
  Dependabot across Rust, Bun and GitHub Actions.
- Upgrade: the testnet contract was upgraded in place, with a migration of proposals to their new
  storage that kept the Q2 and Q3 rounds
  [`575e2ae`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/575e2ae151f176eb1332f3eb9310311239122ae0),
  [`f48aca4`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f48aca48fe8e811b6b58480f54c98eadfbb5762f),
  [`7027798`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/7027798a94382da122cafddc94a58d408b676976).
- Maintenance: the dApp reads the contract through a persistent query cache
  [`b3bfd33`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/b3bfd33ab1f35d8b408a8b65eb259a02e81a2411),
  lands every write through one path
  [`a1fee21`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/a1fee2182950327d662079593797a1d89c3c30ef),
  installs as an accessible app that works offline
  [`31ce603`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/31ce6039c903ce67a0b947580e3ae31a5cbc862d),
  [`f9638ae`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f9638ae7c147e7decdbd6964d4f9dbd0b888f273),
  and runs its end-to-end flows on testnet
  [`30d5b11`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/30d5b1132f61a22e2f9bb719fe3ee080cc8b0d3f).
- Drips Wave: for instance [#15](https://github.com/Consulting-Manao/tansu/issues/15),
  [#26](https://github.com/Consulting-Manao/tansu/issues/26),
  [#25](https://github.com/Consulting-Manao/tansu/issues/25) (evidence),
  [#215](https://github.com/Consulting-Manao/tansu/issues/215) (discussions),
  [#230](https://github.com/Consulting-Manao/tansu/issues/230),
  [#232](https://github.com/Consulting-Manao/tansu/issues/232) (outcome templates and Registry
  names), [#16](https://github.com/Consulting-Manao/tansu/issues/16) (Git identity),
  [#229](https://github.com/Consulting-Manao/tansu/issues/229) (voting receipt).
- Radicle: development happens on
  [radicle.consulting-manao.com](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s)
  with patches merged there
  [`f737729`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/f73772921405f7dd8769c8964ffb1659bdbc9384),
  Radicle is a supported forge in Tansu
  [`e75becc`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/commits/e75becc560c0a05c92d06baac61688d12051bf3d),
  and every commit linked on this page is on Radicle.

### 2026 Q2

#### P1: Q2 Public Goods Award on Tansu testnet

Proof of completion:

- Round completed on `stellarpg` (on the sub-project `stellarpga`) on testnet:
  [testnet.tansu.dev](https://testnet.tansu.dev)
- [Q2 round blog post](https://tansu.dev/blog/public-goods-award-q2)
- [Program repository](https://github.com/SCF-Public-Goods-Maintenance/scf-public-goods-maintenance.github.io)

First PG Award round with anonymous NQG-weighted pilot voting on testnet; 17 projects funded, more
than $400,000 disbursed. The work was done as part of a
[SCF Build Award](https://communityfund.stellar.org/project/pg-atlas-dse).

#### P2: Governance stack

Proof of completion:

- Conflict of interest: [#94](https://github.com/Consulting-Manao/tansu/pull/94),
  [#151](https://github.com/Consulting-Manao/tansu/pull/151)
- Soroban Domains removed and collateral system:
  [#157](https://github.com/Consulting-Manao/tansu/pull/157),
  [blog](https://tansu.dev/blog/docs-update-collateral-forges-weights)
- Anonymous voting, token-weighted ballots, outcome contracts, malicious-proposal flow:
  [governance docs](https://tansu.dev/docs/developers/governance)

#### P3: NQG + `scf-membership`

Proof of completion:

- `NqgProjectKey` and `contracts/scf-membership/`:
  [#50](https://github.com/Consulting-Manao/tansu/pull/50)
- Viewer: https://scf.pgatlas.xyz https://github.com/Consulting-Manao/scf-member-explorer

#### P4: Supply chain and evidence

Proof of completion:

- Unified `set_evidence` API: [#186](https://github.com/Consulting-Manao/tansu/pull/186),
  `tools/evidence/publish.sh`
- SBOM CI and on-chain recording: [#145](https://github.com/Consulting-Manao/tansu/pull/145),
  .github/workflows/sbom.yml`
- Workflows improvements: `.github/workflows`

#### P5: Maintainance

Proof of completion:

- Storacha to Filebase IPFS: [#56](https://github.com/Consulting-Manao/tansu/pull/56),
  [#139](https://github.com/Consulting-Manao/tansu/pull/139),
  [#141](https://github.com/Consulting-Manao/tansu/pull/141)
- See the improved
  [CONTRIBUTING.md](https://github.com/Consulting-Manao/tansu/blob/main/CONTRIBUTING.md).
- Migrating to
  [radicle.consulting-manao.com](https://radicle.network/nodes/radicle.consulting-manao.com)

<!-- markdownlint-enable MD034 -->

## Proposed Impact

<!-- markdownlint-disable MD034 -->

Q3 made Tansu reliable for its first users. Q4's objective is real use on mainnet. The main goals
are:

1. **PG Award on mainnet:** the first two rounds ran on testnet. The Q4 round runs on Tansu on
   mainnet, and the Q1 2027 round is set up there too. The Q4 vote takes place at the start of the
   quarter, so part of this work is funded retroactively. We also take over from SDF and SCF the
   running of NQG for Public Goods.

2. **Membership on mainnet:** this is the largest item of the quarter. We bring `stellar-membership`
   and its promotions to mainnet with SCF's member data, keep that data in sync, and, with SDF, push
   the updates to Discord, so that roles and voting weights come from one contract.

3. **Governance:** new ways to take part in a vote: delegation, veto, voting on several proposals at
   once and finalizing on a quorum. They need design and UX work first, and must work with
   memberships.

4. **Security and maintenance:** close the remaining findings of our pre-audit, get an external
   audit, operate the new version of the contract on mainnet, and move our releases from GitHub to
   Radicle.

**Conditional:** If
[Nouns Builder on Stellar](https://communityfund.stellar.org/dashboard/submissions/recinNIkq2DGjZ8Hq)
is ready, coordinate on NQG/Tansu per their [roadmap](https://hackmd.io/@dan13ram/r123BqdJMl).

<!-- markdownlint-enable MD034 -->

## Proposed Deliverables

<!-- markdownlint-disable MD034 -->

The maintenance reserve of $12,000 covers the work that arrives during the quarter: bug and security
fixes, dependencies, releases, the operation of the contract on mainnet and user support. The
deliverables below that add something new make up the **Other** share of $38,000.

### D1: Public Goods Award

Tansu hosts the PG Award program, now on mainnet.

- **Q4 round on mainnet:** intake, D&R, on-chain vote on mainnet, open office hours, execution with
  SDF Community;
- **Q1 2027 round:** the project and its voting weights set up on mainnet for the next round;
- **NQG for Public Goods:** handover from SDF and SCF. We run the NQG that gives the Pilots their
  voting weights in the program, and the round's project reads it on mainnet;
- [Conditional **Nouns:**] Nouns Builder NQG alignment if their work is ready
  [32e2f07](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/32e2f0739c61e8b739fc45053848b0b59f74a19d).

Measure: Q4 vote executed on Tansu on mainnet, with the link to the round; the mainnet project of the
Q1 2027 round created, with its NQG contract set; the NQG for Public Goods run by us, with the
handover and its operation documented.

### D2: Stellar membership

The membership of the Stellar community,
[`stellar-membership`](https://radicle.network/nodes/radicle.consulting-manao.com/rad:z4KRDyBiL6kP6n5FWP6kJWga6BXJV),
goes to mainnet. This is the largest deliverable of the quarter.

- **Mainnet deployment:** the membership contract and its app, with SDF;
- **Member data:** existing members moved from the current source of truth, and SCF's data kept in
  sync with the contract afterwards;
- [Conditional on SDF **Discord:**] changes of a membership, such as a new role, pushed to Discord;
- **Promotions:** role promotions voted by the Pilots on Tansu, in the `stellarmembers` project,
  weighed by their NQG;
- **Membership integration:** the roles and voting weights of a member shown and used in the Tansu
  dApp;
- **Neurons:** decide whether the contract holds the individual neurons of a member next to their NQG
  score
  [33d6cff](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/33d6cff5b33baf6171b686f51167eeb302407cd4).

Measure: contract deployed on mainnet with members minted, with SDF; SCF's data in sync with the
contract, with the sync documented; one promotion voted on Tansu in `stellarmembers` and applied by
the contract; the roles and voting weights of members shown in the Tansu dApp; the decision on
neurons documented; conditional on SDF, a role change on the contract reflected on Discord. Failing
the mainnet deployment, the same on testnet.

### D3: Governance features

Delegation, veto, batch voting and quorum change how people take part in a vote. They need design and
UX work before code, and must work with the memberships of D2.

- **Delegation:** a member delegates their voting weight to another member, with a cap on the weight
  one member can receive and no re-delegation
  [159e843](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/159e843c44e7bbf3619422e43b7f3a861f26544c);
- **Veto:** a way to stop a proposal before it executes. A veto can only reject a proposal, never
  pass one, and has its own event
  [4ba4877](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/4ba4877b0867f5e97033b3821d9a913507eb3c65);
- **Batch voting:** vote on several proposals at once, as a PG Award round needs. This takes a router
  contract
  [5e66d44](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/5e66d444403b940e78213acf9dbecb789dde49de);
- **Quorum:** a proposal can be finalized before the end of its voting period once a quorum is
  reached, with limits so that this does not become an attack vector
  [ac49183](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/ac49183173e1d1c2246a19b5658a0b1bb0b1546a);
- **Governance settings in the dApp:** voting period and execution delay of a project
  [0f54f01](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/0f54f017a2f2a0c508fb9c8a0a7c5c18ac56e4ca);
- **Proposal page:** outcome calls simulated while the form is filled, so that a wrong call is caught
  before the vote and not at execution
  [026f31d](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/026f31d802030870ae4fa81d1161db106fe96461);
- [Stretch **Redesign:**] a UX/UI audit of the whole dApp with help from the community, and a global
  redesign from its findings.

Measure: a design for delegation, veto, batch voting and quorum, each with its UX and its link with
memberships, published and discussed; at least one of the four usable on testnet from the dApp; the
two settings editable in the dApp; outcome simulation in the form live on the dApp. Stretch: the
UX/UI audit published, with the redesign it leads to.

### D4: Maintenance, Security and Operations

- **Token-weighted votes removed:** every project takes its voting weights from badges or from its
  own NQG contract. A project that wants token weight points to a contract that locks the tokens and
  answers a weight. Tansu then never handles assets for governance: only the deposits against spam
  transit through the contract;
- **Conflicts of interest:** the proposer of a proposal is added to its conflicts of interest
  automatically, so they cannot vote on their own proposal;
- **Tally:** a script runs the tally phase for all the proposals of a round, instead of one proposal
  at a time by hand;
- **External audit:** submission to the Audit Bank;
- **Mainnet:** operate the new version of the contract, with its first projects registered and
  voting, and extend the TTL of its entries before they lapse;
- **Dependencies:** Soroban SDK, Stellar JS, CI deps kept current;
- **Drips Wave:** continue to promote Stellar and the Drips Wave platform;
- **Releases from Radicle:** publishing is tied to GitHub today. The release jobs move to our Radicle
  CI, and releases are published on Radicle with their artifacts
  [d6f5bd9](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/d6f5bd9103d5b6eb84e0269c469ad1aec885e12c);
- **Stellar Registry:** each release of the contract is published on the Stellar Registry by the
  release job
  [c28ee8f](https://radicle.network/nodes/radicle.consulting-manao.com/rad:zssaAF91kxuquZmZCV2SiK2FNX6s/issues/c28ee8fc7fe83d514e5a67024a6f35d779364649).

Measure: token-weighted proposals removed from the contract and the dApp, with a documented example
of an NQG contract backed by locked tokens; proposers added to the conflicts of interest of their
proposals without a manual step; the tally of a round run by the script; Audit Bank submission made;
mainnet transactions of a project registration and of a vote linked; TTL extension transactions
linked; dependencies up-to-date; one release published from the Radicle CI with its artifacts, and
present on the Stellar Registry.

<!-- markdownlint-enable MD034 -->

## Metrics loaded from PG Atlas

[![PG Atlas](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.pgatlas.xyz%2Fprojects%2Fdaoip-5%3Ascf%3Aproject%3Atansu_-_soroban_versioning&query=%24.activity_status&label=PG+Atlas&color=914CFF)](https://www.pgatlas.xyz/projects/daoip-5%3Ascf%3Aproject%3Atansu_-_soroban_versioning)
[![90d Contributors](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.pgatlas.xyz%2Fprojects%2Fdaoip-5%3Ascf%3Aproject%3Atansu_-_soroban_versioning&query=%24.active_contributors_90d&label=90d+Contributors&color=00B578)](https://www.pgatlas.xyz/projects/daoip-5%3Ascf%3Aproject%3Atansu_-_soroban_versioning)
[![Pony Factor](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.pgatlas.xyz%2Fprojects%2Fdaoip-5%3Ascf%3Aproject%3Atansu_-_soroban_versioning&query=%24.pony_factor&label=Pony+Factor&color=0090FF)](https://www.pgatlas.xyz/projects/daoip-5%3Ascf%3Aproject%3Atansu_-_soroban_versioning)
[![Adoption](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.pgatlas.xyz%2Fprojects%2Fdaoip-5%3Ascf%3Aproject%3Atansu_-_soroban_versioning&query=%24.adoption_score&label=Adoption&color=FF9900)](https://www.pgatlas.xyz/projects/daoip-5%3Ascf%3Aproject%3Atansu_-_soroban_versioning)

## Legal Acknowledgements

- [x] As the project representative, I agree to the Legal Acknowledgements.
