# Fugacious

> A decentralized publishing platform on Stacks blockchain with author royalties, reader subscriptions, and DeFi yield generation.

## Overview

Fugacious is a comprehensive Web3 publishing platform that revolutionizes content monetization by combining traditional subscription models with innovative DeFi mechanics. Authors can publish content with tiered access controls, earn royalties from sales, and mint limited edition NFTs. Readers subscribe to access premium content while earning governance tokens through staking. The platform pools subscription funds to generate yield through Stacks DeFi protocols, creating a sustainable revenue model for all participants.

## Key Features

### For Authors
- **Content Publishing**: Upload content with IPFS/Gaia integration and on-chain metadata
- **Tiered Access Control**: Set content access levels (Free, Basic, Premium, Elite)
- **Flexible Monetization**: Choose subscription-only or pay-per-view pricing models
- **Author Royalties**: Earn 95%+ of content revenue with customizable royalty percentages
- **NFT Editions**: Mint limited edition content as tradeable NFTs with resale royalties
- **Reputation System**: Build reputation through quality content and community engagement
- **Collaborative Splits**: Share revenue with co-authors through revenue split contracts
- **Real-time Withdrawals**: Access earnings instantly without platform delays

### For Readers
- **Subscription Tiers**: Choose from Basic (1 STX), Premium (5 STX), or Elite (10 STX) monthly plans
- **Pay-Per-View**: Purchase individual content pieces without subscription commitment
- **Staking Rewards**: Stake STX to earn governance tokens and subscription discounts
- **Governance Rights**: Vote on platform parameters, fee changes, and treasury spending
- **NFT Collecting**: Collect limited edition content NFTs that appreciate over time
- **Yield Generation**: Subscription funds automatically generate DeFi yields
- **Content Discovery**: AI-powered recommendations based on trending and quality metrics

### Platform Innovations

#### DeFi Integration
- **Subscription Pooling**: All subscription payments are pooled for yield generation
- **Multi-Strategy Yield**: Funds allocated across Stacking (50%), DeFi protocols (30%), and reserves (20%)
- **Automated Rebalancing**: Smart contract automatically rebalances portfolio every 30 days
- **Yield Distribution**: Generated returns distributed proportionally to all stakeholders
- **Compounding Options**: Automatically reinvest yields for exponential growth

#### Governance & DAO
- **Token-Weighted Voting**: Governance power based on staked FGC tokens
- **Proposal System**: Create and vote on platform changes, fee adjustments, treasury spends
- **Quorum Requirements**: 10% participation threshold ensures community engagement
- **Execution Framework**: Approved proposals automatically execute on-chain
- **Delegation**: Delegate voting power to trusted community members

#### NFT Marketplace
- **Limited Editions**: Authors create scarcity with edition-limited content NFTs
- **Dynamic Pricing**: Prices increase as editions sell out, rewarding early supporters
- **Resale Royalties**: Authors earn perpetual royalties on all secondary sales
- **Bidding System**: Place bids on NFTs with escrow-protected funds
- **Price Discovery**: Market-driven pricing through active trading

#### Advanced Analytics
- **Content Metrics**: Track views, purchases, ratings, and engagement
- **Trending Algorithm**: Time-weighted popularity scoring surfaces hot content
- **Reputation Scoring**: Multi-factor author reputation with quality, engagement, consistency
- **Reader Insights**: Understand audience preferences and behavior patterns
- **Revenue Analytics**: Detailed breakdowns of earnings across all sources

## Architecture

Fugacious consists of 11 interconnected Clarity smart contracts:

### Core Contracts

**Main Contract** (`fugacious-main.clar`)
- Author registration and verification
- Content publishing and management
- Subscription and pay-per-view purchases
- Revenue distribution and withdrawals
- Emergency controls and admin functions

**Analytics Contract** (`fugacious-analytics.clar`)
- View and purchase tracking
- Content rating system
- Author reputation calculation
- Trending score computation
- Category and genre tagging

