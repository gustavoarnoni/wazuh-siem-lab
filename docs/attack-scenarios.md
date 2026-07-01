# Attack Scenarios

## Scenario 1 — Authentication Brute Force

**Objective:** Simulate repeated failed authentication attempts.

**Command executed on agent:**
```bash
for i in {1..10}; do su wronguser; done
```

**Wazuh detection:**
- Rule triggered: Authentication failure
- MITRE ATT&CK: T1078 - Valid Accounts

---

## Scenario 2 — SSH Brute Force

**Objective:** Simulate a remote attacker trying to guess SSH credentials.

**Command executed on agent:**
```bash
for i in {1..20}; do ssh -o ConnectTimeout=2 -o BatchMode=yes wronguser@192.168.56.102; done
```

**Wazuh detection:**
- Rule triggered: SSH brute force attempt
- MITRE ATT&CK: T1110 - Brute Force, T1110.001 - Password Guessing

---

## Scenario 3 — Privilege Escalation

**Objective:** Simulate an attacker attempting to gain elevated privileges.

**Commands executed on agent:**
```bash
sudo -l
sudo su
sudo cat /etc/shadow
```

**Wazuh detection:**
- Rule triggered: Sudo usage
- MITRE ATT&CK: T1548 - Abuse Elevation Control Mechanism

---

## Scenario 4 — Internal Reconnaissance

**Objective:** Simulate an attacker enumerating the compromised system.

**Commands executed on agent:**
```bash
ss -an
ps aux
cat /etc/passwd
find / -perm -4000 2>/dev/null
```

**Wazuh detection:**
- Rule triggered: Sensitive file access
- MITRE ATT&CK: T1087 - Account Discovery
