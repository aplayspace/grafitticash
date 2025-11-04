# Graffiti Cash - Technical Stack & Setup Guide

## Overview

This guide provides detailed instructions for setting up the development environment for Graffiti Cash. Follow these steps sequentially to ensure a smooth setup process.

---

## System Requirements

### Hardware
- **CPU**: 4+ cores recommended (2 minimum)
- **RAM**: 8GB minimum, 16GB recommended
- **Storage**: 50GB free space (for Bitcoin testnet blockchain)
- **Network**: Stable broadband connection

### Operating Systems Supported
- **Linux**: Ubuntu 22.04/24.04 LTS (recommended)
- **macOS**: 12.0+ (Monterey or newer)
- **Windows**: WSL2 with Ubuntu 22.04 (not native Windows)

---

## Core Technology Stack

### Programming Languages
- **C++17**: Bitcoin Core modifications
- **JavaScript/Node.js**: Web interface backend
- **HTML/CSS/JavaScript**: Frontend UI
- **Python 3.8+**: Testing scripts and utilities
- **Bash**: Build scripts and automation

### Frameworks & Libraries
- **Bitcoin Core v27.0**: Base blockchain implementation
- **Express.js**: Web server framework
- **OpenSSL 1.1+**: Cryptographic operations
- **BerkeleyDB 4.8**: Wallet database
- **Boost 1.71+**: C++ utilities

### Development Tools
- **Git**: Version control
- **GCC 9+ or Clang 10+**: C++ compiler
- **Make/Autotools**: Build system
- **Node.js 18+**: JavaScript runtime
- **npm**: Package manager
- **VS Code or CLion**: IDE (recommended)

---

## Installation Instructions

### 1. System Preparation (Ubuntu/Debian)

```bash
# Update package lists
sudo apt-get update
sudo apt-get upgrade -y

# Install build essentials
sudo apt-get install -y \
    build-essential \
    libtool \
    autotools-dev \
    automake \
    pkg-config \
    bsdmainutils \
    python3 \
    curl \
    git

# Install Bitcoin Core dependencies
sudo apt-get install -y \
    libevent-dev \
    libboost-system-dev \
    libboost-filesystem-dev \
    libboost-test-dev \
    libboost-thread-dev \
    libminiupnpc-dev \
    libzmq3-dev \
    libqt5gui5 \
    libqt5core5a \
    libqt5dbus5 \
    qttools5-dev \
    qttools5-dev-tools

# Install BerkeleyDB 4.8 (wallet database)
sudo apt-get install -y software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install -y libdb4.8-dev libdb4.8++-dev

# Install SSL development libraries
sudo apt-get install -y libssl-dev

# Install Node.js and npm (for web UI)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify installations
gcc --version        # Should be 9.0+
g++ --version        # Should be 9.0+
node --version       # Should be 18.0+
npm --version        # Should be 9.0+
python3 --version    # Should be 3.8+
```

### 2. System Preparation (macOS)

```bash
# Install Homebrew (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies
brew install \
    automake \
    libtool \
    boost \
    pkg-config \
    libevent \
    miniupnpc \
    zeromq \
    qt5 \
    berkeley-db@4 \
    openssl@1.1

# Install Node.js
brew install node

# Verify installations
gcc --version
node --version
npm --version
python3 --version
```

### 3. Clone Bitcoin Core

```bash
# Create development directory
mkdir -p ~/dev/graffiti-cash
cd ~/dev/graffiti-cash

# Clone Bitcoin Core (stable release)
git clone https://github.com/bitcoin/bitcoin.git
cd bitcoin

# Checkout stable release
git checkout v27.0

# Create a new branch for Graffiti Cash development
git checkout -b graffiti-cash-dev
```

### 4. Build Bitcoin Core (Initial Test)

```bash
# Generate build configuration
./autogen.sh

# Configure build
# Use --with-incompatible-bdb if BerkeleyDB 5.x is installed
./configure \
    --with-incompatible-bdb \
    --enable-tests \
    --with-gui=qt5

# Build (this will take 15-45 minutes depending on hardware)
make -j$(nproc)  # Linux
# or
make -j$(sysctl -n hw.ncpu)  # macOS

# Run unit tests to verify build
make check

# If successful, you should see "All tests passed"
```

### 5. Set Up Testnet Environment