**Staking Contract** (`fugacious-staking.clar`)
- STX staking with lock periods (0, 30, 90, 180 days)
- Governance token (FGC) minting and burning
- Tiered benefits (Bronze/Silver/Gold/Platinum)
- Reward calculation and distribution
- Voting power delegation

**Governance Contract** (`fugacious-governance.clar`)
- Proposal creation (parameter changes, treasury spends, verifications)
- Token-weighted voting mechanism
- Quorum and approval threshold checks
- Proposal execution framework
- Voting history and analytics

**Marketplace Contract** (`fugacious-marketplace.clar`)
- SIP-009 compliant NFT implementation
- Edition creation and minting
- Listing and delisting functionality
- Purchase and bidding system
- Royalty enforcement on resales

**Subscription Pool Contract** (`fugacious-subscription-pool.clar`)
- Pooled subscription fund management
- LP token (share) system for deposits
- Withdrawal request and cooldown mechanism
- Yield distribution to shareholders
- Multi-strategy allocation tracking

**Oracle Contract** (`fugacious-oracle.clar`)
- Price feed management (STX/USD, etc.)
- Content quality metrics from AI models
- Market sentiment tracking
- DeFi protocol rate monitoring
- Multi-oracle aggregation for accuracy

**Security Contract** (`fugacious-security.clar`)
- Rate limiting per user per action
- Blacklist and whitelist management
- Role-based access control (RBAC)
- Multi-signature operations for critical functions
- Reentrancy protection and safe math

### Supporting Contracts

**Traits Contract** (`fugacious-traits.clar`)
- Interface definitions for modularity
- Content provider, payment handler, and royalty distributor traits
- Access control and analytics tracker interfaces
- Subscription manager trait

**Deployment Contract** (`fugacious-deployment.clar`)
- Contract registry and version management
- System initialization orchestration
- Upgrade path for contract evolution
- Integration guide and documentation

**Test Suite** (`fugacious-tests.clar`)
- 30+ comprehensive test cases
- Automated test execution
- Coverage across all core functionality
- Success/failure tracking and reporting

## Economic Model

### Revenue Streams

**Platform Fees**
- 5% fee on all transactions (subscriptions, purchases, NFT sales)
- Fees fund platform development, maintenance, and treasury
- Governance can vote to adjust fee percentage

**Subscription Pricing**
- Basic Tier: 1 STX/month - Access basic content
- Premium Tier: 5 STX/month - Access premium content + 5% discount
- Elite Tier: 10 STX/month - Full access + 20% discount + boosted visibility

**Pay-Per-View**
- Authors set custom prices for individual content pieces
- One-time payment grants 30-day access
- No subscription required

**NFT Sales**
- Primary sales: 100% to author minus platform fee
- Secondary sales: Author receives 10-20% royalty perpetually
- Dynamic pricing based on edition scarcity

### Token Economics

**FGC Governance Token**
- 1:1 minting ratio with staked STX
- Non-transferable voting rights
- Burned when STX unstaked
- No maximum supply, elastic based on staking

**Staking Tiers & Benefits**

| Tier | Minimum Stake | Subscription Discount | Content Boost |
|------|---------------|----------------------|---------------|
| Bronze | 10 STX | 5% | No |
| Silver | 25 STX | 10% | Yes |
| Gold | 50 STX | 15% | Yes |
| Platinum | 100 STX | 20% | Yes |

**Lock Period Bonuses**
- No lock: 100% base rewards
- 30 days: 110% rewards (10% bonus)
- 90 days: 125% rewards (25% bonus)
- 180 days: 150% rewards (50% bonus)

**Role Multipliers**
- Authors: 1.5x reward rate
- Active readers: 1.2x reward rate
- Regular users: 1.0x base rate

### Yield Distribution

**Subscription Pool Allocation**
- 50% Stacks Stacking: Secure network, earn BTC rewards
- 30% DeFi Protocols: Lending, liquidity provision for higher APY
- 20% Reserve: Liquidity buffer for withdrawals

