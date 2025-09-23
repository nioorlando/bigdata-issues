# Big Data Issue Knowledge Base

📘 This repository is my personal/experience-based documentation for **issues I encountered in Big Data & Cloudera environments**, especially those already **Solved** or with a **Workaround**.  
The structure is organized by **platform → service**, so whenever a similar problem appears, I can quickly look back at the solution.

---

## 🎯 Purpose
- To serve as a record of troubleshooting experiences in Big Data platforms.
- To capture important details of each issue: **symptoms, error logs, root cause, solution, and prevention steps**.
- To provide a quick reference and reduce time spent re-investigating recurring problems.

---

## 📂 Repository Structure
```
bigdata-issue-knowledge-base/
├── README.md                 # documentation & usage guide
├── CONTRIBUTING.md           # contribution guidelines
├── templates/
│   ├── ISSUE_TEMPLATE.md     # standard template for new issues
│   └── QUICK_NOTE.md         # quick notes
├── scripts/
│   └── new_issue.sh          # helper script to create new issue files
├── docs/
│   └── search_tips.md        # search tips for issues
└── platforms/
    ├── cloudera-manager/
    │   ├── cm/               # issues with Cloudera Manager & Mgmt Services
    │   └── services/
    │       ├── hdfs/
    │       ├── hive/
    │       ├── impala/
    │       ├── kafka/
    │       ├── ranger/
    │       ├── kerberos/
    │       ├── hue/
    │       ├── yarn/
    │       ├── zookeeper/
    │       ├── spark/
    │       ├── hbase/
    │       ├── ozone/
    │       │   ├── om/
    │       │   ├── s3g/
    │       │   └── scm/
    │       ├── tez/
    │       ├── phoenix/
    │       ├── smm/
    │       └── solr/
    └── cds/
        ├── cml/              # Cloudera Machine Learning
        ├── cai/              # Cloudera AI
        ├── dw/               # Data Warehouse
        ├── de/               # Data Engineering
        ├── flow/             # NiFi / DataFlow
        └── streaming/        # Kafka on Cloud / Flow Mgmt
```

---

## 🛠️ How to Add a New Issue
1. Choose the correct folder according to the platform/service.
2. Run the helper script:
   ```bash
   scripts/new_issue.sh platforms/cloudera-manager/services/kerberos "kinit fails: Client not found in Kerberos database"
   ```
   → this will automatically create a file:  
   `platforms/cloudera-manager/services/kerberos/20250923-kinit-fails-client-not-found-in-kerberos-database.md`

3. Fill in the issue details based on the template:
   - Summary
   - Symptoms & Logs
   - Environment
   - Analysis / Root Cause
   - Solution / Workaround
   - Prevention
   - References

---

## 🔎 Search Tips
- Use `ripgrep` or `grep` to quickly locate similar issues:
  ```bash
  rg -n "kerberos|ticket expired" platforms/
  grep -Rin "policy denied" platforms/cloudera-manager/services/ranger/
  ```

More examples in [`docs/search_tips.md`](./docs/search_tips.md).

---

## 🤝 Notes
This repo is built from real-world troubleshooting experience in Big Data environments.  
The more cases are documented, the more valuable it becomes as a shared reference.

---

✍️ *This documentation evolves over time based on hands-on experience.*