```bash
# Create data directory for testnet
mkdir -p ~/.bitcoin-graffiti

# Create bitcoin.conf configuration file
cat > ~/.bitcoin-graffiti/bitcoin.conf << EOF
# Graffiti Cash Testnet Configuration
testnet=1
server=1
rpcuser=graffiti_user
rpcpassword=graffiti_pass_$(openssl rand -hex 16)
rpcallowip=127.0.0.1
rpcport=18332

# Logging
debug=1
logtimestamps=1

# Connection settings
maxconnections=20
EOF

# Start testnet node
./src/bitcoind -datadir=$HOME/.bitcoin-graffiti -daemon

# Wait for startup (10-15 seconds)
sleep 15

# Check node status
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti getblockchaininfo

# You should see testnet blockchain info
# Initial sync will take 1-2 hours
```

### 6. Install Node.js Dependencies (for Web UI)

```bash
# Create web interface directory
mkdir -p ~/dev/graffiti-cash/web-ui
cd ~/dev/graffiti-cash/web-ui

# Initialize npm project
npm init -y

# Install core dependencies
npm install express body-parser cors

# Install Bitcoin RPC client
npm install bitcoin-core

# Install development dependencies
npm install --save-dev nodemon

# Create basic project structure
mkdir -p src/{routes,controllers,services,utils}
mkdir -p public/{css,js,images}
```

### 7. IDE Setup (VS Code - Recommended)

```bash
# Install VS Code (if not already installed)
# Ubuntu:
sudo snap install code --classic

# macOS:
brew install --cask visual-studio-code

# Install recommended extensions
code --install-extension ms-vscode.cpptools
code --install-extension ms-vscode.cmake-tools
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode

# Open project in VS Code
cd ~/dev/graffiti-cash/bitcoin
code .
```

### VS Code Configuration Files

Create `.vscode/settings.json`:
```json
{
  "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools",
  "C_Cpp.default.compilerPath": "/usr/bin/g++",
  "C_Cpp.default.cppStandard": "c++17",
  "C_Cpp.default.includePath": [
    "${workspaceFolder}/src",
    "${workspaceFolder}/src/leveldb/include",
    "/usr/include"
  ],
  "files.exclude": {
    "**/.git": true,
    "**/.DS_Store": true,
    "**/build": true
  },
  "editor.formatOnSave": true,
  "editor.tabSize": 4
}
```

Create `.vscode/tasks.json`:
```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build Bitcoin Core",
      "type": "shell",
      "command": "make",
      "args": ["-j$(nproc)"],
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": ["$gcc"]
    },
    {
      "label": "Run Tests",
      "type": "shell",
      "command": "make",
      "args": ["check"],
      "group": "test"
    }
  ]
}
```

---

## Development Workflow Setup

### Git Configuration

```bash
# Configure git for the project
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Set up pre-commit hooks
cd ~/dev/graffiti-cash/bitcoin
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
# Run clang-format on modified C++ files
git diff --cached --name-only --diff-filter=ACMR | grep -E '\.(cpp|h)$' | \
while read file; do
    clang-format -i "$file"
    git add "$file"
done
EOF

chmod +x .git/hooks/pre-commit
```

### Testing Framework Setup

```bash
# Bitcoin Core uses Boost.Test for unit tests
# Tests are in src/test/

# Run specific test
./src/test/test_bitcoin --run_test=suite_name/test_name

# Run all tests with verbose output
./src/test/test_bitcoin --log_level=all

# For functional tests (Python)
cd test/functional
./test_runner.py --help
```

### Local Two-Node Testnet Setup

```bash
# Create directories for two nodes
mkdir -p ~/.bitcoin-graffiti-node1
mkdir -p ~/.bitcoin-graffiti-node2

# Configure node 1
cat > ~/.bitcoin-graffiti-node1/bitcoin.conf << EOF
regtest=1
server=1
rpcuser=graffiti_user
rpcpassword=test123
rpcport=18443
port=18444
[regtest]
connect=127.0.0.1:18555
EOF

# Configure node 2
cat > ~/.bitcoin-graffiti-node2/bitcoin.conf << EOF
regtest=1
server=1
rpcuser=graffiti_user
rpcpassword=test123
rpcport=18543
port=18555
[regtest]
connect=127.0.0.1:18444
EOF

# Start both nodes
./src/bitcoind -datadir=$HOME/.bitcoin-graffiti-node1 -daemon
./src/bitcoind -datadir=$HOME/.bitcoin-graffiti-node2 -daemon

# Generate initial blocks on node 1
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti-node1 -regtest createwallet "test"
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti-node1 -regtest generatetoaddress 101 $(./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti-node1 -regtest getnewaddress)

# Verify both nodes are connected
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti-node1 -regtest getpeerinfo
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti-node2 -regtest getblockcount
```

