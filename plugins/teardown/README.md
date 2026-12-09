# teardown

Reverse-engineer something so you can rebuild it.

```
/plugin install teardown --marketplace hanjas/arsenal
```

```
/teardown:reverse-engineer <repo path | URL | file | HAR>
```

Works on **codebases**, **live websites**, **binaries / mobile apps** (static only), and **APIs / network traffic**.

Before it starts, it asks you:
- **What output you want** (pick any): chat summary, `REPORT.md`, rebuild spec files, a loadout `CONCEPT.md`
- **Depth**: quick look or deep dive
- **Focus**: the whole thing or one part

Files go to `.claude/teardown/<target>/` in your project.

**Read and observe only:** it never runs the target, never installs tools, never gets past logins or paywalls, and never changes live systems. It describes behavior in its own words instead of copying code or branding.
