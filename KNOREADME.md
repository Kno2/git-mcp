# Kno2 Secure Git MCP Server

**Package:** `@kno2/git-mcp`  
**Upstream:** `@cyanheads/git-mcp-server` v2.6.5  
**Status:** Internal Kno2 fork (NOT for upstream contribution)

---

## Security Status

### GHSA-3q26-f695-pp76: ✅ FIXED in Upstream v2.6.5

The command injection vulnerability ([GHSA-3q26-f695-pp76](https://github.com/advisories/GHSA-3q26-f695-pp76)) that prompted this fork has been **fixed in upstream version 2.6.5**.

**Evidence:**
- ✅ Uses `spawn` instead of `exec` - No shell interpretation  
- ✅ Array-based arguments - No string concatenation injection  
- ✅ Input validation via `validateGitArgs()` - Sanitizes arguments  
- ✅ `cross-spawn` for Node.js - Proper Windows PATH resolution  
- ✅ `GIT_BASE_DIR` sandboxing - Directory restriction  

**Source:** `src/services/git/providers/cli/utils/runtime-adapter.ts` lines 1-320

### Security Enhancements in v2.6.5

| Version | Security Fix |
|---------|-------------|
| v2.6.2 | Enhanced path traversal detection |
| v2.5.7 | Added `GIT_BASE_DIR` sandboxing |
| v2.5.0+ | Migrated from `exec` to `spawn` (command injection fix) |

---

## Why This Fork Exists

This fork was created on 2026-02-11 as a **security precaution** when Kno2 discovered GHSA-3q26-f695-pp76 during MCP security review. At the time of fork creation, we were reviewing version 1.x documentation which referenced the vulnerable `exec` pattern.

**Upon forking version 2.6.5, we discovered:**
- The vulnerability has been fixed in upstream  
- The codebase uses secure `spawn` pattern throughout  
- Multiple security enhancements have been added  

**Decision:** Maintain this fork as Kno2's **internal secure version** with:
- Kno2 branding and internal-only publishing  
- SecOps-reviewed security posture  
- Full control over security updates  
- No dependency on upstream maintainer response time  

---

## Kno2-Specific Changes

### Package Configuration
- **Name:** `@kno2/git-mcp` (from `@cyanheads/git-mcp-server`)
- **Version:** `2.6.5-kno2.1` (upstream version + Kno2 patch number)
- **Private:** Yes (`"private": true` prevents public npm publishing)
- **Registry:** GitHub Packages `@kno2` scope (internal only)
- **Author:** Kno2 DataOps

### Future Enhancements (Planned)
- Custom Kno2-specific git workflows
- Integration with Kno2 ActionTracker for audit logging
- Kno2 branding in MCP tool descriptions
- Enhanced HIPAA compliance logging

---

## Installation

**Internal Kno2 developers only:**

```bash
# Configure npm to use GitHub Packages for @kno2 scope
echo "@kno2:registry=https://npm.pkg.github.com" >> ~/.npmrc

# Authenticate (requires GitHub PAT with read:packages scope)
npm login --registry=https://npm.pkg.github.com

# Install
npm install -g @kno2/git-mcp@2.6.5-kno2.1
```

**MCP Configuration (`.mcp.json`):**

```json
{
  "git": {
    "command": "npx",
    "args": ["-y", "@kno2/git-mcp@2.6.5-kno2.1"],
    "env": {
      "GIT_BASE_DIR": "${GIT_BASE_DIR}"
    }
  }
}
```

---

## Upstream Synchronization

**Policy:** Monitor upstream for security patches quarterly.

**Process:**
1. Check upstream releases: `git fetch upstream && git log HEAD..upstream/main`
2. Review for security fixes: `git diff HEAD..upstream/main | grep -i "security\|vulnerability"`
3. If security patch found:
   - Cherry-pick fix: `git cherry-pick <commit-sha>`
   - Increment Kno2 version: `npm version patch` (e.g., 2.6.5-kno2.2)
   - Run security tests: `bun test`
   - Publish: `npm publish`
4. Update security review document

**Next Review:** 2026-05-11 (Q2 2026)

---

## Security Review

**Reviewed by:** DataOps (2026-02-11)  
**Next Review:** SecOps (pending ai-748)  
**Approval Status:** ✅ DataOps Approved, ⏸️ Awaiting SecOps  
**Tracking:** IS-2499 (IT Security Review - MCP Server Approval)  

**Documents:**
- Security Review: `_outbox/governance/2026-02-11-git-mcp-security-review/GIT-MCP-SECURITY-REVIEW.md`
- Fork Plan: `_outbox/governance/2026-02-11-git-mcp-security-review/FORK-AND-FIX-IMPLEMENTATION-PLAN.md`
- Executive Summary: `_outbox/governance/2026-02-11-git-mcp-security-review/EXECUTIVE-SUMMARY-FOR-SECOPS.md`

---

## Maintenance

**Owner:** Kno2 DataOps  
**Maintainer:** Dan Marshall (dmarshall@kno2.com)  
**Repository:** https://github.com/Kno2/git-mcp  
**Issues:** https://github.com/Kno2/git-mcp/issues  

**NEVER contribute this fork back to upstream.** This is Kno2's internal secure version.

---

**Last Updated:** 2026-02-11
