# Graffiti Cash - Project Plan

## Timeline: 8 Weeks (2 Months)

**Start Date**: Week of 2025-11-04  
**Target Completion**: Week of 2025-12-30  
**Team Size**: 2 developers  
**Budget**: €200

---

## Phase 1: Foundation & Architecture (Weeks 1-2)

### Milestone 1.1: Development Environment Setup
**Timeline**: Days 1-2  
**Owner**: Both team members

**Deliverables:**
- [ ] Bitcoin Core repository forked and cloned
- [ ] Local build environment configured
- [ ] Testnet node running and syncing
- [ ] Development tools installed (IDE, debugger, git)
- [ ] Two-node local testnet operational

**KPIs:**
- Bitcoin Core builds without errors
- Testnet sync completes to current height
- Both team members can compile and run code

**Exit Criteria:**
- Team can modify, compile, and test Bitcoin Core locally
- Understanding of basic Bitcoin Core architecture documented

---

### Milestone 1.2: Core Data Structures
**Timeline**: Days 3-5  
**Owner**: Developer 1 (lead), Developer 2 (review)

**Deliverables:**
- [ ] `GraffitiMetadata` class implemented
- [ ] `CTxOut` modified to include optional graffiti
- [ ] Serialization/deserialization methods working
- [ ] Unit tests for data structures (≥80% coverage)
- [ ] Documentation of structure fields

**KPIs:**
- All unit tests pass
- Memory footprint < 400 bytes per inscription
- Serialization roundtrip preserves all fields
- Code review completed by peer

**Exit Criteria:**
- Can create, serialize, and deserialize graffiti metadata
- Tests confirm data integrity through save/load cycles

---

### Milestone 1.3: Consensus Rules & Validation
**Timeline**: Days 6-7  
**Owner**: Developer 2 (lead), Developer 1 (review)

**Deliverables:**
- [ ] 280-byte message size limit enforced
- [ ] Tag format validation (32-byte hash)
- [ ] Timestamp validation (within block time window)
- [ ] Optional graffiti handling (backward compatibility)
- [ ] Validation unit tests

**KPIs:**
- Oversized messages rejected at consensus layer
- Invalid formats cause proper error messages
- Backward compatibility maintained (non-graffiti txs work)
- Block validation performance impact < 5%

**Exit Criteria:**
- Invalid graffiti transactions rejected correctly
- Valid transactions with/without graffiti both accepted

---

### Milestone 1.4: Cryptographic Implementation
**Timeline**: Days 8-10  
**Owner**: Both team members

**Deliverables:**
- [ ] ECDH shared secret derivation
- [ ] AES-256-GCM encryption/decryption functions
- [ ] Tag generation (SHA256 of author secret)
- [ ] Author identity management
- [ ] Crypto unit tests (≥90% coverage)

**KPIs:**
- Encryption/decryption roundtrip succeeds
- Performance: < 1ms per encryption operation
- Tag generation deterministic and consistent
- Uses existing Bitcoin crypto libraries (no new dependencies)

**Exit Criteria:**
- Can encrypt message for recipient public key
- Recipient can decrypt using their private key
- Tags are consistent across multiple generations

---

### Phase 1 Success Criteria:
- ✓ Complete development environment operational
- ✓ Core data structures implemented and tested
- ✓ Consensus validation rules working
- ✓ Cryptographic primitives functional
- ✓ All unit tests passing (≥80% coverage)

---

## Phase 2: Wallet Integration (Weeks 3-4)

### Milestone 2.1: RPC Command Implementation
**Timeline**: Days 11-14  
**Owner**: Developer 1 (lead), Developer 2 (review)

**Deliverables:**
- [ ] `inscribecoin <address> <amount> <message>` RPC command
- [ ] `listinscriptions [count]` RPC command
- [ ] `gettaghistory <tag>` RPC command
- [ ] `generateauthortag` RPC command
- [ ] RPC documentation and examples

**KPIs:**
- All 4 RPC commands functional
- Response time < 100ms for list operations
- Error handling for invalid inputs
- Help text available for each command

**Exit Criteria:**
- Can inscribe message via bitcoin-cli
- Can retrieve and decrypt inscriptions
- Tag history retrieval works correctly

---

### Milestone 2.2: Wallet Database Extensions
**Timeline**: Days 15-17  
**Owner**: Developer 2 (lead), Developer 1 (review)

**Deliverables:**
- [ ] Author secret storage in wallet.dat
- [ ] Tag indexing for quick lookup
- [ ] Graffiti metadata persistence
- [ ] Database migration script
- [ ] Backup/restore testing

