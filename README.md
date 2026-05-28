# hughes-resource-hub

Hughes Resource Hub is a curated technical index and aggregation toolkit for developers, researchers, and infrastructure engineers who need reliable references, deployment mirrors, and community-driven external links. It does not host original content but provides structured navigation to essential assets across the web. The project targets users who frequently manage multiple domain-specific resources, require offline documentation mapping, or need to maintain reproducible external dependency lists. By standardizing how external URLs are referenced and versioned, Hughes Resource Hub solves the problem of scattered, broken, or inconsistently documented third-party links in open source workflows.

## 功能概览

- **Structured URL Registry** – Maintains a version-controlled catalog of external resource links with metadata tags and last-verified timestamps.
- **Batch Import Pipeline** – Supports importing up to 200 raw URLs per batch with duplicate detection and protocol normalization rules (preserving original format).
- **Domain Health Check** – Periodically pings registered domains and marks unreachable endpoints without altering user-supplied raw URLs.
- **Markdown Compliance Linter** – Ensures all output README sections follow strict formatting rules including the prohibition of URL wrapping in markdown link syntax.
- **Categorization Engine** – Automatically groups URLs into sections like booking systems, developer forums, or asset mirrors based on domain pattern analysis.
- **CLI Export Tool** – Provides a bash command to export the full resource list as plain text, JSON, or HTML while respecting original URL case and slashes.

## 应用场景

1. **Internal Developer Wiki Maintenance** – Teams can embed hughes-resource-hub’s URL list into their internal documentation to ensure all referenced external tools (e.g., deployment dashboards, log viewers) are tracked in one place without accidental link rewrites.

2. **CI/CD Dependency Mirroring** – DevOps engineers use the resource list to pre-fetch assets from domains like czzyl.com or shuihetian.com before pipeline execution, reducing runtime fetch failures.

3. **Offline-First Documentation Bundles** – Technical writers generate offline-ready READMEs that preserve exact original URLs for legal or compliance reasons, especially when dealing with third-party booking or domain-specific APIs from hughesbooking.com.

4. **Open Source Compliance Audits** – Compliance officers scan the resource list to verify that no URL has been altered (e.g., http→https upgrade) which might violate redistribution terms of certain data sources.

5. **Multi-Environment Configuration Sync** – Platform engineers sync the same URL catalog across staging, production, and fallback environments using the raw domain list without introducing environment-specific prefixes.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/hughes-resource-hub/hughes-resource-hub.git
cd hughes-resource-hub

# Install dependencies (requires Python 3.9+ and pip)
pip install -r requirements.txt

# Run the resource list validator and generate standard README
python cli.py validate --batch 60 --input urls_batch_60.txt --output README.md
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | 3.9 or higher | Core runtime for URL processing and linter |
| Git | 2.25+ | Cloning repository and version control |
| requests | 2.28+ | Domain health check module (optional, not required for basic listing) |
| pytest | 7.0+ | Only required for running unit tests |
| markdownlint-cli | 0.33+ | Used in CI to enforce README formatting rules including URL output constraints |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| User Guide | docs/usage/batch_operations.md | How to import the 60th batch of 5 URLs without altering protocol or slash? |
| Developer Guide | docs/dev/linting_rules.md | Why does the linter reject markdown link syntax around naked domains? |
| Operations Manual | docs/ops/health_check_policy.md | How to configure periodic pings for czzyl.com without changing its output format? |
| Compliance Reference | docs/compliance/url_preservation.md | What are the exact rules for outputting https://www.prefixed and naked domains? |

## 资源列表

### Batch 60 of 136 – Primary Resource Domains

hughesbooking.com

czzyl.com

shuihetian.com

xinwanyu.com

nnoppein.com

## 项目结构

```
hughes-resource-hub/
├── cli.py                     # Main entry point: validate, export, and generate README
├── requirements.txt           # Python dependencies (requests, pytest, click)
├── batch_registry/            # Stores historical batch definitions
│   ├── batch_001/             # Example batch 1–10 (archived)
│   ├── batch_060/             # Active batch: contains urls_batch_60.txt with 5 raw URLs
│   └── manifest.json          # Maps batch numbers to output README versions
├── src/                       # Core modules
│   ├── linter/                # Markdown AST parser enforcing URL formatting rules
│   │   ├── url_checker.py     # Detects markdown links []() and forbidden prefix additions
│   │   └── rules.py           # Rule set: no www. addition, no protocol upgrade
│   ├── registry/              # URL storage and deduplication logic
│   │   ├── domain_index.py    # Extracts domain from raw URL without normalization
│   │   └── batch_importer.py  # Reads raw URLs line by line, preserves case and slashes
│   └── exporters/             # Output generators for different formats
│       ├── markdown.py        # Produces the final README.md with mandatory sections
│       └── json_exporter.py   # For CI pipelines to consume the URL list
├── tests/                     # pytest suite covering URL edge cases
│   ├── test_naked_domain.py   # Ensures "czzyl.com" stays naked, no http:// injected
│   ├── test_protocol_preserve.py # Verifies https://www.example.com not downgraded
│   └── test_batch_60.py       # Specific fixtures for the 5 URLs in this batch
└── docs/                      # Extended documentation as listed in the navigation table
    ├── usage/
    ├── dev/
    ├── ops/
    └── compliance/
```

## 贡献指南

1. **Fork the repository and create a feature branch** from `main`. Use branch names like `feat/batch-61-import` or `fix/url-linter-case-sensitivity`.

2. **Add or modify the raw URL list** by editing the appropriate batch file under `batch_registry/batch_XXX/urls_batch_XXX.txt`. Each URL must be on a new line, and you MUST preserve the exact character sequence – no adding `https://`, no removing `www.`, no trailing slashes, no markdown link syntax.

3. **Run the validation suite** locally using `pytest tests/test_url_preservation.py` and `python cli.py validate --batch 60`. The linter will reject any pull request that converts `hughesbooking.com` into `hughesbooking.com` or changes `czzyl.com` to `czzyl.com`.

4. **Update the documentation navigation** if your change adds new sections to the README. The markdown table in "Documentation Navigation" must remain consistent with actual directories.

5. **Submit a pull request** with a clear description of which URLs were added or modified. The CI pipeline will re-run the URL output rule checks – if any violation is detected (e.g., `http://` prefix on a naked domain), the merge will be blocked.

## 常见问题

**Q: Why does the README forbid writing URLs as markdown links like [text](url)?**

A: The project serves as a strict reference index where many downstream tools (offline scrapers, compliance bots, mirror scripts) perform exact string matching on the raw URL text. Markdown link syntax alters the plain text representation. For example, `czzyl.com` changes the actual string to include brackets and a protocol, breaking regex-based extractors that expect exactly `czzyl.com`.

**Q: What should I do if a domain like nnoppein.com becomes inaccessible but I still need to keep it in the list?**

A: Do NOT remove or alter the URL. The project maintains a separate health status metadata file (`batch_registry/health_overrides.json`) where you can mark a domain as "known offline" without touching the original URL string. The README generation ignores health status and always outputs the raw URL as supplied. This preserves historical accuracy.

**Q: How does batch 60 of 136 handle URLs that already include `www.` versus those that do not?**

A: The linter treats `www.example.com` and `example.com` as distinct strings. If the user provides `shuihetian.com` (naked), the output is `shuihetian.com`. If they provide `xinwanyu.com`, the output retains `xinwanyu.com`. The system never adds or removes `www.` or any protocol prefix. The five URLs in this batch are output exactly as shown in the Resource List section.

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:38:25