**Yield Split**
- 70% to pool shareholders (proportional to shares)
- 20% to staking rewards pool
- 10% to platform treasury

## Smart Contract Functions

### Author Functions

```clarity
;; Register as an author
(register-author)

;; Publish new content
(publish-content 
  (title (string-ascii 256))
  (content-hash (buff 32))
  (tier-required uint)
  (price uint)
  (royalty-percentage uint))

;; Toggle content active status
(toggle-content-status (content-id uint))

;; Withdraw accumulated earnings
(withdraw-earnings)

;; Add revenue split for collaborators
(add-revenue-split 
  (content-id uint) 
  (beneficiary principal) 
  (percentage uint))

;; Create NFT edition
(create-edition
  (content-id uint)
  (total-editions uint)
  (base-price uint)
  (royalty-percentage uint))
```

### Reader Functions

```clarity
;; Subscribe to a tier
(subscribe (tier uint) (auto-renew bool))

;; Purchase individual content
(purchase-content (content-id uint))

;; Check content access
(has-access (reader principal) (content-id uint))

;; Rate content
(rate-content 
  (content-id uint) 
  (rating uint) 
  (review (optional (string-utf8 500))))

;; Mint NFT from edition
(mint-nft (content-id uint) (content-uri (string-ascii 256)))

;; List NFT for sale
(list-nft (token-id uint) (price uint))

;; Buy listed NFT
(buy-nft (token-id uint))
```

### Staking Functions

```clarity
;; Stake STX for governance tokens
(stake (amount uint) (lock-period uint) (is-author bool))

;; Unstake STX after lock period
(unstake (amount uint))

;; Claim staking rewards
(claim-rewards)

;; Compound rewards (re-stake)
(compound-rewards)

;; Delegate voting power
(delegate-votes (delegate principal))
```

### Governance Functions

```clarity
;; Create proposal
(create-proposal
  (proposal-type uint)
  (title (string-utf8 256))
  (description (string-utf8 1024))
  (execution-payload (optional (buff 1024))))

;; Vote on proposal
(vote (proposal-id uint) (vote-type uint))

;; Execute passed proposal
(execute-proposal (proposal-id uint))

;; Cancel own proposal
(cancel-proposal (proposal-id uint))
```

### Pool Functions

```clarity
;; Deposit into subscription pool
(deposit (amount uint))

;; Request withdrawal
(request-withdrawal (shares uint))

;; Process withdrawal after cooldown
(process-withdrawal)

;; Compound pool yields
(compound-yield)
```

## Deployment Guide

### Contract Deployment Order

Deploy contracts in this specific order to avoid dependency issues:

1. `fugacious-traits.clar` - Interface definitions
2. `fugacious-main.clar` - Core platform logic
3. `fugacious-analytics.clar` - Analytics and reputation
4. `fugacious-staking.clar` - Staking and rewards
5. `fugacious-governance.clar` - DAO functionality
6. `fugacious-marketplace.clar` - NFT marketplace
7. `fugacious-subscription-pool.clar` - Yield generation
8. `fugacious-oracle.clar` - Price feeds and metrics
9. `fugacious-security.clar` - Security layer
10. `fugacious-deployment.clar` - System orchestration
11. `fugacious-tests.clar` - Test suite (optional)

### Post-Deployment Setup

**Step 1: Initialize System**
```clarity
(contract-call? .fugacious-deployment initialize-system
  .fugacious-main
  .fugacious-analytics
  .fugacious-staking
  .fugacious-governance
  .fugacious-marketplace
  .fugacious-subscription-pool
  .fugacious-oracle
  .fugacious-security)
```

**Step 2: Configure Main Contract**
```clarity
(contract-call? .fugacious-main update-treasury 'ST1PQHQ...)
```

**Step 3: Authorize Oracles**
```clarity
(contract-call? .fugacious-oracle authorize-oracle 'ST2ORACLE... u90)
```

