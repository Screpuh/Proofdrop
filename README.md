# Proofdrop: Privacy-Preserving Airdrop Infrastructure

**A Sybil-resistant token distribution platform powered by zero-knowledge proofs and Moca Network's AIR Kit**

Demo Video: [Proofdrop - a privacy-first airdrop platform powered by zero-knowledge proofs - YouTube](https://youtu.be/rsQNfuoxvN4)

---

## Overview

Proofdrop solves the critical problem of Sybil attacks in token airdrops. Traditional solutions rely on invasive KYC processes or centralized whitelists. We use Moca Network's AIR Kit to verify user uniqueness through zero-knowledge proofs, enabling fair token distribution while preserving complete user privacy.

---

## How It Works

**For Project Owners:**

1. Create campaign with token details and allocation
2. Enable "Proof of Uniqueness" requirement via Moca integration
3. Deploy smart contract through Proofdrop factory
4. Fund contract with tokens

**For Users:**

1. Connect wallet and authenticate with Moca AIR
2. Generate zero-knowledge proof of uniqueness
3. Backend verifies proof with Moca's verification service
4. User receives cryptographic signature proving eligibility
5. Submit signature to smart contract to claim tokens

**Technical Architecture:** We employ a hybrid approach: Moca verification occurs off-chain (preserving privacy), while our backend generates cryptographic signatures that users submit on-chain. The smart contract verifies the signature and distributes tokens, ensuring only verified unique users can claim.

---

## Moca AIR Kit Integration

**SDK Features Used:**

- AirService initialization and session management
- User authentication via airService.login()
- Credential verification via airService.verifyCredential()
- JWT authentication for Moca API authorization

**Implementation:** Configured custom verification program on Moca Dashboard to validate "Proof of Uniqueness" credentials. Backend generates JWTs for API calls and processes verification results. Frontend integrates AIR Kit widgets for seamless user authentication and proof generation.

---

## Technology Stack

**Frontend:** React, TypeScript, Tailwind CSS, wagmi, @mocanetwork/airkit  
**Backend:** NestJS, PostgreSQL, Prisma, ethers.js  
**Smart Contracts:** Solidity, OpenZeppelin, Hardhat

---

## Current Status

This submission is a functional proof-of-concept demonstrating:

- Complete campaign creation and management interface
- Full Moca AIR Kit integration (authentication and verification)
- Smart contract architecture with signature-based claim mechanism
- End-to-end user flow from verification to token claim

**Current Limitations:**

- Runs locally only (no live deployment yet)
- Smart contracts on testnet
- Operating in Moca sandbox environment

---

## Wave 3 Plans

**Infrastructure:** Deploy production frontend and backend with live URL  
**Smart Contracts:** Complete on-chain integration with real token transfers  
**Moca Integration:** Enhanced error handling and support for multiple credential types  
**User Experience:** Analytics dashboard, mobile optimization, transaction monitoring

Goal: Fully functional product with live deployment and seamless end-to-end token distribution flow.

---

## Innovation

**Novel Application:** First platform to combine Moca's ZK identity proofs with airdrop distribution, demonstrating practical privacy-preserving Sybil resistance.

**Hybrid Architecture:** Bridges off-chain verification (privacy) with on-chain security (trustless execution) through cryptographic signatures.

**Accessibility:** Abstracts complex ZK proof technology into simple checkbox for project owners—no technical knowledge required.

---
