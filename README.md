# Cloud-Based Security Incidents – Summary

**Author:** Aysha Imran Cader  
**Course:** Advanced Applications of Cybersecurity in Cloud Computing  
**Type:** Case Study  

---

## 📌 Abstract
Cloud computing has increased cyber risks alongside its benefits. This report analyses two major cloud-based security incidents, identifying root causes, impacts, and mitigation strategies using frameworks such as COBIT 5, MITRE ATT&CK, OWASP, ISO/IEC 27001, and NIST CSF. :contentReference[oaicite:0]{index=0}  

---

## 📚 Key Concepts
- Cloud security risks (Azure, SaaS, PaaS)
- Ransomware attacks
- Credential compromise
- Vulnerability exploitation
- Governance frameworks (COBIT 5, NIST, ISO)

---

## 🧩 Frameworks Used
### 1. COBIT 5
- Focuses on governance and management of IT
- Key domains:
  - EDM (Evaluate, Direct, Monitor)
  - APO (Align, Plan, Organise)
  - BAI (Build, Acquire, Implement)
  - DSS (Deliver, Service, Support)
  - MEA (Monitor, Evaluate, Assess)

### 2. MITRE ATT&CK
- Maps attacker techniques across stages:
  - Initial Access
  - Privilege Escalation
  - Lateral Movement
  - Impact

### 3. OWASP Top 10
- Identifies web application vulnerabilities
- Focus on authentication, access control, and input validation

### 4. ISO/IEC 27001 & NIST CSF
- Risk-based security management
- Core functions: Identify, Protect, Detect, Respond, Recover

---

## 🧪 Case Study 1: Marks & Spencer (M&S) Ransomware Attack

### 🔍 Summary
- Attack compromised customer data and disrupted operations
- Occurred via Azure-based cloud systems
- Linked to ransomware group (e.g., DragonForce)

### 💥 Impact
- Operational disruption (online orders paused)
- Reputational damage
- Financial losses (~£700M impact)
- Legal and regulatory risks (GDPR)

### ⚠️ Root Causes
1. **Social Engineering**
   - Attackers impersonated employees
   - Weak identity verification

2. **Lack of Advanced Threat Detection**
   - No real-time monitoring
   - Poor anomaly detection

3. **Exploited Vulnerabilities**
   - NTDS.dit file exposure
   - Weak access controls

### 🛠️ Recommendations
- Multi-factor authentication (MFA)
- Employee training and awareness
- Zero Trust architecture
- SIEM + XDR implementation
- Continuous monitoring

---

## 🧪 Case Study 2: Commvault Azure Breach (2025)

### 🔍 Summary
- Zero-day vulnerability (CVE-2025-3928)
- Exploited SaaS backup platform
- Enabled remote code execution

### 💥 Impact
- Risk to customer data integrity
- Exposure of Microsoft 365 credentials
- Multi-tenant cloud risks

### ⚠️ Root Causes
1. **Zero-Day Vulnerability**
   - Unknown flaw in web server
   - Poor input validation

2. **Credential Compromise**
   - Weak authentication controls
   - Misconfigured access policies

3. **Security Lifecycle Gaps**
   - Lack of secure coding practices
   - Insufficient vulnerability scanning

### 🛠️ Recommendations
- Secure SDLC implementation
- Regular patching and vulnerability scans
- Strong RBAC and least privilege access
- Conditional access policies
- Credential rotation and encryption

---

## ⚖️ Risk Analysis
- Major risks:
  - Data breaches
  - Financial losses
  - System downtime
- Residual risks remain due to:
  - Human error
  - Advanced persistent threats (APTs)
  - Zero-day vulnerabilities

---

## 🌐 Multi-Tenant Cloud Challenges
### Pros:
- Centralised monitoring
- Scalable security
- Provider-level intelligence

### Cons:
- Limited tenant visibility
- Shared infrastructure risks
- Delayed response from providers

---

## 🧭 Māori Knowledge in Cybersecurity
- Incorporates values such as:
  - **Kaitiakitanga** (guardianship)
  - **Whanaungatanga** (relationships)
  - **Manaakitanga** (care and respect)
- Promotes ethical and community-focused cybersecurity governance

---

## 👥 Team Reflection
- Importance of layered security strategies
- Cybersecurity involves governance, ethics, and culture
- Framework integration improves resilience

---

## ✅ Conclusion
- Cloud systems are highly vulnerable to evolving cyber threats
- Both case studies highlight:
  - Weak access control
  - Poor detection mechanisms
- Organisations must:
  - Adopt multi-layered security
  - Use global frameworks (COBIT, NIST, ISO, OWASP)
  - Continuously monitor and adapt

---

## 📌 Key Takeaways
- Prevention + Detection + Response = Effective security
- Human factors remain a major risk
- Zero Trust and AI-driven security are critical for future

---

## 📎 References
- Includes 70+ academic and industry sources
- Covers cybersecurity frameworks, ransomware studies, and cloud security reports
# Advaned-Cybersecurity-Applications-in-Cloud-Computing