---

## Cloud Deployment Setup (Week 6)

### DigitalOcean Droplet Setup

```bash
# Create droplet (via web UI or CLI)
# Choose: Ubuntu 22.04, 2 vCPU, 4GB RAM, 80GB SSD (~€24/month)

# SSH into droplet
ssh root@your-droplet-ip

# Run the same installation steps as above
# Then configure for production:

# Install nginx for web server
sudo apt-get install -y nginx certbot python3-certbot-nginx

# Configure firewall
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw allow 18333/tcp # Bitcoin testnet
sudo ufw enable

# Set up SSL certificate
sudo certbot --nginx -d your-domain.com

# Configure nginx reverse proxy
sudo nano /etc/nginx/sites-available/graffiti-cash

# Add configuration (see nginx.conf in project)
sudo ln -s /etc/nginx/sites-available/graffiti-cash /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### Process Management with PM2

```bash
# Install PM2 for Node.js process management
npm install -g pm2

# Start web server
cd ~/graffiti-cash/web-ui
pm2 start src/server.js --name graffiti-web

# Start Bitcoin daemon
pm2 start bitcoind --name graffiti-node -- -datadir=/root/.bitcoin-graffiti

# Save PM2 configuration
pm2 save
pm2 startup

# Monitor processes
pm2 status
pm2 logs
```

---

## Project Structure

```
graffiti-cash/
├── bitcoin/                          # Bitcoin Core fork
│   ├── src/
│   │   ├── graffiti/                # NEW: Graffiti-specific code
│   │   │   ├── metadata.h           # Graffiti data structures
│   │   │   ├── metadata.cpp
│   │   │   ├── crypto.h             # Encryption/decryption
│   │   │   ├── crypto.cpp
│   │   │   ├── tags.h               # Tag generation
│   │   │   └── tags.cpp
│   │   ├── primitives/
│   │   │   ├── transaction.h        # MODIFIED: Add graffiti to CTxOut
│   │   │   └── transaction.cpp
│   │   ├── wallet/
│   │   │   ├── rpcwallet.cpp        # MODIFIED: Add RPC commands
│   │   │   └── wallet.h             # MODIFIED: Author identity storage
│   │   └── test/
│   │       └── graffiti_tests.cpp   # NEW: Graffiti unit tests
│   ├── test/
│   │   └── functional/
│   │       └── feature_graffiti.py  # NEW: Functional tests
│   └── doc/
│       └── graffiti-spec.md         # NEW: Technical specification
├── web-ui/                           # Web interface
│   ├── src/
│   │   ├── server.js                # Express server
│   │   ├── routes/                  # API routes
│   │   ├── controllers/             # Business logic
│   │   └── services/                # Bitcoin RPC wrapper
│   ├── public/
│   │   ├── index.html               # Main UI
│   │   ├── css/
│   │   └── js/
│   └── package.json
├── docs/                             # Documentation
│   ├── PROJECT_OVERVIEW.md
│   ├── PROJECT_PLAN.md
│   ├── TECH_STACK.md                # This file
│   ├── API.md                       # API documentation
│   └── USER_GUIDE.md
└── scripts/                          # Utility scripts
    ├── setup.sh                     # Automated setup
    ├── test-graffiti.sh             # Test scenarios
    └── deploy.sh                    # Deployment script
```

---

## Useful Commands Reference

### Bitcoin Core Commands

```bash
# Start/stop daemon
./src/bitcoind -datadir=$HOME/.bitcoin-graffiti -daemon
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti stop

# Get blockchain info
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti getblockchaininfo

# Create wallet
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti createwallet "mywallet"

# Get new address
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti getnewaddress

# Send transaction
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti sendtoaddress <address> <amount>

# Check balance
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti getbalance

# Get transaction details
./src/bitcoin-cli -datadir=$HOME/.bitcoin-graffiti gettransaction <txid>

# Generate blocks (regtest only)
./src/bitcoin-cli -regtest generatetoaddress <nblocks> <address>
```

### Graffiti-Specific Commands (To Be Implemented)

```bash
# Inscribe message
./src/bitcoin-cli inscribecoin <address> <amount> "Your message here"

# List inscriptions
./src/bitcoin-cli listinscriptions 10

