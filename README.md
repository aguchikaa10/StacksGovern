
# StacksGovern - DAO Governance Smart Contract

A decentralized autonomous organization (**DAO**) written in **Clarity** for the **Stacks blockchain**.
This contract enables on-chain proposal creation, voting, treasury management, reputation tracking, and membership staking — forming the foundation of a decentralized governance system.

---

## 📋 Overview

This contract implements a fully functional DAO with the following key features:

* **Proposal Management:** Members can submit proposals for fund allocation or DAO actions.
* **Voting System:** Members vote “for” or “against” proposals. A proposal passes with at least 70% approval.
* **Treasury Management:** DAO funds are managed collectively; members can fund or withdraw under certain rules.
* **Reputation System:** Reputation reflects a member’s contribution and can be transferred or increased.
* **Delegation:** Members can delegate their votes to other DAO members.
* **Stake-Based Membership:** Users must stake tokens to join and participate.

---

## ⚙️ Features and Functions

### 🗳️ Proposal Lifecycle

* **`submit-proposal(title, description, amount)`** – Create a new funding proposal.
* **`cast-vote(proposal-id, vote-for)`** – Vote *for* or *against* a proposal.
* **`execute-proposal(proposal-id)`** – Execute a proposal if it has passed and the DAO treasury has enough funds.
* **`cancel-proposal(proposal-id)`** – Cancel an active proposal by its proposer.

---

### 💰 Treasury and Funding

* **`fund-dao()`** – Deposit STX into the DAO treasury.
* **`withdraw-stake(amount)`** – Withdraw STX from the DAO treasury (for members).
* **`get-treasury-balance()`** – View current DAO treasury balance.

---

### 👥 Membership and Reputation

* **`join-dao(stake)`** – Join the DAO by staking a minimum amount.
* **`increase-reputation(member)`** – Increment a member’s reputation (by other members).
* **`transfer-reputation(to, amount)`** – Transfer reputation points to another member.
* **`get-member-reputation(member)`** – Check a member’s reputation.

---

### 🤝 Delegation

* **`delegate-vote(delegate-to, proposal-id)`** – Delegate your vote to another member for a specific proposal.

---

### 🧩 Helper and Read-Only Functions

* **`get-proposal(proposal-id)`** – Retrieve proposal details.
* **`is-proposal-approved(proposal)`** *(private)* – Determine if a proposal meets the approval threshold.
* **`is-dao-member(user)`** *(private)* – Check if an address is a DAO member.

---

## 🧱 Data Structures

| Map              | Key                                       | Value                                                                        |
| ---------------- | ----------------------------------------- | ---------------------------------------------------------------------------- |
| `proposals`      | `{ proposal-id: uint }`                   | Proposal details (title, description, amount, proposer, votes, status, etc.) |
| `votes`          | `{ voter: principal, proposal-id: uint }` | Vote tracking (voted: bool)                                                  |
| `member-details` | `{ member: principal }`                   | Member reputation                                                            |

---

## 🚦 Constants and Variables

| Name                           | Type       | Description                               |
| ------------------------------ | ---------- | ----------------------------------------- |
| `VOTING_PERIOD`                | `u1440`    | Duration of a voting period (~10 days)    |
| `MIN_PROPOSAL_AMOUNT`          | `u1000000` | Minimum STX amount for a proposal         |
| `REQUIRED_APPROVAL_PERCENTAGE` | `u70`      | Percentage of votes required for approval |
| `proposal-count`               | `uint`     | Tracks total number of proposals          |
| `dao-treasury`                 | `uint`     | DAO treasury balance in microSTX          |

---

## ⚠️ Error Codes

| Constant                   | Code   | Meaning                      |
| -------------------------- | ------ | ---------------------------- |
| `ERR-NOT-AUTHORIZED`       | `u100` | Unauthorized action          |
| `ERR-INVALID-PROPOSAL`     | `u101` | Invalid proposal input       |
| `ERR-ALREADY-VOTED`        | `u102` | Member already voted         |
| `ERR-PROPOSAL-EXPIRED`     | `u103` | Proposal voting period ended |
| `ERR-INSUFFICIENT-FUNDS`   | `u104` | Not enough funds             |
| `ERR-ZERO-AMOUNT`          | `u105` | Amount cannot be zero        |
| `ERR-INVALID-STATUS`       | `u106` | Invalid proposal status      |
| `ERR-SELF-DELEGATION`      | `u107` | Cannot delegate to self      |
| `ERR-INVALID-TITLE-LENGTH` | `u108` | Invalid title length         |
| `ERR-INVALID-DESC-LENGTH`  | `u109` | Invalid description length   |

---

## 🔐 Security and Authorization

* Only **DAO members** can submit, vote, or delegate.
* **Proposers** can cancel their own active proposals.
* **Contract-level assertions** prevent unauthorized transfers or invalid operations.
* Reputation cannot be manipulated without membership and sufficient balance.

---

## 🧠 Future Enhancements

* Add **proposal types** (e.g., funding, parameter change, reputation reward).
* Introduce **weighted voting** by reputation.
* Implement **off-chain governance integration**.
* Add **events/logs** for transparency and UI tracking.
* Support **NFT-based membership tokens**.

---

## 🪪 License

MIT License — open for public use, modification, and improvement.

---