**KPIs:**
- Author secrets persist across wallet restarts
- Tag lookup time < 10ms
- Database size increase < 1KB per inscription
- No data loss during wallet backup/restore

**Exit Criteria:**
- Author identities survive wallet restart
- Can query historical inscriptions efficiently

---

### Milestone 2.3: Transaction Creation with Graffiti
**Timeline**: Days 18-21  
**Owner**: Both team members

**Deliverables:**
- [ ] Modified coin selection considering graffiti
- [ ] "Inscribe on send" workflow implementation
- [ ] Re-encryption logic for forwarding coins
- [ ] Transaction size optimization
- [ ] Integration tests (multi-wallet scenarios)

**KPIs:**
- Successfully send coins with inscriptions
- Re-encryption works (Bob → Charlie scenario)
- Transaction size overhead < 400 bytes per inscription
- Integration tests pass (≥3 wallet scenarios)

**Exit Criteria:**
- Alice can inscribe to Bob
- Bob can read Alice's message
- Bob can forward to Charlie (with re-encryption)
- Charlie can read the message

---

### Phase 2 Success Criteria:
- ✓ Wallet can create inscribed transactions
- ✓ Wallet can receive and decrypt inscriptions
- ✓ RPC interface fully functional
- ✓ Multi-wallet forwarding works correctly
- ✓ Author identity management operational

---

## Phase 3: User Interface (Weeks 5-6)

### Milestone 3.1: Backend API Server
**Timeline**: Days 22-25  
**Owner**: Developer 1 (lead), Developer 2 (review)

**Deliverables:**
- [ ] Node.js Express server setup
- [ ] RPC wrapper library for Bitcoin Core
- [ ] RESTful API endpoints for UI
- [ ] Authentication/session management (basic)
- [ ] API documentation

**KPIs:**
- API response time < 200ms
- Handles concurrent requests (≥10 simultaneous)
- Error handling and logging implemented
- API docs complete with examples

**Exit Criteria:**
- Frontend can call all necessary operations via API
- API properly wraps Bitcoin Core RPC commands

---

### Milestone 3.2: Web Interface - Core Features
**Timeline**: Days 26-28  
**Owner**: Developer 2 (lead), Developer 1 (review)

**Deliverables:**
- [ ] Wallet balance and address display
- [ ] Send coins form with inscription field
- [ ] List of received coins with graffiti
- [ ] Basic CSS styling (clean, minimal)
- [ ] Responsive design (desktop focus)

**KPIs:**
- UI loads in < 2 seconds
- All core operations accessible via UI
- No JavaScript errors in console
- Works in Chrome, Firefox, Safari

**Exit Criteria:**
- User can send inscribed coins via web UI
- User can view received inscriptions
- UI is intuitive for basic operations

---

### Milestone 3.3: Graffiti-Specific Features
**Timeline**: Days 29-31  
**Owner**: Both team members

**Deliverables:**
- [ ] Tag history viewer (timeline of messages by tag)
- [ ] Author identity manager (create/switch identities)
- [ ] Message search and filter
- [ ] Tag visualization (color-coding per tag)
- [ ] Export graffiti history (JSON/CSV)

**KPIs:**
- Tag history loads ≤ 100 messages in < 1 second
- Search returns results in < 500ms
- Can manage ≥ 5 author identities
- Visual distinction between different tags

**Exit Criteria:**
- User can view all messages by a specific tag
- User can create and switch between author identities
- Search and filter work correctly

---

### Milestone 3.4: Cloud Deployment
**Timeline**: Days 32-33  
**Owner**: Developer 1

**Deliverables:**
- [ ] Cloud server provisioned (DigitalOcean/Hetzner)
- [ ] Bitcoin testnet node deployed
- [ ] Web UI hosted and accessible
- [ ] SSL certificate configured
- [ ] Basic monitoring setup

**KPIs:**
- Server uptime > 95%
- External access working via HTTPS
- Node syncs and stays current
- Monthly cost ≤ €30

**Budget Allocation:** €50

**Exit Criteria:**
- Demo accessible via public URL
- Multiple users can connect simultaneously
- Node remains synced with testnet

---

### Phase 3 Success Criteria:
- ✓ Web interface functional and accessible
- ✓ All graffiti features usable via UI
- ✓ Cloud deployment operational
- ✓ Multi-user testing successful
- ✓ UI/UX adequate for demonstration

---

## Phase 4: Testing & Documentation (Weeks 7-8)

### Milestone 4.1: Comprehensive Testing
**Timeline**: Days 34-38  
**Owner**: Both team members

