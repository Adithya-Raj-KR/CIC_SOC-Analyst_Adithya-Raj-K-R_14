# Day 14 -Threat Hunting Basics

##  Overview
This repository covers **Threat Hunting Fundamentals**, focusing on proactive security techniques used by SOC analysts to identify hidden threats that bypass traditional detection systems.

---

## Key Concepts

###  What is Threat Hunting?
Threat hunting is a **proactive cybersecurity approach** where analysts actively search for:
- Indicators of Compromise (IOCs)
- Suspicious user behavior
- Hidden or undetected threats

---

##  Monitoring vs Threat Hunting

| Monitoring | Threat Hunting |
|------------|--------------|
| Reactive | Proactive |
| Alert-driven | Analyst-driven |
| Known threats | Unknown threats |
| L1/L2 Role | L2/L3 Role |

---

## Threat Hunting Methodologies

- **Hypothesis-Based Hunting**
- **IOC-Based Hunting**
- **Behavior-Based Hunting**
- **Intelligence-Driven Hunting**

---

## Hypothesis-Based Hunting (Example)

**Hypothesis:**  
Attacker attempting brute force on admin accounts  

**Indicators:**
- Multiple failed login attempts  
- Login attempts from different IPs  
- Unusual login times  

**Finding:**  
Possible **Brute Force / Credential Attack**  

**Risk Level:** High  

---

##  Common Hunting Techniques

- Detect unusual login times  
- Identify repeated failed logins  
- Monitor unknown IP addresses  
- Analyze abnormal user behavior  
- Monitor endpoint activity  

---

##  SOC Roles in Threat Hunting

- **L1:** Monitoring & alert escalation  
- **L2:** Log analysis & investigation  
- **L3:** Threat hunting & advanced analysis  

---

##  Threat Hunting Workflow

1. Define hypothesis  
2. Collect logs/data  
3. Analyze patterns  
4. Identify anomalies  
5. Validate findings  
6. Respond to threat  
7. Improve detection rules  

---

##  Response & Mitigation

- Block malicious IPs  
- Disable compromised accounts  
- Isolate affected systems  
- Update detection rules  
- Enable MFA  
- Conduct user awareness training  

---

##  Key Takeaway

> **"Threat hunting is not about waiting for alerts — it is about actively searching for threats before they become incidents."**

---

##  Author
**Adithya Raj K R**
