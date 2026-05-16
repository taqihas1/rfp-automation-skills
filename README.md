# RFP Automation Toolkit

A complete toolkit for Request for Proposal (RFP) automation — skills, templates, sample documents, and scripts for RFP generation, analysis, response creation, and version management.

---

## 📁 Repository Structure

```
rfp-automation-skills/
├── README.md                          # This file
├── skills/                            # Reusable AI skills
│   ├── rfp-revision/                  # RFP version comparison & changelog skill
│   │   └── SKILL.md
│   └── rfp-document-converter/      # RFP document format converter skill
│       └── SKILL.md
├── sample-documents/                  # Real-world RFP documents & templates
│   ├── RFP_Oracle_Financial_Cloud_XYZ.md    # Sample RFP for Oracle Financial Cloud
│   ├── rfp-master-template.md              # Master RFP template
│   ├── rfp-analysis.md                      # RFP analysis framework
│   ├── rfp-scoring-rubric.md                # Vendor scoring rubric
│   ├── rfp-vendor-response-template.md      # Vendor response template
│   ├── rfp-cloud-migration-addendum.md     # Cloud migration addendum
│   ├── rfp-erp-implementation-addendum.md  # ERP implementation addendum
│   ├── business-case-proposal-system.md    # Business case proposal
│   ├── proposal-template-vendor.md         # Vendor proposal template
│   └── proposal-quick-quote.md             # Quick quote proposal
└── rfp-revisions/                     # RFP revision management system
    ├── active/                        # Active RFP projects
    │   └── summit-manufacturing/      # Sample project with versions
    │       ├── intake.json            # Project intake form
    │       ├── v1/                    # Version 1
    │       ├── v2/                    # Version 2 (with changelog)
    │       └── FINAL/                 # Final version
    ├── completed/                     # Completed RFP projects
    ├── scripts/                       # Automation scripts
    │   ├── generate_rfp.py            # Generate RFP from template + data
    │   ├── compare_versions.py        # Compare two RFP versions
    │   ├── incorporate_changes.py     # Apply changes to RFP
    │   └── md_to_docx.py              # Convert markdown RFP to Word
    └── templates/
        └── rfp-template.md            # Base RFP template
```

---

## 🚀 Quick Start

### 1. Use the RFP Revision Skill

Copy `skills/rfp-revision/SKILL.md` into your AI assistant's skills directory to enable:
- Automatic version comparison
- Changelog generation
- Change incorporation
- DOCX output

### 2. Generate a New RFP

```bash
cd rfp-revisions
python3 scripts/generate_rfp.py --template templates/rfp-template.md --intake active/your-project/intake.json --output active/your-project/v1/
```

### 3. Compare RFP Versions

```bash
python3 scripts/compare_versions.py \
  active/summit-manufacturing/v1/rfp.md \
  active/summit-manufacturing/v2/rfp.md \
  --output active/summit-manufacturing/v2/CHANGELOG.md
```

### 4. Convert to Word (DOCX)

```bash
python3 scripts/md_to_docx.py \
  active/summit-manufacturing/FINAL/rfp.md \
  --output active/summit-manufacturing/FINAL/rfp.docx
```

---

## 📄 Sample Documents

| Document | Purpose |
|----------|---------|
| `RFP_Oracle_Financial_Cloud_XYZ.md` | Real-world sample RFP for Oracle Financial Cloud GL & AP |
| `rfp-master-template.md` | Reusable master template for any RFP |
| `rfp-analysis.md` | Framework for analyzing vendor RFP responses |
| `rfp-scoring-rubric.md` | Scoring matrix for vendor evaluation |
| `rfp-vendor-response-template.md` | Template for vendors to respond to your RFP |
| `rfp-cloud-migration-addendum.md` | Addendum for cloud migration projects |
| `rfp-erp-implementation-addendum.md` | Addendum for ERP implementations |
| `business-case-proposal-system.md` | Business case + proposal combined |
| `proposal-template-vendor.md` | Full vendor proposal template |
| `proposal-quick-quote.md` | Short-form quick quote |

---

## 🔧 Skills

### `rfp-revision` Skill

Manages RFP version lifecycle:
- Track changes between versions
- Auto-generate changelogs
- Apply edits systematically
- Output clean DOCX files

### `rfp-document-converter` Skill

Converts between RFP formats:
- Markdown ↔ DOCX
- JSON intake → formatted RFP
- Template + data = completed document

---

## 📝 How to Use in Your Projects

1. **Fork or clone** this repo
2. **Copy the skills** you need to your AI assistant's workspace
3. **Use templates** as starting points for new RFPs
4. **Reference sample documents** for real-world examples
5. **Run scripts** for automation

---

## 🤝 Contributing

This is a living toolkit. As we build more RFPs, add:
- New sample documents
- New skills
- New scripts
- Improved templates

---

*Created: 2026-05-16*
*Maintained by: taqihas1*