**Deliverables:**
- [ ] End-to-end test suite (≥10 scenarios)
- [ ] Security testing (basic vulnerability scan)
- [ ] Performance benchmarks
- [ ] Multi-wallet integration tests
- [ ] Bug fixes from testing

**Test Scenarios:**
1. Alice inscribes → Bob receives → Bob reads ✓
2. Alice uses same tag → Multiple messages show consistent identity ✓
3. Charlie can't decrypt Alice→Bob message ✗
4. Tag reveals no info about Alice ✓
5. Metadata respects 280-char limit ✓
6. Oversized messages rejected ✗
7. Invalid tag format rejected ✗
8. Bob forwards to Charlie → Charlie can read ✓
9. Re-encryption preserves message content ✓
10. Backward compatibility (old nodes validate blocks) ✓

**KPIs:**
- All critical tests pass (100%)
- Zero critical security vulnerabilities found
- Performance benchmarks meet targets:
  - Transaction size overhead < 400 bytes
  - Encryption time < 1ms
  - Validation overhead < 5%
  - Tag lookup time < 10ms

**Exit Criteria:**
- All test scenarios documented with results
- Critical bugs fixed
- Performance meets specifications

---

### Milestone 4.2: Energy Efficiency Analysis
**Timeline**: Days 39-40  
**Owner**: Developer 2

**Deliverables:**
- [ ] Transaction size comparison (with/without graffiti)
- [ ] Block validation performance impact
- [ ] Blockchain size growth projections
- [ ] CPU/memory usage analysis
- [ ] Energy efficiency report

**KPIs:**
- Transaction size increase measured (target < 400 bytes)
- Validation time impact measured (target < 5%)
- Blockchain size growth calculated
- Comparison with vanilla Bitcoin documented

**Exit Criteria:**
- Quantitative data on energy/resource impact
- Written analysis of scalability implications

---

### Milestone 4.3: Documentation Suite
**Timeline**: Days 41-44  
**Owner**: Both team members

**Deliverables:**
- [ ] Technical architecture document
- [ ] API reference documentation
- [ ] User guide (wallet operations)
- [ ] Developer setup guide
- [ ] Cryptographic specification
- [ ] Known limitations document

**KPIs:**
- Documentation covers all features
- New developer can set up environment using guide
- User guide tested with non-technical user
- All code documented (inline comments)

**Exit Criteria:**
- Complete documentation package ready
- Peer review of all documents completed

---

### Milestone 4.4: Demo Preparation
**Timeline**: Days 45-49  
**Owner**: Both team members

**Deliverables:**
- [ ] Demo video (5-7 minutes)
  - Wallet UI demonstration
  - Live inscription demo
  - Tag history demonstration
  - Message decryption on receive
  - Privacy/anonymity explanation
- [ ] Presentation slides (15-20 slides)
- [ ] Demo script and talking points
- [ ] Research findings report
- [ ] Future roadmap document

**KPIs:**
- Demo video professionally produced
- All key features demonstrated
- Clear narrative flow
- Technical accuracy verified

**Exit Criteria:**
- Demo video complete and reviewed
- Presentation materials ready
- Project artifacts organized and archived

---

### Phase 4 Success Criteria:
- ✓ Comprehensive testing completed
- ✓ Energy efficiency documented
- ✓ Full documentation suite available
- ✓ Demo materials professionally prepared
- ✓ Project ready for presentation

---

## Overall Success Criteria

### Technical Validation
- [ ] **Anonymous Inscription**: Users can inscribe with consistent tags
- [ ] **Holder-Only Reading**: Only current holder decrypts messages
- [ ] **Immutable Attribution**: Tags and timestamps never change
- [ ] **Energy Efficiency**: Overhead < 5% vs. vanilla Bitcoin
- [ ] **Functional Wallet**: UI supports all graffiti operations

### Quality Metrics
- [ ] **Code Coverage**: ≥80% unit test coverage
- [ ] **Documentation**: Complete user and developer guides
- [ ] **Performance**: All KPIs met or exceeded
- [ ] **Stability**: Demo runs without crashes for 30+ minutes
- [ ] **Security**: No critical vulnerabilities identified

### Deliverables Checklist
- [ ] Working proof-of-concept on testnet
- [ ] Web-based wallet interface
- [ ] Technical documentation suite
- [ ] Demo video and presentation
- [ ] Research findings report
- [ ] Open-source repository with README

---

## Key Performance Indicators (KPIs)

