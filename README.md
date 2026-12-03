<p align="center">
  <a href="https://reinvote.com"><img src="https://reinvote.com/icon-512.png" alt="Reinvote" width="96" height="96"></a>
</p>

<h1 align="center">Reinvote</h1>

<p align="center"><b>The prize pool where every share has a say.</b><br>
A community prize pool on Arbitrum One. No company holds the money.</p>

<p align="center">
  <a href="https://reinvote.com">Website</a> ·
  <a href="https://reinvote.com/learn/how-a-round-works">How it works</a> ·
  <a href="https://reinvote.com/roadmap">Roadmap</a> ·
  <a href="https://x.com/Reinvote">X</a> ·
  <a href="https://discord.gg/hR27BgxkPv">Discord</a> ·
  <a href="https://t.me/reinvote">Telegram</a> ·
  <a href="https://www.youtube.com/@Reinvote">YouTube</a>
    · <a href="https://dev.to/reinvoteprotocol/how-we-built-a-prize-pool-on-arbitrum-that-nobody-can-rig-not-even-us-36gh">How we built it</a>
</p>

---

### How a round works

1. **Buy shares** with ETH on Arbitrum One (0.0005 ETH per share).
2. **The pool fills.** Chainlink VRF draws 8 finalists at random; more shares mean a better chance.
3. **The finalists vote** at 8, 4 and 2: *Split* shares the main prize now, *Continue* narrows the group.
4. **Fixed split, written into the contract:** 85% to the main winner(s), 5% to 5 community winners drawn at random, 10% to the team.

No sign-up, no email, no KYC: you take part with a wallet only.

### Contracts (Arbitrum One, verified on Arbiscan)

| Contract | Role | Address |
|---|---|---|
| AllocationCore | Rounds, shares, draws | [`0x5c21…46C9`](https://arbiscan.io/address/0x5c215b9cc4C3F6E8d5f107aad8597f47dA0746C9#code) |
| AllocationPool | Holds all pooled ETH | [`0x92eD…87D8`](https://arbiscan.io/address/0x92eD7756Ce4eF5171f1e6FEC32CE548e432787D8#code) |
| AllocationDAO | Finalist votes | [`0x7BFB…17Ae`](https://arbiscan.io/address/0x7BFBc65968F58a85458E3939b288Ed792d1c17Ae#code) |
| AllocationVRF | Chainlink VRF v2.5 requests | [`0xC593…afa8`](https://arbiscan.io/address/0xC593648dc33A2927042A93cB1b73764CeA27afa8#code) |

No key can move funds or change the rules, and the contracts can't be upgraded.
The contracts are covered by 449 automated tests plus static analysis. No external audit has been published yet; one is on the [roadmap](https://reinvote.com/roadmap).

### Contact

📧 listings@reinvote.com

<sub>Only take part with what you can afford to lose. Rules on chance-based prizes differ by country; check that taking part is legal where you live.</sub>
