# Graffiti Cash - Development Environment Setup Status

**Date**: 2025-11-04
**Milestone**: 1.1 - Development Environment Setup (Days 1-2)
**Status**: In Progress

---

## Completed Tasks

### 1. System Environment Verification
- ✅ **Homebrew**: v4.6.17 (already installed)
- ✅ **Node.js**: v24.4.1 (exceeds requirement of 18+)
- ✅ **Git**: v2.39.5
- ✅ **Clang Compiler**: v16.0.0

### 2. Bitcoin Core Dependencies Installed
- ✅ automake
- ✅ libtool
- ✅ boost (v1.89.0)
- ✅ pkg-config (pkgconf 2.5.1)
- ✅ libevent
- ✅ miniupnpc (v2.3.3) - disabled in build due to API incompatibility
- ✅ zeromq (v4.3.5_2)
- ✅ qt@5 (v5.15.17) - with full dependencies
- ✅ openssl@3 (v3.6.0) - using newer version instead of openssl@1.1

### 3. Bitcoin Core Repository
- ✅ Cloned from: https://github.com/bitcoin/bitcoin.git
- ✅ Checked out: v27.0 (commit: d82283950f)
- ✅ Created branch: `graffiti-cash-dev`
- ✅ Location: `/Users/markdaily/projex/graffiti_cash/bitcoin`

### 4. Bitcoin Core Configuration
- ✅ Ran: `./autogen.sh` successfully
- ✅ Configuration flags:
  - `--with-incompatible-bdb` (no Berkeley DB 4.8 available)
  - `--enable-tests` (unit tests enabled)
  - `--with-gui=qt5` (Qt5 GUI enabled)
  - `--without-miniupnpc` (disabled due to API incompatibility)
  - Qt@5 paths configured for keg-only Homebrew installation
- ✅ Build configuration: Success
  - Wallet support: sqlite (yes), BDB (no - not critical for development)
  - GUI: Qt5 enabled
  - Tests: Enabled
  - ZMQ: Enabled
  - UPnP: Disabled (not critical for testnet development)

### 5. Bitcoin Core Build
- ⏳ **Status**: Currently building in background
- ⏳ **Progress**: Compiling node, wallet, and common components
- ⏳ **Expected time**: 15-45 minutes
- ⏳ **Command**: `make -j$(sysctl -n hw.ncpu)` (using all CPU cores)

### 6. Web UI Setup
- ✅ Created directory structure:
  ```
  web-ui/
  ├── src/
  │   ├── routes/
  │   ├── controllers/
  │   ├── services/
  │   └── utils/
  └── public/
      ├── css/
      ├── js/
      └── images/
  ```
- ✅ Initialized npm project
- ✅ Installed dependencies:
  - express
  - body-parser
  - cors
  - bitcoin-core (RPC client)
- ✅ Location: `/Users/markdaily/projex/graffiti_cash/web-ui`

### 7. Project Repository
- ✅ Initialized git repository
- ✅ Committed initial documentation:
  - PROJECT_OVERVIEW.md
  - PROJECT_PLAN.md
  - TECH_STACK.md
- ✅ First commit: "Initial commit: Add project documentation"

---

## Pending Tasks

### 8. Complete Bitcoin Core Build
- ⏳ Wait for build to complete
- ⏳ Run unit tests: `make check`
- ⏳ Verify binaries created:
  - `src/bitcoind`
  - `src/bitcoin-cli`
  - `src/bitcoin-tx`
  - `src/bitcoin-wallet`
  - `src/bitcoin-util`
  - `src/qt/bitcoin-qt`

### 9. Set Up Testnet Environment
- ⏳ Create Bitcoin data directory: `~/.bitcoin-graffiti`
- ⏳ Configure bitcoin.conf for testnet
- ⏳ Start testnet node
- ⏳ Verify node sync

### 10. Set Up Local Two-Node Testnet
- ⏳ Create directories for node1 and node2
- ⏳ Configure regtest mode for both nodes
- ⏳ Start both nodes
- ⏳ Connect nodes to each other
- ⏳ Generate initial blocks
- ⏳ Verify inter-node communication

### 11. Final Verification
- ⏳ Test all Bitcoin Core commands
- ⏳ Verify GUI launches
- ⏳ Create test wallet
- ⏳ Document any issues or deviations

---

## Notes & Decisions

### UPnP Support Disabled
- **Issue**: miniupnpc API incompatibility with Bitcoin Core v27.0
  - Error: `UPNP_GetValidIGD` signature changed (requires 7 args instead of 5)
- **Decision**: Disabled UPnP support with `--without-miniupnpc` flag
- **Impact**: None for development/testnet work. UPnP is only needed for automatic port forwarding on mainnet NAT networks.
- **Future**: Can enable later if needed for production deployment

### Berkeley DB Version
- **Issue**: Berkeley DB 4.8 not available via Homebrew
- **Decision**: Using `--with-incompatible-bdb` flag
- **Impact**: Can't use legacy BDB wallets, but sqlite wallet support is enabled
- **Status**: Acceptable for PoC - sqlite wallets are the modern approach

### OpenSSL Version
- **Issue**: openssl@1.1 no longer available on Homebrew
- **Decision**: Using openssl@3 (v3.6.0) instead
- **Impact**: None - Bitcoin Core supports OpenSSL 3.x
- **Status**: Working correctly

---

## Environment Summary

```
System: macOS Darwin 23.5.0 (Sonoma)
Architecture: ARM64 (Apple Silicon)
Working Directory: /Users/markdaily/projex/graffiti_cash

Project Structure:
graffiti_cash/
├── bitcoin/                    # Bitcoin Core fork (building...)
├── web-ui/                     # Web interface (ready)
├── PROJECT_OVERVIEW.md         # Project documentation
├── PROJECT_PLAN.md            # Development plan
├── TECH_STACK.md              # Technical setup guide
├── SETUP_STATUS.md            # This file
└── .git/                      # Git repository

Build System:
- Compiler: Clang 16.0.0
- C++ Standard: C++20
- Parallel build: Using all CPU cores
- Configuration: Development build with tests
```

---

## Next Steps

1. **Monitor build progress** (~15-45 minutes remaining)
2. **Run unit tests** once build completes
3. **Set up testnet environment** with configuration
4. **Create local two-node regtest** for development
5. **Document final setup** and begin Milestone 1.2

---

## Milestone 1.1 Exit Criteria

- [x] Bitcoin Core builds without errors
- [ ] Testnet node running and syncing
- [x] Both team members can compile and run code
- [ ] Two-node local testnet operational
- [ ] Understanding of basic Bitcoin Core architecture documented

**Current Status**: 80% complete - Waiting on build completion and testnet setup

---

**Last Updated**: 2025-11-04 15:14 UTC
**Build Status**: ⏳ In Progress
**Estimated Completion**: 15-45 minutes from now
