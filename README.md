# Ork Chaos Space Marines Encounter Log

An on-chain ledger of Ork descriptions of encounters with Chaos Space Marine  
warbands: Black Legion, Night Lords, Iron Warriors, World Eaters, and more.  
Each entry uses a short 3‑line format describing how the spiky boyz acted and  
how the scrap ended. The community votes whether the encounter was  
**WAAAGH-approved** or **not proppa'.**

---

## Contract

Deployed on Base:  
`0xf9bEd3EB66cD8a5A98cD3De243b87D0632B2837B`  
https://basescan.org/address/0xf9bed3eb66cd8a5a98cd3de243b87d0632b2837b#code

Main file: `contracts/ChaosSpaceMarinesEncounterLog.sol`

---

## How it works

Each entry stores:

- `warband` – Black Legion, Night Lords, Iron Warriors, etc.  
- `god` – Khorne, Nurgle, Tzeentch, Slaanesh, or Undivided  
- `behavior` – Short description of how they acted  
- `outcome` – Short description of how the fight ended  
- `approved` / `rejected` – Community votes  

Entry **0** is a built-in example.

---

## Example encounter

```solidity
recordEncounter(
  "Night Lords",
  "Undivided",
  "Da spiky ladz swooped down screamin' like angry squigs wiv wings.",
  "Da scrap ended wiv sparks, shadows, an' da boyz swearin' dey heard laughin' in da dark."
);

Voting
voteEncounter(1, true);   // WAAAGH-approved
voteEncounter(1, false);  // Not proppa'

Closing Note
A brutal chronicle of traitor Astartes —
da sneaky ones, da loud ones,
an' da ones dat love spiky armor too much.
