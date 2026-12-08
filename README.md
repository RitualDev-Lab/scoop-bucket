# 🍨 RitualDev Lab Official Scoop Bucket

Official Windows package repository for the RitualDev-Lab AI agent defense, kernel sandboxing, and database guardrails suite via [Scoop](https://scoop.sh/).

### Zero-Friction 30-Second Quickstart (Windows)

```powershell
scoop bucket add ritual https://github.com/RitualDev-Lab/scoop-bucket; scoop install poly dbshield promptshield
```

<p align="center">
  <img src="assets/demo.gif" alt="RitualDev Scoop Bucket Demo" width="820" />
</p>

> 7-second terminal demo (see [`assets/demo.tape`](assets/demo.tape)): Installing native Windows CLI tools without admin UAC prompts or MSI wizards.

### Hard Benchmarks: Manual Setup vs Scoop Bucket

| Windows Install Flow | Manual Release Zip + PATH Edit | `scoop bucket add ritual` | Improvement |
| :--- | :---: | :---: | :---: |
| **UAC / Admin rights** | Required by MSI installers | **Zero admin UAC required** | **Clean user-space shim** |
| **Hash & upgrade hygiene** | Manual downloads & stale EXEs | **Auto SHA-256 check + `scoop update *`** | **1-command multi-tool updates** |
| **Setup time** | 3–5 minutes per binary | **< 10 seconds** | **Clean uninstall (`scoop rm`)** |


## 🚀 Installation on Windows

### 1. Add the Ritual bucket:
```powershell
scoop bucket add ritual https://github.com/RitualDev-Lab/scoop-bucket
```

### 2. Install Tools:
```powershell
# Enterprise AI DLP & Secret Firewall CLI
scoop install promptshield

# Safety-first Database Guardrail, Sandboxing Wire Proxy & Virtual Schema RBAC
scoop install dbshield

# Intelligent Relational Mock DB & Synthetic Test Data Engine
scoop install mockforge

# In-Memory Contract, Lease & NDA Scanner
scoop install fineprint

# AI Agent Runtime Defense & Kernel Sandbox (Windows AppContainer)
scoop install agentshield

# Context Window Optimizer & Tool Router
scoop install skillprism

# DAST, SAST, SCA & AI Secret Hunter
scoop install web-sec-auditor
```

### Install All Suite Tools:
```powershell
scoop install promptshield dbshield mockforge fineprint agentshield skillprism web-sec-auditor
```

### 3. Update Tools:
```powershell
scoop update
scoop update *
```

## 📄 License
MIT © [RitualDev Lab](https://github.com/RitualDev-Lab)

---

---

## 💖 Sponsor & Support

If you find this project valuable, consider supporting our open-source development:

[![Sponsor on Dodo Payments](https://img.shields.io/badge/Sponsor_via_Dodo-Payments-8b5cf6?style=for-the-badge&logo=shield&logoColor=white)](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
[![Interactive Donation Portal](https://img.shields.io/badge/Donation_Portal-Cards%20%7C%20UPI%20%7C%20Apple%20Pay-ff5964?style=for-the-badge&logo=heart&logoColor=white)](https://ritualdev.in/donate)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-RitualDev--Lab-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/RitualDev-Lab)

- [**⚡ 1-Click Dodo Payments Checkout**](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
- [**🎁 Interactive Donation Portal**](https://ritualdev.in/donate)
- [**❤️ GitHub Sponsors**](https://github.com/sponsors/RitualDev-Lab)

---

## 🛡️ Community & Governance
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Accessibility Statement](ACCESSIBILITY.md)
- [License](LICENSE)
