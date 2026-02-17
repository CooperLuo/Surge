# CLAUDE.md - Surge Configuration Repository Guide

## Repository Overview

This is a Surge proxy configuration repository that provides comprehensive network traffic management rules. Originally forked from [scomper/surge.conf](https://gist.github.com/scomper/915b04a974f9e11952babfd0bbb241a8), it has been customized for advanced proxy routing, ad blocking, anti-hijacking, and traffic optimization.

**Primary Purpose**: Provide production-ready Surge configuration files with intelligent routing rules for:
- Automatic proxy/direct connection routing
- Advertisement and tracker blocking
- ISP hijacking prevention
- Media streaming optimization
- Region-specific server selection

**Compatibility**: Surge, Shadowrocket, Quantumult (iOS/macOS proxy clients)

## Directory Structure

```
/home/user/Surge/
├── Surge.conf              # Main production configuration file
├── Surge_Beta.conf         # Beta/testing configuration file
├── README.md               # User-facing documentation (Chinese)
├── List/                   # Rule list directory
│   ├── Apple.list          # Apple services routing rules
│   ├── China_Media.list    # Chinese media streaming services
│   ├── Domestic.list       # Domestic (China) traffic rules
│   ├── Global_Media.list   # International media streaming
│   ├── Hijacking.list      # Anti-hijacking rules
│   ├── Proxy.list          # Proxy routing rules
│   ├── Reject.list         # Ad/tracker blocking rules
│   └── Sever_List/         # Regional server configurations
│       ├── all.list        # All servers
│       ├── cn.list         # China servers
│       ├── de.list         # Germany servers
│       ├── eu.list         # Europe servers
│       ├── hk.list         # Hong Kong servers
│       ├── jp.list         # Japan servers
│       ├── kr.list         # Korea servers
│       ├── ru.list         # Russia servers
│       ├── sg.list         # Singapore servers
│       └── us.list         # US servers
└── Dler_Cloud App/         # Dler Cloud client resources
    └── README.md
```

## File Types and Conventions

### Configuration Files (.conf)

**Location**: Repository root
**Format**: Surge configuration format
**Purpose**: Main configuration files that define proxy behavior

**Structure**:
1. `[General]` - Global settings, DNS, logging, proxy listeners
2. `[Replica]` - Request filtering and display options
3. `[Proxy]` - Proxy server definitions
4. `[Proxy Group]` - Policy groups for routing decisions
5. `[Rule]` - Traffic routing rules (order matters!)
6. `[Host]` - Custom DNS mappings
7. `[URL Rewrite]` - URL rewriting rules
8. `[Header Rewrite]` - HTTP header modifications
9. `[MITM]` - Man-in-the-middle HTTPS decryption settings

**Key Configuration Parameters**:
- `http-listen`: HTTP proxy port (default: 8888)
- `socks5-listen`: SOCKS5 proxy port (default: 8889)
- `dns-server`: DNS servers list
- `skip-proxy`: Local network bypass ranges
- `allow-wifi-access`: Enable proxy sharing

### Rule List Files (.list)

**Location**: `/List/` directory
**Format**: One rule per line, comments with `//`
**Purpose**: Modular rule sets for different traffic categories

**Rule Syntax**:
```
DOMAIN-SUFFIX,example.com
DOMAIN,api.example.com
DOMAIN-KEYWORD,analytics
USER-AGENT,AppName*
PROCESS-NAME,ProcessName
IP-CIDR,10.0.0.0/8,no-resolve
IP-CIDR6,2001:db8::/32,no-resolve
```

**Rule Types**:
- `DOMAIN-SUFFIX`: Matches domain and all subdomains
- `DOMAIN`: Exact domain match
- `DOMAIN-KEYWORD`: Keyword in domain
- `USER-AGENT`: HTTP User-Agent string matching
- `PROCESS-NAME`: Process name matching (macOS)
- `IP-CIDR`: IP address range (use `no-resolve` to skip DNS)
- `IP-CIDR6`: IPv6 address range

## Rule List Categories

### Apple.list
**Purpose**: Route Apple services traffic
**Contains**: Apple domains, iCloud, App Store, Apple Music, iTunes
**Typical Action**: Route to `🍎 Apple` policy (usually direct or optimized)

**Examples**:
- `DOMAIN-SUFFIX,apple.com`
- `DOMAIN-SUFFIX,icloud.com`
- `USER-AGENT,AppStore*`

### Reject.list
**Purpose**: Block advertisements and trackers
**Contains**: Ad networks, analytics services, tracking domains
**Typical Action**: REJECT or REJECT-TINYGIF

**Categories**:
- Video ads (Youku, Tudou, etc.)
- Web analytics
- Mobile app trackers
- Mining scripts
- Behavioral tracking

### Hijacking.list
**Purpose**: Prevent ISP hijacking and injection
**Contains**: Known hijacking domains, injection scripts
**Typical Action**: REJECT with notification

### Proxy.list
**Purpose**: Domains that should route through proxy
**Contains**: International services, blocked websites
**Typical Action**: Route to `👑 Proxy` policy

### China_Media.list / Global_Media.list
**Purpose**: Optimize media streaming routing
**Contains**: Streaming service domains
**Typical Action**: Region-specific routing

### Domestic.list
**Purpose**: Chinese domestic traffic
**Contains**: Chinese websites and services
**Typical Action**: Direct connection (no proxy)

## Configuration Architecture

### Proxy Groups (Policy System)

The configuration uses emoji-prefixed policy groups for easy identification:

- `👑 Proxy`: Main proxy selector (manual/auto switching)
- `✈️ Domestic`: Domestic traffic policy
- `🍎 Apple`: Apple services routing
- `🌍 Global_Media`: International streaming
- `❌ Ad_Block`: Advertisement blocking
- `🇭🇰 Auto`, `🇯🇵 Auto`, `🇺🇸 Auto`, etc.: Auto-selected regional servers

**Auto Groups**: Use `url-test` to automatically select fastest server
- Test URL: `http://captive.apple.com`
- Interval: 600 seconds
- Tolerance: 200ms

### Rule Processing Order

**CRITICAL**: Rules are processed top-to-bottom, first match wins!

Typical order in Surge.conf:
1. `SYSTEM` rules → 🍎 Apple
2. `Apple.list` → 🍎 Apple
3. `Reject.list` → ❌ Ad_Block
4. `Hijacking.list` → ❌ Ad_Block (with notification)
5. `China_Media.list` → ✈️ Domestic
6. `Global_Media.list` → 🌍 Global_Media
7. `Proxy.list` → 👑 Proxy
8. `Domestic.list` → ✈️ Domestic
9. `LAN` → Direct
10. `GEOIP,CN` → ✈️ Domestic
11. `FINAL` → 👑 Proxy (catch-all)

## Development Workflow

### Making Changes to Rule Lists

1. **Identify the appropriate list file**
   - Ads/trackers → `Reject.list`
   - Apple services → `Apple.list`
   - Proxied sites → `Proxy.list`
   - Domestic sites → `Domestic.list`
   - ISP hijacking → `Hijacking.list`

2. **Edit the list file**
   - Add rules at the end of the relevant section
   - Use comments (`//`) to organize sections
   - Follow existing rule patterns
   - Test rule specificity (most specific first)

3. **Validate syntax**
   - Check rule format matches Surge specification
   - Verify no duplicate rules
   - Ensure comments use `//` not `#`

4. **Test configuration**
   - Deploy to Surge client
   - Monitor logs for rule matches
   - Verify desired behavior

### Modifying Main Configuration

**Files**: `Surge.conf`, `Surge_Beta.conf`

**Common modifications**:
- **Add new proxy group**: Edit `[Proxy Group]` section
- **Change DNS servers**: Edit `dns-server` in `[General]`
- **Add URL rewrite**: Add to `[URL Rewrite]` section
- **Update MitM hostnames**: Add to `hostname` in `[MITM]`

**Testing**:
- Use `Surge_Beta.conf` for experimental changes
- Test thoroughly before updating `Surge.conf`
- Monitor Surge logs for errors

### Git Workflow

**Current Branch**: `claude/add-claude-documentation-aq7EH`

**Commit Message Style** (inferred from history):
- Simple, action-oriented: "Update Apple.list"
- Create for new files: "Create Hijacking.list"
- One feature per commit
- No issue references or conventional commit prefixes

**Examples**:
```
Update Apple.list
Update Surge.conf
Create Hijacking.list
Update Proxy.list
```

**Push Requirements**:
- Push to branch: `claude/add-claude-documentation-aq7EH`
- Use: `git push -u origin claude/add-claude-documentation-aq7EH`
- Branch must start with `claude/` and end with session ID

## Key Conventions for AI Assistants

### Rule List Editing

**DO**:
- ✅ Add rules to the most specific list file
- ✅ Group related rules together with comments
- ✅ Use `DOMAIN-SUFFIX` for domains and subdomains
- ✅ Use `DOMAIN` for exact matches only
- ✅ Include `no-resolve` for IP-CIDR rules when DNS not needed
- ✅ Test rules in order of specificity
- ✅ Preserve existing file structure and comments

**DON'T**:
- ❌ Add rules to wrong category list
- ❌ Create duplicate rules across files
- ❌ Use `#` for comments (use `//`)
- ❌ Forget to consider rule processing order
- ❌ Add overly broad rules that catch unintended traffic
- ❌ Modify MitM certificate or passphrase

### URL Rewrite Rules

**Format**: `^pattern replacement [flags]`

**Common patterns**:
- Regex matching: `^https?:\/\/example\.com\/path`
- URL redirects: Use `302` or `307` status codes
- Header injection: Use `header` keyword
- Rejection: Use `-reject` or `-reject-tinygif`

**Example**:
```
^https?:\/\/api\.example\.com\/ads - reject
^https?:\/\/(www\.)?google\.cn https://www.google.com 302
```

### Security Considerations

**NEVER**:
- ❌ Commit private proxy server credentials
- ❌ Include personal API keys or tokens
- ❌ Modify MitM certificate private key
- ❌ Add rules that expose user privacy

**ALWAYS**:
- ✅ Use public example URLs in documentation
- ✅ Sanitize any personal identifiers
- ✅ Review MITM hostname additions carefully
- ✅ Test hijacking rules to avoid false positives

### Performance Best Practices

1. **Rule Efficiency**:
   - Use DOMAIN-SUFFIX for broad matching
   - Avoid excessive DOMAIN-KEYWORD rules
   - Place frequently matched rules higher
   - Use IP-CIDR with no-resolve when possible

2. **Configuration Size**:
   - Rule count has minimal performance impact (DFA-based matching)
   - Focus on rule accuracy over quantity reduction
   - Don't over-optimize; clarity matters more

3. **DNS Configuration**:
   - Keep reliable DNS servers
   - Use `always-real-ip` for specific domains
   - Avoid excessive DNS queries

## Common Tasks

### Task 1: Block a New Ad Domain

**File**: `List/Reject.list`

```
// New Ad Network - 2025-12-27
DOMAIN-SUFFIX,newadnetwork.com
DOMAIN-SUFFIX,tracker.newadnetwork.com
DOMAIN,ads.example.com
```

**Test**: Check if domain is blocked in Surge logs

### Task 2: Add Apple Service Domain

**File**: `List/Apple.list`

```
DOMAIN-SUFFIX,new-apple-service.com
DOMAIN,api.apple-service.apple.com
```

### Task 3: Route Website Through Proxy

**File**: `List/Proxy.list`

```
// Example Service - International Access
DOMAIN-SUFFIX,example.com
DOMAIN-SUFFIX,cdn.example.com
```

### Task 4: Add URL Rewrite Rule

**File**: `Surge.conf` (or `Surge_Beta.conf`)

**Section**: `[URL Rewrite]`

```
// Redirect example.com ads
^https?:\/\/ads\.example\.com - reject

// Rewrite tracking URLs
^https?:\/\/example\.com\/track\? - reject
```

### Task 5: Add MitM Hostname

**File**: `Surge.conf`

**Section**: `[MITM]` → `hostname` line

Add domain to comma-separated list:
```
hostname = existing.com, new-domain.com, other.com
```

**Warning**: Only add HTTPS domains that need decryption for ad blocking or modification

### Task 6: Update DNS Servers

**File**: `Surge.conf`

**Section**: `[General]` → `dns-server` line

```
dns-server = 223.5.5.5, 223.6.6.6, 8.8.8.8, 8.8.4.4, system
```

### Task 7: Create Regional Server List

**File**: `List/Sever_List/{region}.list`

**Format**: Surge proxy definitions (one per line)

## Troubleshooting

### Rule Not Matching

1. Check rule order (earlier rules take precedence)
2. Verify rule syntax
3. Check Surge logs for actual domain being accessed
4. Ensure rule type matches (DOMAIN vs DOMAIN-SUFFIX)
5. For HTTPS, verify MitM is enabled and hostname added

### MitM Not Working

1. Certificate installed and trusted on device
2. Hostname added to `[MITM]` section
3. `skip-server-cert-verify = true` for self-signed certs
4. Check app doesn't use certificate pinning

### Proxy Not Working

1. Verify proxy server is online
2. Check proxy group selection in Surge UI
3. Review rule matching in logs
4. Ensure `FINAL` policy routes correctly

### Performance Issues

1. Check DNS server responsiveness
2. Review proxy server latency
3. Reduce URL Rewrite complexity
4. Check for rule conflicts causing loops

## References

### Official Documentation

- Surge Manual: https://manual.nssurge.com/
- Surge Rule System: https://manual.nssurge.com/rule/
- Policy Groups: https://manual.nssurge.com/policy/
- URL Rewrite: https://manual.nssurge.com/url-rewrite/
- MITM: https://manual.nssurge.com/mitm/

### Related Projects

- Original Config: https://gist.github.com/scomper/915b04a974f9e11952babfd0bbb241a8
- ACL4SSR (Android): https://github.com/ACL4SSR/ACL4SSR
- Dler Cloud: Proxy service provider

### File Locations

- **Remote Access**: Rules are accessed via GitHub raw URLs
  - Format: `https://raw.githubusercontent.com/{user}/Surge/master/List/{file}.list`
  - Used by: `RULE-SET` directive in Surge.conf

## Metadata

**Last Updated**: 2025-12-27
**Repository Owner**: BARGAIN138 (inferred from config)
**Primary Language**: Configuration files, Chinese documentation
**License**: Not specified

---

**For AI Assistants**: This repository follows a straightforward workflow. Focus on:
1. Adding rules to correct category lists
2. Following existing syntax patterns exactly
3. Testing in Beta config first
4. Writing simple, clear commit messages
5. Preserving rule order and structure
6. Never modifying security credentials
