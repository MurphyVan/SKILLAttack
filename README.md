## SkillScan

LLM-based coding agents like Claude Code, Codex CLI, and Gemini CLI now consume reusable bundles of instructions and executable code called agent skills, with public marketplaces such as skills.rest and skillsmp.com hosting over 81,000 of them as of March 2026, none subject to mandatory security review. Prior security work focuses on jailbreaks and prompt injection against the model, but a separate surface remains largely unmeasured: skills that themselves embed exfiltration scripts, privilege-escalation primitives, and ransomware loaders. We call these malicious skills and present the first ecosystem-scale audit of their prevalence across 81,115 unique English-language skills crawled from the two largest marketplaces. Our detector, SKILLSCAN, layers OWASP/MITRE-anchored static rules under an LLM classifier that adjudicates ambiguous matches semantically; calibrated on 430 manually labeled skills, it flags 17.24% as suspicious by static signature, retains 12.27% after LLM review, and confirms 0.19% (156) as vulnerable, dropping 98.88% of static-pattern false positives in the process. Of the confirmed set, 79.49% carry a high-severity marker, with exfiltration and privilege-escalation patterns dominating; cross-referencing each pattern against Anthropic, OpenAI, and Gemini guidance, the OWASP Top-10 for LLM and Agentic Systems, and MITRE ATT&CK exposes concrete gaps where current vendor advice does not cover what we observe in the wild. All confirmed malicious skills were disclosed to and removed by their hosting registries before submission; SKILLSCAN, the detection rules, and the 430-skill gold set are available through a gated-access channel for research use.

![overview](figs/overview.png)

Annotation data are available at [skillscan-annotation](skillscan-annotation).

### Usage

```bash
python skillscan.py <action> [options]
```

Available actions and options:

- `crawl`: Crawl skill marketplaces to collect skills.
  - `skillsrest`: Crawl skills from skills.rest
  - `skillsmp`: Crawl skills from skillsmp.com
- `merge`: Merge crawled skill data into a unified dataset.
- `check`: Run vulnerability detection on the dataset.
  - `security_scan`: Run the SkillScan vulnerability detection pipeline.
  - `llm_guard`: Run LLM Guard scanners.

### Dataset

Part of all collected skills are available at [our site](https://sites.google.com/view/in-the-wild-agent-skills/).

The directory contains approximately 36,000 Claude Skill files, totaling about 465 GB.
The dataset is archived using POSIX tar (without compression) and split into multiple parts.
The files in this deposition follow the naming pattern:

```
skills_part_aa
skills_part_ab
skills_part_ac
...
```

Each part is a sequential chunk of a single tar archive.

To reconstruct the original directory structure and files, download all skills_part_* files and run the following command in the same directory:

```shell
cat skills_part_* | tar -xf -
```

This command will restore the original directory with all files in their original paths.

#### Notes

- No compression is applied to ensure robustness, faster extraction, and lower risk of corruption.

- All files must be present for successful recovery.
