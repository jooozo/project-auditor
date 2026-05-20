# Changelog

All notable changes to this skill will be documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-05-20

### Added
- Initial release.
- 5-phase audit workflow: Orient → Diagnose → Triage → Execute → Deliver.
- Security checklist (secrets, injection, AuthN/Z, CORS/CSRF, crypto, deps, PII, rate limits, file handling).
- Rollback & recovery section with SELECT-before-write rule.
- Stack detection: Python, Node/TS, Go, Rust, Java/Kotlin, Delphi (Horse/FireDAC/IBX/UniDAC), .NET.
- Database engine support: PostgreSQL, MySQL, SQLite, MSSQL, Firebird (with engine-specific gotchas).
- Runtime support: Docker Compose, Kubernetes, systemd, PM2, Windows Services, cloud CLIs.
- Pascal/Delphi specific danger patterns (silent `except end;`, SQL injection via `Query.SQL.Text + UserInput`).
