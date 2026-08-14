# UK ATS Scoring Algorithm & Lexical Skill Normalizer

Open-source reference specification and bidirectional synonym dataset for scoring UK non-technical and technical CVs against Job Descriptions.

Built and maintained by the engineering team behind [Atlas Job OS](https://atlasjob.tech) — the UK AI job-search agent.

---

## 🎯 The Problem: Why Embeddings Fail for Non-Tech Roles

Most standard ATS scoring tutorials rely purely on cosine similarity over OpenAI/BERT embeddings. While this works well for generic software engineering roles (`React`, `Python`, `AWS`), it causes severe false-negative rates for the majority of the UK labor market (NHS healthcare, construction, logistics, education, and hospitality):

1. **Topical vs Requirement Mismatch:** A candidate with hospital parking attendant experience scores high for nursing because of shared vocabulary (`hospital`, `shift`, `patient`).
2. **Domain-Specific Phrasing:** A care worker with `medication administration` is penalized against a JD requiring `drug rounds`.
3. **Missing UK Certification Taxonomies:** Standard parsers overlook critical UK compliance prerequisites (`DBS check`, `CSCS card`, `SIA license`, `Right to Work in the UK`).

For a deep dive on how automated job matching helps non-traditional candidates, read our guide on [AI Job Search for Career Changers in the UK](https://atlasjob.tech/guides/ai-job-search-for-career-changers-uk).

---

## ⚙️ Core Architecture

### 1. Bidirectional Lexical Synonym Expansion
```typescript
export const UK_SYNONYM_DICTIONARY: Record<string, string[]> = {
  "medication administration": ["drug rounds", "med pass", "administering prescribed medication"],
  "manual handling": ["physical stock management", "safe lifting techniques", "warehouse moving"],
  "stakeholder management": ["client communication", "account coordination", "liaising with customers"],
  "safeguarding": ["child protection", "vulnerable adult care", "safeguarding policy compliance"],
  "dbs check": ["enhanced disclosure", "criminal record check", "dbs clearance"]
};
```

### 2. Seniority Curve Calibration
Seniority requirements are evaluated on a non-linear curve rather than a binary cut-off:
- **Exact match:** 100% score
- **1 Year gap (Directly Related Role):** 85% score retention
- **1 Year gap (Adjacent Sector):** 55% score retention
- **3+ Years gap:** Strict falloff penalty

Learn more about interview preparation and competency frameworks in our guide on [The STAR Method & UK Competency Interview Questions](https://atlasjob.tech/guides/star-method-examples-uk).

---

## 📚 Related Resources & Guides

For complete UK employment compliance and application checklists:
- [Best AI Tools for Job Hunting in the UK](https://atlasjob.tech/guides/best-ai-for-job-hunting)
- [How to Build a UK CV with No Experience](https://atlasjob.tech/guides/cv-with-no-experience)
- [Atlas Job OS Official Platform](https://atlasjob.tech)

---

## 📄 License
MIT License. Maintained by [Atlas Job OS](https://atlasjob.tech).