### Development Velocity
- **Sprint Completion**: Complete 100% of planned milestones per phase
- **Code Quality**: ≥80% unit test coverage maintained
- **Bug Rate**: < 5 critical bugs per phase
- **Review Turnaround**: Code reviews completed within 24 hours

### Technical Performance
- **Transaction Overhead**: < 400 bytes per inscription
- **Encryption Speed**: < 1ms per operation
- **Validation Impact**: < 5% overhead vs. vanilla Bitcoin
- **Tag Lookup**: < 10ms query time
- **UI Responsiveness**: < 2 second page loads

### Resource Utilization
- **Budget Adherence**: Stay within €200 total budget
- **Timeline Adherence**: Complete within 8 weeks
- **Cloud Costs**: ≤ €30/month for hosting
- **Storage Growth**: < 1KB per inscription in wallet.dat

### Quality Assurance
- **Test Pass Rate**: 100% of critical tests passing
- **Documentation Coverage**: 100% of features documented
- **Security Issues**: 0 critical vulnerabilities
- **Uptime**: > 95% for demo deployment

---

## Risk Register

| Risk | Probability | Impact | Mitigation | Owner |
|------|-------------|--------|------------|-------|
| Cryptographic implementation too complex | Medium | High | Start simple (hash-based tags), defer ZK proofs | Dev 1 |
| Bitcoin Core fork difficult to build | Low | High | Have backup minimal UTXO chain plan | Both |
| Timeline slip due to scope creep | High | Medium | Strict feature freeze after Week 4 | Both |
| Re-encryption bugs | Medium | Medium | Extensive integration testing in Week 3-4 | Dev 2 |
| UI development takes longer than expected | Medium | Low | Fall back to CLI-only if needed | Dev 2 |
| Cloud budget exceeded | Low | Low | Use local dev, cloud only for final demo | Dev 1 |
| Testnet sync issues | Medium | Low | Have local regtest as backup | Both |
| Team member unavailability | Low | High | Cross-train on all components | Both |

---

## Communication & Coordination

### Daily Standups
- **When**: Every morning, 15 minutes
- **Format**: What did you do? What will you do? Any blockers?
- **Tool**: In-person or video call

### Weekly Reviews
- **When**: End of each week (Friday)
- **Duration**: 1 hour
- **Agenda**: Review milestones, demo progress, plan next week
- **Deliverable**: Written summary of accomplishments

### Phase Gate Reviews
- **When**: End of each phase (Weeks 2, 4, 6, 8)
- **Duration**: 2 hours
- **Participants**: Full team
- **Purpose**: Validate phase completion, adjust plan if needed
- **Deliverable**: Go/No-go decision for next phase

### Code Reviews
- **Process**: All code reviewed before merge
- **Timeline**: Within 24 hours of PR submission
- **Tool**: Git pull requests with inline comments
- **Standard**: At least 1 approval required

---

## Budget Breakdown

| Category | Allocation | Actual | Notes |
|----------|-----------|--------|-------|
| **Cloud Computing** | €100 | | |
| - Development server | €50 | | Month 1 |
| - Production server | €50 | | Month 2 |
| **Testing Infrastructure** | €50 | | |
| - Load testing services | €30 | | |
| - Additional testnet nodes | €20 | | |
| **Tools & Services** | €30 | | |
| - Domain name | €10 | | For demo |
| - SSL certificate | €10 | | For HTTPS |
| - Hosting (demo site) | €10 | | |
| **Buffer** | €20 | | Contingency |
| **TOTAL** | **€200** | | |

---

## Definition of Done

A milestone is "done" when:
1. All deliverables completed and tested
2. Code reviewed and merged to main branch
3. Unit tests passing (≥80% coverage for that component)
4. Documentation updated
5. Demo-able to team member
6. KPIs measured and recorded
7. Exit criteria met

The project is "done" when:
1. All 4 phases completed
2. Overall success criteria met
3. Demo video recorded
4. Documentation complete
5. Repository organized and public-ready
6. Presentation delivered

---

## Next Steps After PoC

### Immediate (Weeks 9-10)
- Gather feedback from demo
- Document lessons learned
- Create detailed future roadmap
- Write research paper/blog post

### Short-term (Months 3-6)
- Implement graffiti chains (multiple inscriptions per coin)
- Add multimedia support
- Enhanced privacy features
- Mobile wallet prototype

### Long-term (6+ months)
- Security audit
- Mainnet deployment considerations
- Community building
- Research publications

---

**Version**: 1.0  
**Last Updated**: 2025-11-04  
**Status**: Active Development  
**Next Review**: End of Week 2 (Phase 1 gate review)
