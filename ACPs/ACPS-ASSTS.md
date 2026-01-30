---
title: Avalanche Security Token Standard (ASSTS)
author: "@zyriandev"
discussions-to: https://github.com/avalanche-foundation/ACPs/issues/1
status: Draft
created: 2026-01-30
license: CC-BY-4.0
requires: 20, 712, 165
---

## Author Information
- **Author**: @zyriandev
- **Contact**: Bagassukma999@gmail.com
- **Telegram**: @zyriandev

## Abstract

The Avalanche Security Token Standard (ASSTS) is a comprehensive framework for creating compliant security tokens on the Avalanche blockchain ecosystem. This standard provides a robust foundation for token issuers to create security tokens with built-in compliance mechanisms, investor verification systems, and governance capabilities.

## Motivation

The current landscape of security tokens on Avalanche lacks a standardized approach that addresses regulatory compliance requirements while maintaining the flexibility and efficiency that Avalanche offers. Existing token standards like ERC-20 are insufficient for security tokens which require additional features such as:

- Investor verification and accreditation systems
- Transfer restrictions based on compliance requirements
- Governance mechanisms with voting functionality
- Emergency pause/unpause capabilities
- Automated compliance reporting

ASSTS addresses these needs by providing a comprehensive standard that enables compliant security token issuance on Avalanche while maintaining the high throughput and low latency that Avalanche is known for.

## Specification

The key features of ASSTS include:

### Investor Verification
- Functions for verifying investor identity
- Tiered verification level system
- Accredited investor support

### Transfer Restrictions
- Verification-based transfer limitations
- Accredited investor-only transfers
- Optional lockup periods

### Voting Functionality
- Voting rights based on token ownership
- Proposal and voting system
- Voting result reporting

### Security & Compliance
- Contract pause functionality
- Automated compliance reporting
- Audit trail for all transactions

### Events
```solidity
event InvestorVerified(address indexed investor, bytes32 indexed verificationLevel);
event TransferRestrictionChanged(bytes32 indexed restrictionType, bool enabled);
event VotingRightsUpdated(address indexed holder, uint256 newRights);
event ProposalCreated(bytes32 indexed proposalId, string description);
event Voted(address indexed voter, bytes32 indexed proposalId, bool support);
```

### Methods

#### `verifyInvestor(address investor, bytes32 verificationData)`
Verifies an investor with the provided verification data.

#### `isAccreditedInvestor(address investor)`
Checks if an investor is accredited.

#### `getVerificationLevel(address investor)`
Gets the verification level of an investor.

#### `setTransferRestriction(bytes32 restrictionType, bool enabled)`
Sets transfer restrictions.

#### `checkTransferEligibility(address sender, address recipient, uint256 amount)`
Checks if a transfer is eligible based on verification and restrictions.

#### `getVotingRights(address holder)`
Gets voting rights for a holder.

#### `propose(string calldata description)`
Creates a governance proposal.

#### `vote(bytes32 proposalId, bool support)`
Casts a vote on a proposal.

## Rationale

The design of ASSTS takes into account several key considerations:

1. **Regulatory Compliance**: The standard incorporates features required by securities regulations, such as investor verification and transfer restrictions.

2. **Flexibility**: The standard allows for customization of verification levels and transfer restrictions to accommodate different regulatory environments.

3. **Security**: Built-in protections against common smart contract vulnerabilities like reentrancy and integer overflow.

4. **Interoperability**: Compatible with existing Avalanche infrastructure and EVM-compatible tools.

5. **Governance**: Built-in voting and proposal mechanisms for decentralized governance of security tokens.

## Backwards Compatibility

ASSTS is designed to be compatible with existing Avalanche infrastructure. It extends the functionality of existing token standards while maintaining compatibility with standard interfaces where possible. Existing tools and services that work with standard token interfaces should be able to work with ASSTS tokens with minimal modifications.

## Reference Implementation

A reference implementation of ASSTS is available at:
- Contract: `ASSTS_Secure.sol`
- Deployment: `0x091739B5b2f8C0182FAd1b33B7a35963B5569eaf` (Avalanche Fuji testnet)

The implementation includes:
- Full verification and accreditation system
- Transfer restriction mechanisms
- Governance and voting functionality
- Security measures against common vulnerabilities
- Comprehensive test suite

## Security Considerations

The ASSTS implementation includes several security measures:

1. **Reentrancy Protection**: Using OpenZeppelin's ReentrancyGuard for critical functions
2. **Input Validation**: Strict validation of all external inputs
3. **Access Controls**: Role-based access controls for critical functions
4. **Integer Overflow Protection**: Using Solidity 0.8+ built-in protections
5. **Emergency Procedures**: Pause functionality for emergency situations

Additionally, the standard has undergone comprehensive testing with 13 test cases covering functionality and security aspects.

## Copyright Waiver

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).