# Get tag history
./src/bitcoin-cli gettaghistory <tag_hash>

# Generate author tag
./src/bitcoin-cli generateauthortag
```

### Build & Test Commands

```bash
# Clean build
make clean

# Rebuild from scratch
make -j$(nproc)

# Run unit tests
make check

# Run specific functional test
test/functional/test_runner.py feature_graffiti

# Run all functional tests
test/functional/test_runner.py

# Check code formatting
clang-format -i src/graffiti/*.cpp src/graffiti/*.h
```

### Development Helpers

```bash
# Find TODO/FIXME in code
grep -rn "TODO\|FIXME" src/graffiti/

# Check for memory leaks (requires valgrind)
valgrind --leak-check=full ./src/test/test_bitcoin

# Profile code performance
perf record ./src/bitcoind
perf report

# Monitor log files
tail -f ~/.bitcoin-graffiti/testnet3/debug.log
```

---

## Troubleshooting

### Build Issues

**Problem**: BerkeleyDB version mismatch
```bash
# Solution: Install BDB 4.8 specifically
sudo apt-get install -y libdb4.8-dev libdb4.8++-dev
# Or use --with-incompatible-bdb flag
./configure --with-incompatible-bdb
```

**Problem**: Boost not found
```bash
# Solution: Install Boost development packages
sudo apt-get install -y libboost-all-dev
```

**Problem**: OpenSSL errors
```bash
# Solution: Install OpenSSL 1.1 development headers
sudo apt-get install -y libssl-dev
```

### Runtime Issues

**Problem**: Testnet won't sync
```bash
# Check connections
./src/bitcoin-cli getconnectioncount

# Try different DNS seeds
./src/bitcoind -datadir=$HOME/.bitcoin-graffiti -testnet -addnode=testnet-seed.bitcoin.jonasschnelli.ch

# Check firewall
sudo ufw status
```

**Problem**: RPC connection refused
```bash
# Check if daemon is running
ps aux | grep bitcoind

# Check RPC settings in bitcoin.conf
cat ~/.bitcoin-graffiti/bitcoin.conf

# Try with explicit credentials
./src/bitcoin-cli -rpcuser=graffiti_user -rpcpassword=graffiti_pass getblockchaininfo
```

### Common Errors

**Error**: "error while loading shared libraries"
```bash
# Solution: Update library cache
sudo ldconfig
```

**Error**: "configure: error: libdb_cxx headers missing"
```bash
# Solution: Install BerkeleyDB development packages
sudo apt-get install -y libdb++-dev
```

**Error**: "Python test framework not found"
```bash
# Solution: Install Python dependencies
pip3 install pyzmq
```

---

## Resources & Documentation

### Official Bitcoin Documentation
- Bitcoin Core Developer Guide: https://bitcoin.org/en/developer-guide
- Bitcoin Core API Reference: https://developer.bitcoin.org/reference/
- Bitcoin Improvement Proposals: https://github.com/bitcoin/bips

### Cryptography Resources
- ECDH: https://en.wikipedia.org/wiki/Elliptic-curve_Diffie%E2%80%93Hellman
- AES-GCM: https://en.wikipedia.org/wiki/Galois/Counter_Mode
- OpenSSL Documentation: https://www.openssl.org/docs/

### Development Tools
- Bitcoin Stack Exchange: https://bitcoin.stackexchange.com/
- Bitcoin Core PR Review Club: https://bitcoincore.reviews/
- Mastering Bitcoin (book): https://github.com/bitcoinbook/bitcoinbook

---

## Next Steps

After completing this setup:

1. **Verify Installation**
   - Run all verification commands
   - Ensure testnet is syncing
   - Confirm you can compile and run Bitcoin Core

2. **Read Documentation**
   - Review PROJECT_OVERVIEW.md
   - Read PROJECT_PLAN.md
   - Familiarize with Bitcoin Core source structure

3. **Start Development**
   - Begin with Week 1 tasks from PROJECT_PLAN.md
   - Create feature branch: `git checkout -b feature/graffiti-metadata`
   - Make first modifications to transaction structure

4. **Join Communication Channels**
   - Set up daily standup schedule
   - Configure code review workflow
   - Establish shared documentation

---

## Support & Contact

For setup issues or questions:
- Review troubleshooting section above
- Check Bitcoin Core developer documentation
- Consult with team member during daily standup

---

**Version**: 1.0  
**Last Updated**: 2025-11-04  
**Maintained By**: Graffiti Cash Development Team