**Step 4: Fund Reward Pool**
```clarity
(contract-call? .fugacious-staking add-to-reward-pool u100000000)
```

**Step 5: Set Initial Price Feeds**
```clarity
(contract-call? .fugacious-oracle update-price-feed 
  "STX-USD" 
  u1500000 
  u95)
```

**Step 6: Configure Security**
```clarity
(contract-call? .fugacious-security add-multisig-signer 'ST3SIGNER...)
(contract-call? .fugacious-security assign-role 'MODERATOR... "moderator")
```

## Integration Examples

### Frontend Integration

**Connect Wallet**
```javascript
import { AppConfig, UserSession, showConnect } from '@stacks/connect';
import { StacksMainnet } from '@stacks/network';

const appConfig = new AppConfig(['store_write', 'publish_data']);
const userSession = new UserSession({ appConfig });

function authenticate() {
  showConnect({
    appDetails: {
      name: 'Fugacious',
      icon: window.location.origin + '/logo.png',
    },
    redirectTo: '/',
    onFinish: () => {
      window.location.reload();
    },
    userSession,
  });
}
```

**Publish Content**
```javascript
import { openContractCall } from '@stacks/connect';
import { uintCV, bufferCV, stringAsciiCV } from '@stacks/transactions';

async function publishContent(title, contentHash, tier, price) {
  const options = {
    network: new StacksMainnet(),
    contractAddress: 'SP2PQHQ...',
    contractName: 'fugacious-main',
    functionName: 'publish-content',
    functionArgs: [
      stringAsciiCV(title),
      bufferCV(contentHash),
      uintCV(tier),
      uintCV(price),
      uintCV(9500), // 95% royalty
    ],
    onFinish: (data) => {
      console.log('Published:', data.txId);
    },
  };
  
  await openContractCall(options);
}
```

**Subscribe**
```javascript
async function subscribe(tier, autoRenew) {
  const options = {
    network: new StacksMainnet(),
    contractAddress: 'SP2PQHQ...',
    contractName: 'fugacious-main',
    functionName: 'subscribe',
    functionArgs: [
      uintCV(tier),
      trueCV(), // auto-renew
    ],
    onFinish: (data) => {
      console.log('Subscribed:', data.txId);
    },
  };
  
  await openContractCall(options);
}
```

### Backend Services

**Oracle Price Updater**
```javascript
const { makeContractCall, broadcastTransaction } = require('@stacks/transactions');

async function updatePriceFeed() {
  const stxPrice = await fetchSTXPrice(); // From CoinGecko/etc
  
  const txOptions = {
    contractAddress: 'SP2PQHQ...',
    contractName: 'fugacious-oracle',
    functionName: 'update-price-feed',
    functionArgs: [
      stringAsciiCV('STX-USD'),
      uintCV(stxPrice * 1000000),
      uintCV(95),
    ],
    senderKey: process.env.ORACLE_PRIVATE_KEY,
    network: new StacksMainnet(),
  };
  
  const transaction = await makeContractCall(txOptions);
  const broadcastResponse = await broadcastTransaction(transaction);
  console.log('Price updated:', broadcastResponse.txid);
}

// Run every 10 minutes
setInterval(updatePriceFeed, 10 * 60 * 1000);
```

**Content Indexer**
```javascript
const { StacksApiSocketClient } = require('@stacks/blockchain-api-client');

const sc = new StacksApiSocketClient();

sc.subscribeAddressTransactions('SP2PQHQ...fugacious-main', event => {
  if (event.tx_status === 'success') {
    const functionName = event.contract_call?.function_name;
    
    if (functionName === 'publish-content') {
      indexNewContent(event);
    } else if (functionName === 'purchase-content') {
      trackPurchase(event);
    }
  }
});
```

## Security Considerations

### Built-in Security Features

**Rate Limiting**
- 100 actions per 24-hour window per user per action type
- Prevents spam and abuse
- Automatically resets after window expiration

