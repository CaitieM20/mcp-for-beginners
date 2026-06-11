# MCP Security Controls - June 2026 Update

> **Current Standard**: This document reflects [MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/) security requirements and official [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices).

The Model Context Protocol (MCP) has matured significantly with enhanced security controls addressing both traditional software security and AI-specific threats. This document provides comprehensive security controls for secure MCP implementations aligned with the OWASP MCP Top 10 framework.

## 🏔️ Hands-On Security Training

For practical, hands-on security implementation experience, we recommend the **[MCP Security Summit Workshop (Sherpa)](https://azure-samples.github.io/sherpa/)** - a comprehensive guided expedition to securing MCP servers in Azure using a "vulnerable → exploit → fix → validate" methodology.

All security controls in this document align with the **[OWASP MCP Azure Security Guide](https://microsoft.github.io/mcp-azure-security-guide/)**, which provides reference architectures and Azure-specific implementation guidance for the OWASP MCP Top 10 risks.

## **MANDATORY Security Requirements**

### **Critical Prohibitions from MCP Specification:**

> **FORBIDDEN**: MCP servers **MUST NOT** accept any tokens that were not explicitly issued for the MCP server
>
> **REQUIRED**: MCP servers implementing authorization **MUST** verify ALL inbound requests, independently of any client-supplied `_meta` value
>
> **REQUIRED**: Clients **MUST** validate the `iss` parameter on authorization responses per [RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207) (SEP-2468)
>
> **REQUIRED**: Clients performing Dynamic Client Registration **MUST** declare an OpenID Connect `application_type` (SEP-837)
>
> **MANDATORY**: MCP proxy servers using static client IDs **MUST** obtain user consent for each dynamically registered client

---

## 1. **Authentication & Authorization Controls**

### **External Identity Provider Integration**

**Current MCP Standard (2026-07-28)** requires MCP servers to delegate authentication to external identity providers, with hardened auth flows building on RFC 9207, SEP-2468, SEP-837, SEP-2352, SEP-2207, and SEP-2351:

**OWASP MCP Risk Addressed**: [MCP07 - Insufficient Authentication & Authorization](https://microsoft.github.io/mcp-azure-security-guide/mcp/mcp07-authz/)

**Security Benefits:**
1. **Eliminates Custom Authentication Risks**: Reduces vulnerability surface by avoiding custom authentication implementations
2. **Enterprise-Grade Security**: Leverages established identity providers like Microsoft Entra ID with advanced security features
3. **Centralized Identity Management**: Simplifies user lifecycle management, access control, and compliance auditing
4. **Multi-Factor Authentication**: Inherits MFA capabilities from enterprise identity providers
5. **Conditional Access Policies**: Benefits from risk-based access controls and adaptive authentication

**Implementation Requirements:**
- **Token Audience Validation**: Verify all tokens are explicitly issued for the MCP server
- **Issuer Verification (RFC 9207, SEP-2468)**: Validate the `iss` parameter on authorization responses matches the expected AS
- **OIDC `application_type` (SEP-837)**: Declare `web` or `native` during DCR so the AS can enforce the correct redirect-URI and PKCE rules
- **Issuer-Bound Credentials (SEP-2352)**: Treat credentials, refresh tokens, and registration data as bound to the issuing AS; re-register on AS change
- **Refresh-Token Profile (SEP-2207)**: Follow the OIDC refresh-token rules for OIDC ASes
- **`.well-known` Discovery Suffix (SEP-2351)**: Use `{issuer}/.well-known/oauth-authorization-server/{path-suffix}` (or the OIDC equivalent) for multi-tenant ASes
- **Client ID Metadata Documents (CIMD)**: Prefer CIMD over RFC 7591 Dynamic Client Registration. RFC 7591 DCR remains supported for at least 12 months but is **deprecated**.
- **Signature Verification**: Cryptographic validation of token integrity
- **Expiration Enforcement**: Strict enforcement of token lifetime limits
- **Scope Validation**: Ensure tokens contain appropriate permissions for requested operations

### **Authorization Logic Security**

**Critical Controls:**
- **Comprehensive Authorization Audits**: Regular security reviews of all authorization decision points
- **Fail-Safe Defaults**: Deny access when authorization logic cannot make a definitive decision
- **Permission Boundaries**: Clear separation between different privilege levels and resource access
- **Audit Logging**: Complete logging of all authorization decisions for security monitoring
- **Regular Access Reviews**: Periodic validation of user permissions and privilege assignments

## 2. **Token Security & Anti-Passthrough Controls**

**OWASP MCP Risk Addressed**: [MCP01 - Token Mismanagement & Secret Exposure](https://microsoft.github.io/mcp-azure-security-guide/mcp/mcp01-token-mismanagement/)

### **Token Passthrough Prevention**

**Token passthrough is explicitly prohibited** in the MCP Authorization Specification due to critical security risks:

**Security Risks Addressed:**
- **Control Circumvention**: Bypasses essential security controls like rate limiting, request validation, and traffic monitoring
- **Accountability Breakdown**: Makes client identification impossible, corrupting audit trails and incident investigation
- **Proxy-Based Exfiltration**: Enables malicious actors to use servers as proxies for unauthorized data access
- **Trust Boundary Violations**: Breaks downstream service trust assumptions about token origins
- **Lateral Movement**: Compromised tokens across multiple services enable broader attack expansion

**Implementation Controls:**
```yaml
Token Validation Requirements:
  audience_validation: MANDATORY
  issuer_verification: MANDATORY  
  signature_check: MANDATORY
  expiration_enforcement: MANDATORY
  scope_validation: MANDATORY
  
Token Lifecycle Management:
  rotation_frequency: "Short-lived tokens preferred"
  secure_storage: "Azure Key Vault or equivalent"
  transmission_security: "TLS 1.3 minimum"
  replay_protection: "Implemented via nonce/timestamp"
```

### **Secure Token Management Patterns**

**Best Practices:**
- **Short-Lived Tokens**: Minimize exposure window with frequent token rotation
- **Just-in-Time Issuance**: Issue tokens only when needed for specific operations
- **Secure Storage**: Use hardware security modules (HSMs) or secure key vaults
- **Token Binding**: Bind tokens to specific clients or operations where possible
- **Monitoring & Alerting**: Real-time detection of token misuse or unauthorized access patterns

## 3. **Per-Request `_meta` Validation Controls**

MCP `2026-07-28` removed protocol-level sessions. There is no `initialize` handshake and no `Mcp-Session-Id`. Each request carries its own context in a `_meta` object, which must be treated as untrusted input.

### **Attack Vectors Addressed**

- **Capability Spoofing**: A client falsely advertising `clientCapabilities` to unlock server behavior it should not see
- **Protocol Version Downgrade**: A client claiming an older `protocolVersion` to opt out of newer security defaults
- **`_meta` Schema Abuse**: Oversized or deeply nested values used for DoS or to smuggle payloads into downstream loggers
- **Trace Context Injection**: Malicious `traceparent` / `tracestate` / `baggage` values used to poison observability backends or leak PII

### **Mandatory `_meta` Controls**

```yaml
Allow-Listed Keys:
  recognised_namespaces:
    - "io.modelcontextprotocol/*"     # core protocol metadata
    - "<your-extension-reverse-dns>"  # only extensions you implement
  unknown_keys: "Ignore; do not forward"

Version and Capability Policy:
  protocolVersion:
    allow_list: "Server-side allow-list of supported revision dates"
    on_mismatch: "Reject with explicit error"
  clientCapabilities:
    enforcement: "Server-side policy; do not trust client self-report for authz"

Size and Depth Limits:
  max_bytes: "Server-defined cap (e.g., 8 KiB)"
  max_depth: "Server-defined cap (e.g., 8 levels)"
  on_violation: "Reject before parsing further"

Authentication Independence:
  source_of_truth: "Validated bearer token only"
  forbidden: "Authenticating users from _meta values"

W3C Trace Context (`traceparent`, `tracestate`, `baggage`):
  validation: "Conform to W3C grammar; reject malformed"
  size_caps: "Per W3C recommendations"
  baggage_policy: "No PII; treat as a public channel"
  tenant_isolation: "Start a new trace at tenant boundaries"
```

### **Transport Security**

- **HTTPS Enforcement**: All MCP traffic over TLS 1.3
- **Required HTTP Headers**: Streamable HTTP servers **MUST** require `Mcp-Method` and `Mcp-Name` on every POST so gateways can authorize and route without parsing the body. Tools that need to forward custom headers do so via the `x-mcp-header` mechanism.
- **Certificate Pinning**: For critical connections to prevent MITM attacks

### **State that Used to Live in Sessions**

Server state that previously rode on `Mcp-Session-Id` now lives in **server-minted handles**: the server returns an opaque ID from one tool call (for example a job ID or cursor) and the client passes it back as an argument to subsequent calls. Handles **MUST** be issued by the server, bound to the authenticated user, and validated on every use. The server is free to back them with whatever storage best fits its scale model.

## 4. **AI-Specific Security Controls**

**OWASP MCP Risks Addressed**:
- [MCP06 - Intent Flow Subversion](https://microsoft.github.io/mcp-azure-security-guide/mcp/mcp06-prompt-injection/)
- [MCP03 - Tool Poisoning](https://microsoft.github.io/mcp-azure-security-guide/mcp/mcp03-tool-poisoning/)
- [MCP05 - Command Injection & Execution](https://microsoft.github.io/mcp-azure-security-guide/mcp/mcp05-command-injection/)

### **Prompt Injection Defense**

**Microsoft Prompt Shields Integration:**
```yaml
Detection Mechanisms:
  - "Advanced ML-based instruction detection"
  - "Contextual analysis of external content"
  - "Real-time threat pattern recognition"
  
Protection Techniques:
  - "Spotlighting trusted vs untrusted content"
  - "Delimiter systems for content boundaries"  
  - "Data marking for content source identification"
  
Integration Points:
  - "Azure Content Safety service"
  - "Real-time content filtering"
  - "Threat intelligence updates"
```

**Implementation Controls:**
- **Input Sanitization**: Comprehensive validation and filtering of all user inputs
- **Content Boundary Definition**: Clear separation between system instructions and user content
- **Instruction Hierarchy**: Proper precedence rules for conflicting instructions
- **Output Monitoring**: Detection of potentially harmful or manipulated outputs

### **Tool Poisoning Prevention**

**Tool Security Framework:**
```yaml
Tool Definition Protection:
  validation:
    - "Schema validation against expected formats"
    - "Content analysis for malicious instructions" 
    - "Parameter injection detection"
    - "Hidden instruction identification"
  
  integrity_verification:
    - "Cryptographic hashing of tool definitions"
    - "Digital signatures for tool packages"
    - "Version control with change auditing"
    - "Tamper detection mechanisms"
  
  monitoring:
    - "Real-time change detection"
    - "Behavioral analysis of tool usage"
    - "Anomaly detection for execution patterns"
    - "Automated alerting for suspicious modifications"
```

**Dynamic Tool Management:**
- **Approval Workflows**: Explicit user consent for tool modifications
- **Rollback Capabilities**: Ability to revert to previous tool versions
- **Change Auditing**: Complete history of tool definition modifications
- **Risk Assessment**: Automated evaluation of tool security posture

## 5. **Confused Deputy Attack Prevention**

### **OAuth Proxy Security**

**Attack Prevention Controls:**
```yaml
Client Registration:
  preferred_pattern:
    - "Client ID Metadata Document (CIMD) fetched by the AS"
    - "RFC 7591 DCR remains supported for at least 12 months but is deprecated"
  static_client_protection:
    - "Explicit user consent for dynamic registration"
    - "Consent bypass prevention mechanisms"
    - "Cookie-based consent validation"
    - "Redirect URI strict validation"

  authorization_flow:
    - "PKCE implementation (OAuth 2.1)"
    - "iss validation on authorization responses (RFC 9207, SEP-2468)"
    - "OIDC application_type declared during registration (SEP-837)"
    - "State parameter validation"
    - "Authorization code binding"
    - "Nonce verification for ID tokens"
```

**Implementation Requirements:**
- **User Consent Verification**: Never skip consent screens for dynamic client registration
- **`iss` Validation**: Validate the `iss` parameter on authorization responses per RFC 9207 to block mix-up attacks
- **Redirect URI Validation**: Strict whitelist-based validation of redirect destinations
- **Authorization Code Protection**: Short-lived codes with single-use enforcement
- **Client Identity Verification**: Robust validation of client credentials and metadata; prefer CIMD over static IDs and over RFC 7591 DCR

## 6. **Tool Execution Security**

### **Sandboxing & Isolation**

**Container-Based Isolation:**
```yaml
Execution Environment:
  containerization: "Docker/Podman with security profiles"
  resource_limits:
    cpu: "Configurable CPU quotas"
    memory: "Memory usage restrictions"
    disk: "Storage access limitations"
    network: "Network policy enforcement"
  
  privilege_restrictions:
    user_context: "Non-root execution mandatory"
    capability_dropping: "Remove unnecessary Linux capabilities"
    syscall_filtering: "Seccomp profiles for syscall restriction"
    filesystem: "Read-only root with minimal writable areas"
```

**Process Isolation:**
- **Separate Process Contexts**: Each tool execution in isolated process space
- **Inter-Process Communication**: Secure IPC mechanisms with validation
- **Process Monitoring**: Runtime behavior analysis and anomaly detection
- **Resource Enforcement**: Hard limits on CPU, memory, and I/O operations

### **Least Privilege Implementation**

**Permission Management:**
```yaml
Access Control:
  file_system:
    - "Minimal required directory access"
    - "Read-only access where possible"
    - "Temporary file cleanup automation"
    
  network_access:
    - "Explicit allowlist for external connections"
    - "DNS resolution restrictions" 
    - "Port access limitations"
    - "SSL/TLS certificate validation"
  
  system_resources:
    - "No administrative privilege elevation"
    - "Limited system call access"
    - "No hardware device access"
    - "Restricted environment variable access"
```

## 7. **Supply Chain Security Controls**

**OWASP MCP Risk Addressed**: [MCP04 - Software Supply Chain Attacks & Dependency Tampering](https://microsoft.github.io/mcp-azure-security-guide/mcp/mcp04-supply-chain/)

### **Dependency Verification**

**Comprehensive Component Security:**
```yaml
Software Dependencies:
  scanning: 
    - "Automated vulnerability scanning (GitHub Advanced Security)"
    - "License compliance verification"
    - "Known vulnerability database checks"
    - "Malware detection and analysis"
  
  verification:
    - "Package signature verification"
    - "Checksum validation"
    - "Provenance attestation"
    - "Software Bill of Materials (SBOM)"

AI Components:
  model_verification:
    - "Model provenance validation"
    - "Training data source verification" 
    - "Model behavior testing"
    - "Adversarial robustness assessment"
  
  service_validation:
    - "Third-party API security assessment"
    - "Service level agreement review"
    - "Data handling compliance verification"
    - "Incident response capability evaluation"
```

### **Continuous Monitoring**

**Supply Chain Threat Detection:**
- **Dependency Health Monitoring**: Continuous assessment of all dependencies for security issues
- **Threat Intelligence Integration**: Real-time updates on emerging supply chain threats
- **Behavioral Analysis**: Detection of unusual behavior in external components
- **Automated Response**: Immediate containment of compromised components

## 8. **Monitoring & Detection Controls**

**OWASP MCP Risk Addressed**: [MCP08 - Lack of Audit and Telemetry](https://microsoft.github.io/mcp-azure-security-guide/mcp/mcp08-telemetry/)

### **Security Information and Event Management (SIEM)**

**Comprehensive Logging Strategy:**
```yaml
Authentication Events:
  - "All authentication attempts (success/failure)"
  - "Token issuance and validation events"
  - "Authorization decisions and policy evaluations"
  - "DCR / CIMD registration and consent events"

Tool Execution:
  - "Tool invocation details and parameters"
  - "Execution duration and resource usage"
  - "Output generation and content analysis"
  - "Error conditions and exception handling"

Security Events:
  - "Potential prompt injection attempts"
  - "Tool poisoning detection events"
  - "Anomalous _meta payloads (oversize, unknown keys, capability spoofing)"
  - "Unusual access patterns and anomalies"
```

### **Trace Context Propagation**

MCP `2026-07-28` reserves W3C Trace Context (`traceparent`, `tracestate`) and `baggage` as keys inside `_meta` so a single request can be stitched across host, client, and server in an OpenTelemetry backend. With protocol-level Logging deprecated, OTel is the recommended telemetry backbone.

**Trace Context Controls:**
- Validate `traceparent` against the W3C grammar; reject malformed values
- Cap `tracestate` and `baggage` size per W3C guidance
- Treat `baggage` as a public channel; never include PII or secrets
- Start a new trace ID at tenant or trust boundaries to avoid cross-tenant correlation

### **Real-Time Threat Detection**

**Behavioral Analytics:**
- **User Behavior Analytics (UBA)**: Detection of unusual user access patterns
- **Entity Behavior Analytics (EBA)**: Monitoring of MCP server and tool behavior
- **Machine Learning Anomaly Detection**: AI-powered identification of security threats
- **Threat Intelligence Correlation**: Matching observed activities against known attack patterns

## 9. **Incident Response & Recovery**

### **Automated Response Capabilities**

**Immediate Response Actions:**
```yaml
Threat Containment:
  credential_management:
    - "Immediate token revocation"
    - "Account lockout procedures"
    - "Access privilege revocation"

  system_isolation:
    - "Network segmentation activation"
    - "Service isolation protocols"
    - "Communication channel restriction"

Recovery Procedures:
  credential_rotation:
    - "Automated token refresh"
    - "API key regeneration"
    - "Certificate renewal"
  
  system_restoration:
    - "Clean state restoration"
    - "Configuration rollback"
    - "Service restart procedures"
```

### **Forensic Capabilities**

**Investigation Support:**
- **Audit Trail Preservation**: Immutable logging with cryptographic integrity
- **Evidence Collection**: Automated gathering of relevant security artifacts
- **Timeline Reconstruction**: Detailed sequence of events leading to security incidents
- **Impact Assessment**: Evaluation of compromise scope and data exposure

## **Key Security Architecture Principles**

### **Defense in Depth**
- **Multiple Security Layers**: No single point of failure in security architecture
- **Redundant Controls**: Overlapping security measures for critical functions
- **Fail-Safe Mechanisms**: Secure defaults when systems encounter errors or attacks

### **Zero Trust Implementation**
- **Never Trust, Always Verify**: Continuous validation of all entities and requests
- **Principle of Least Privilege**: Minimal access rights for all components
- **Micro-Segmentation**: Granular network and access controls

### **Continuous Security Evolution**
- **Threat Landscape Adaptation**: Regular updates to address emerging threats
- **Security Control Effectiveness**: Ongoing evaluation and improvement of controls
- **Specification Compliance**: Alignment with evolving MCP security standards

---

## **Implementation Resources**

### **Official MCP Documentation**
- [MCP Specification (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/)
- [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)
- [MCP Authorization Specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)

### **OWASP MCP Security Resources**
- [OWASP MCP Azure Security Guide](https://microsoft.github.io/mcp-azure-security-guide/) - Comprehensive OWASP MCP Top 10 with Azure implementation
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) - Official OWASP MCP security risks
- [MCP Security Summit Workshop (Sherpa)](https://azure-samples.github.io/sherpa/) - Hands-on security training for MCP on Azure

### **Microsoft Security Solutions**
- [Microsoft Prompt Shields](https://learn.microsoft.com/azure/ai-services/content-safety/concepts/jailbreak-detection)
- [Azure Content Safety](https://learn.microsoft.com/azure/ai-services/content-safety/)
- [GitHub Advanced Security](https://github.com/security/advanced-security)
- [Azure Key Vault](https://learn.microsoft.com/azure/key-vault/)

### **Security Standards**
- [OAuth 2.0 Security Best Practices (RFC 9700)](https://datatracker.ietf.org/doc/html/rfc9700)
- [OWASP Top 10 for Large Language Models](https://genai.owasp.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

> **Important**: These security controls reflect MCP Specification 2026-07-28. Always verify against the latest [official documentation](https://modelcontextprotocol.io/specification/2026-07-28/) as standards continue to evolve.

## What's Next

- Return to: [Security Module Overview](./README.md)
- Continue to: [Module 3: Getting Started](../03-GettingStarted/README.md)
