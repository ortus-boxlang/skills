# BoxLang Modules Skills

Skills for working with official BoxLang modules. Each module has its own subdirectory containing one or more topic-focused `SKILL.md` files.

## Modules

| Module | Description | Skills |
|--------|-------------|--------|
| [bx-ai](./bx-ai/) | BoxLang AI: multi-provider AI, agents, decisions, MCP, RAG, memory, pipelines | 10 skills |
| [bx-playwright](./bx-playwright/) | Browser automation and testing with Playwright: fluent DSL, assertions, TestBox `@browser` specs and ColdBox `BaseTestCase` browser tests, network, PDF/screenshots, AI tools | 7 skills |
| [bx-orm](./bx-orm/) | BoxLang ORM: Hibernate-backed Object-Relational Mapping | 7 skills |
| [bx-ftp](./bx-ftp/) | FTP/SFTP/FTPS file transfer with `bx:ftp` component | 1 skill |
| [bx-jdbc](./bx-jdbc/) | JDBC driver modules: MySQL, PostgreSQL, MSSQL, Oracle, SQLite, Derby, etc. | 1 skill |
| [bx-markdown](./bx-markdown/) | Markdown-to-HTML and HTML-to-Markdown conversion BIFs | 1 skill |
| [bx-yaml](./bx-yaml/) | YAML serialization/deserialization with `yamlSerialize()` and `yamlDeserialize()` | 1 skill |
| [bx-jsoup](./bx-jsoup/) | HTML parsing, CSS selector scraping, and HTML sanitization via jsoup | 1 skill |
| [bx-jython](./bx-jython/) | Execute Python 2.7 code from BoxLang with `jythonEval()` and `bx:jython` | 1 skill |
| [bx-ini](./bx-ini/) | Read and write INI configuration files via BIFs and fluent `IniFile` object | 1 skill |
| [bx-oshi](./bx-oshi/) | Hardware and system info: CPU, memory, disk usage via OSHI library | 1 skill |
| [bx-unsafe-evaluate](./bx-unsafe-evaluate/) | Dynamic code evaluation with `evaluate()`: for legacy migration only | 1 skill |
| [bx-mail](./bx-mail/) | Send email with `bx:mail`, attachments, multipart HTML+text, S/MIME signing | 1 skill |
| [bx-pdf](./bx-pdf/) | PDF generation with `bx:document`, headers/footers, sections, encryption | 1 skill |
| [bx-csrf](./bx-csrf/) | CSRF protection: `CSRFGenerateToken()`, `CSRFVerifyToken()`, `CSRFHiddenField()` | 1 skill |
| [bx-esapi](./bx-esapi/) | OWASP ESAPI encoding (HTML, JS, URL, SQL, LDAP) and HTML sanitization | 1 skill |
| [bx-password-encrypt](./bx-password-encrypt/) | Secure password hashing: BCrypt, Argon2, SCrypt, PBKDF2 | 1 skill |
| [bx-audio](./bx-audio/) | Audio synthesis, editing, mixing, mastering, analysis and local text-to-speech, plus 26 tools that give BoxLang AI agents audio editing | 1 skill |
| [bx-image](./bx-image/) | Image manipulation: resize, crop, rotate, filters, hex colors, gradients, text measurement, custom fonts, fluent builder, watermarks | 1 skill |
| [bx-rss](./bx-rss/) | Parse and create RSS 2.0, Atom, and iTunes podcast feeds | 1 skill |
| [bx-web-support](./bx-web-support/) | Mock HTTP requests for testing web-context handlers in CLI/TestBox | 1 skill |
| [bx-charts](./bx-charts/) | Chart.js-powered charts: bar, line, pie, doughnut, radar, area, scatter | 1 skill |
| [bx-docbox](./bx-docbox/) | Generate API documentation from BoxLang source (HTML, JSON, UML) | 1 skill |
| [bx-ui-forms](./bx-ui-forms/) | Semantic HTML form components: `bx:form`, `bx:input`, `bx:select`, `bx:slider` | 1 skill |
| [bx-compat-cfml](./bx-compat-cfml/) | CFML compatibility layer for migrating Adobe CF / Lucee apps to BoxLang | 1 skill |

## Usage

Load a skill when the task involves the corresponding module. Multiple skills can be combined: e.g., load both `bx-ai-agents` and `bx-ai-tools` when building an agent that uses function calling.

## Install

```bash
# All BoxLang module skills
npx skills add ortus-boxlang/skills/boxlang-modules

# Individual modules
npx skills add ortus-boxlang/skills/boxlang-modules/bx-ai
npx skills add ortus-boxlang/skills/boxlang-modules/bx-orm
npx skills add ortus-boxlang/skills/boxlang-modules/bx-playwright
npx skills add ortus-boxlang/skills/boxlang-modules/bx-mail
npx skills add ortus-boxlang/skills/boxlang-modules/bx-pdf
npx skills add ortus-boxlang/skills/boxlang-modules/bx-jdbc
npx skills add ortus-boxlang/skills/boxlang-modules/bx-compat-cfml
npx skills add ortus-boxlang/skills/boxlang-modules/bx-esapi
npx skills add ortus-boxlang/skills/boxlang-modules/bx-password-encrypt
npx skills add ortus-boxlang/skills/boxlang-modules/bx-image
npx skills add ortus-boxlang/skills/boxlang-modules/bx-audio
npx skills add ortus-boxlang/skills/boxlang-modules/bx-web-support
```
