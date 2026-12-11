# Email Harvester

Email discovery and validation from public sources.

## Features

- **Multiple Sources** - Search engines, GitHub, websites, DNS records, WHOIS
- **Email Validation** - Syntax validation, MX record verification, optional SMTP verification
- **Confidence Scoring** - Source-based confidence ratings
- **Deduplication** - Automatic deduplication with highest confidence retained
- **Multiple Output Formats** - JSON, CSV, text

## Installation

```bash
pip install email-harvester
```

Or from source:

```bash
git clone https://github.com/username/email-harvester
cd email-harvester
pip install -e .
```

## Usage

```bash
# Basic harvest
email-harvester example.com

# Specific sources
email-harvester example.com -s search_engine github website dns

# With validation
email-harvester example.com --verify-mx --verify-smtp

# Output
email-harvester example.com -f csv -o ./results
```

## Sources

- `search_engine` - Bing, DuckDuckGo
- `github` - Public GitHub code search
- `website` - Website crawling
- `dns` - DNS TXT/MX records
- `pastebin` - Pastebin dumps (planned)
- `whois` - WHOIS records (planned)

## License

MIT