**Access Control**
- Role-based permissions for admin functions
- Multi-signature requirement for critical operations
- Whitelist/blacklist management

**Reentrancy Protection**
- Lock mechanism prevents recursive calls
- Protects against reentrancy attacks
- Automatic lock release after execution

**Input Validation**
- All inputs validated for type and range
- Custom error codes for clear failure reasons
- Prevents invalid state transitions

**Emergency Controls**
- Owner can pause all operations
- Emergency withdrawal for migrations
- Time-locked upgrades through governance

### Best Practices

**For Authors**
- Keep your Stacks wallet secure with hardware wallet
- Regularly withdraw earnings to personal wallet
- Set appropriate tier levels for content value
- Monitor content performance through analytics

**For Readers**
- Start with smaller subscriptions to test platform
- Enable auto-renew for uninterrupted access
- Stake only what you can afford to lock
- Participate in governance to shape platform

**For Developers**
- Always test on testnet before mainnet deployment
- Monitor contract events for anomalies
- Keep oracle price feeds updated regularly
- Implement proper error handling in integrations

## Governance Process

### Creating Proposals

1. **Stake Minimum Tokens**: Must hold 1M+ FGC tokens
2. **Draft Proposal**: Clear title and detailed description
3. **Submit On-Chain**: Call `create-proposal` function
4. **Community Discussion**: 7-day discussion period
5. **Voting Period**: 30-day voting window

### Voting

1. **Review Proposal**: Read description and impact analysis
2. **Cast Vote**: Vote FOR, AGAINST, or ABSTAIN
3. **Voting Power**: Based on FGC token balance
4. **Delegation**: Can delegate to trusted voters

### Execution

1. **Quorum Check**: Must reach 10% participation
2. **Approval Check**: Requires 51%+ FOR votes
3. **Execution**: Any user can trigger execution
4. **Implementation**: Automatic on-chain execution

### Proposal Types

**Parameter Changes**
- Adjust platform fee percentage
- Modify subscription tier pricing
- Update staking lock periods
- Change reward rates

**Treasury Spending**
- Fund development initiatives
- Marketing campaigns
- Security audits
- Community grants

**Author Verification**
- Verify prominent authors
- Revoke verification for violations
- Set verification criteria

**Emergency Actions**
- Pause/unpause contracts
- Blacklist malicious actors
- Emergency fund recovery

## Roadmap

### Phase 1: Launch (Q1 2024)
- ✅ Core smart contracts development
- ✅ Comprehensive testing suite
- ✅ Security audit preparation
- 🔄 Mainnet deployment
- 🔄 Basic web interface

### Phase 2: Growth (Q2 2024)
- 📅 Mobile app development
- 📅 Enhanced content discovery
- 📅 Author verification program
- 📅 Integration with major wallets
- 📅 Marketing campaign launch

### Phase 3: DeFi Expansion (Q3 2024)
- 📅 Additional yield strategies
- 📅 Cross-chain bridge integration
- 📅 Liquidity mining programs
- 📅 Advanced analytics dashboard
- 📅 API for third-party integrations

### Phase 4: Ecosystem (Q4 2024)
- 📅 Creator DAO formation
- 📅 Grant programs for authors
- 📅 Educational content platform
- 📅 Partnership with publishers
- 📅 Multi-language support

## Community & Support

### Get Involved

**For Authors**
- Join our creator Discord channel
- Attend weekly AMAs with the team
- Participate in content challenges
- Share feedback on platform features

**For Readers**
- Follow us on Twitter for updates
- Join governance discussions
- Suggest content categories
- Rate and review content

**For Developers**
- Contribute to open-source codebase
- Build integrations and tools
- Report bugs and security issues
- Propose protocol improvements

### Resources

- **Documentation**: https://docs.fugacious.io
- **GitHub**: https://github.com/fugacious-platform
- **Discord**: https://discord.gg/fugacious
- **Twitter**: https://twitter.com/fugacious_stx
- **Forum**: https://forum.fugacious.io
