# ForeNexuscast

ForeNexuscast is a decentralized prediction market platform focused on policy outcomes. It allows users to create markets, place bets, and gain insights into potential policy impacts through crowd wisdom, with robust validation and safety measures to ensure fair and secure operation.

---

## Features

### Core Functionality
- Create prediction markets for various policy outcomes
- Place bets on market outcomes
- Resolve markets based on real-world results
- Claim winnings for successful predictions
- Refund mechanism for expired markets
- Market cleanup functionality

### Safety & Validation Features
- Strict input validation for all operations
- Time-based constraints for market creation and resolution
- Bet amount limits to prevent excessive exposure
- User bet limits to encourage distributed participation
- Expiry mechanisms to ensure market resolution
- Automated refund system for expired markets

---

## Smart Contract Functions

### Market Management
| Function | Description |
|----------|-------------|
| `create-market` | Create a new prediction market<br>Requires valid description (min 10 characters)<br>Close block between 1 day and 1 year<br>Expiry must be within reasonable bounds |
| `place-bet` | Place a bet on a specific market outcome<br>Enforces min/max bet amounts<br>Tracks per-user bet limits<br>Prevents betting on closed/resolved markets |
| `resolve-market` | Resolve a market with the actual outcome<br>Only callable after close block and before expiry<br>Requires at least one bet placed |
| `claim-winnings` | Claim winnings for successful bets<br>Validates winning condition<br>Prevents double-claiming |
| `refund-expired-bet` | Get refund for bets on expired markets<br>Available only after expiry for unresolved markets |
| `cleanup-expired-market` | Remove expired market data<br>Only callable by market creator<br>Helps maintain contract efficiency |

### Configuration Management (Owner Only)
| Function | Description |
|----------|-------------|
| `set-expiry-period` | Set market expiry period |
| `set-min-bet-amount` | Set minimum bet amount |
| `set-max-bet-amount` | Set maximum bet amount |
| `transfer-ownership` | Transfer contract ownership |

### Getter Functions
| Function | Description |
|----------|-------------|
| `get-expiry-period` | Get current expiry period |
| `get-min-bet-amount` | Get minimum bet amount |
| `get-max-bet-amount` | Get maximum bet amount |
| `get-contract-owner` | Get current contract owner |

---

## Technical Specifications

### Constants
- Minimum description length: 10 characters
- Maximum close block delay: ~1 year (52,560 blocks)
- Minimum close block delay: ~1 day (144 blocks)
- Maximum expiry delay: ~2 years (105,120 blocks)
- Maximum bets per user: 10
- Minimum blocks to expiry: ~5 days (720 blocks)

### Error Codes
| Code | Description |
|------|-------------|
| `ERR-INVALID-CLOSE-BLOCK (u1)` | Invalid market close block |
| `ERR-MARKET-CLOSED (u2)` | Market is closed |
| `ERR-MARKET-ALREADY-RESOLVED (u3)` | Market already resolved |
| `ERR-INVALID-BET (u4)` | Invalid bet parameters |
| `ERR-MARKET-NOT-FOUND (u5)` | Market not found |
| `ERR-INSUFFICIENT-FUNDS (u6)` | Insufficient funds |
| And more… | See contract for complete list |

---

## Getting Started

### Deploy Contract
```bash
clarinet contract publish nexus-forecast
