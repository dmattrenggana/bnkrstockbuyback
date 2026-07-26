# BNKR Stock Buyback Vault

Dedicated stock-paired buyback vault infrastructure and agent skill for Robinhood Chain (Chain ID 4663).

## Overview

This repository contains the skill definition and deployment architecture for running dedicated buyback vaults for stock-paired token launches on Robinhood Chain.

When launching a new stock-paired token, a dedicated proxy vault (`BNKRStockBuybackVault`) is deployed via `BNKRBStockVaultFactory` (`0xa28F6de524644Ca315b3455c0e60b367271E6b20`). The tax token's trading fees (95% allocation) are routed directly to this dedicated vault, which executes automated buybacks into $BNKR.

## Repository Contents

- `.gitignore`: Standard git ignore rules for smart contract and node development.
- `SKILL.md`: Bankr Agent skill definition for deploying dedicated vaults and stock-paired tax tokens.

## Contracts (Robinhood Chain ID 4663)

- **Factory**: `0xa28F6de524644Ca315b3455c0e60b367271E6b20`
- **Beacon**: `0x62BDdDDDAa1BFf0315fAc5a0Df82049a1F6b77a6`
- **$BNKR Token**: `0x178E54df3D091EE4D0B2534742eF9e3692b76526`
