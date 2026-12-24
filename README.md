# robotic

[中文声明](DECLARATION.zh-CN.md) · [English Declaration](DECLARATION.en.md)

**NO CLAUDE. NO ANTHROPIC.** Claude users are welcome. Anthropic PBC, its affiliates, and Claude / Claude Code / ClaudeBot systems are excluded from access and reuse. Read the declaration.

A clean-room continuation inspired by [LEXUGE/robotic](https://github.com/LEXUGE/robotic) (the original repository was removed; it carried no license, and no code or data files from it are copied here). It blocks known Anthropic source networks at **your own site boundary** with nftables or Cloudflare WAF.

## Data and exports

Inputs are public: [Anthropic's ClaudeBot prefix list](https://claude.com/crawling/bots.json), [ARIN RDAP AP-2440](https://rdap.arin.net/registry/entity/AP-2440), and [RIPE Stat announced prefixes](https://stat.ripe.net/). `data/update.py` is standard-library Python 3.10+.

- [`data/ips.txt`](data/ips.txt) — plaintext CIDR list (IPv4 + IPv6)
- [`data/anthropic.json`](data/anthropic.json) — generated metadata, sources, ASNs, prefixes
- [`anthropic.nft`](anthropic.nft) — nftables table `inet block_anthropic`
- [`cloudflare/rule-inline.txt`](cloudflare/rule-inline.txt) — self-contained WAF expression
- [`cloudflare/rule.txt`](cloudflare/rule.txt) — WAF expression using an IP list
- [`cloudflare/sources.csv`](cloudflare/sources.csv) — importable IP list data

## nftables

Review the generated rules, check them, then load:

```sh
sudo nft --check --file anthropic.nft
sudo nft --file anthropic.nft
```

Remove with:

```sh
sudo nft delete table inet block_anthropic
```

This replaces only `inet block_anthropic`. It filters the host's own input path
(IPv4 and IPv6); forwarded traffic is not covered. Always keep a rollback path.

## Cloudflare

Create a **WAF Custom Rule**, paste
[`cloudflare/rule-inline.txt`](cloudflare/rule-inline.txt) into the Expression
Editor, select **Block**, and deploy it. Add a hostname condition if you do
not want it to cover every proxied hostname in the zone.

For a reusable list instead, create an account-level custom IP list named
`anthropic_sources`, import [`cloudflare/sources.csv`](cloudflare/sources.csv)
without a header, then use [`cloudflare/rule.txt`](cloudflare/rule.txt) with
action **Block**. Remove withdrawn entries on every refresh. Respect your
plan's list and expression size limits.

## robots.txt

```txt
User-agent: ClaudeBot
User-agent: Claude-User
User-agent: Claude-SearchBot
Disallow: /
```

`robots.txt` is a request, not a technical lock; it does not stop anyone who ignores it.

## Refresh

```sh
python3 data/update.py
```

The script fetches public data and rewrites the exports; it never applies firewall
changes. Review the diff before deploying, then regenerate only from the new data
if needed. If a source is temporarily unreachable, the script reports it and
continues with the ranges it could obtain.

## Boundaries

This is a site-owner's voluntary boundary rule, not a global ban, not a technical
lock, and not a guarantee that Anthropic cannot reach your material through any
other channel. Source networks change; stale entries may be harmless or may
block legitimate traffic. You deploy it on your own responsibility.

## License

The original files of this repository are licensed under **MITNC-1.0** — see
[`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). No exception is granted to the
Excluded Parties for public interest, safety, alignment, research, humanitarian
purposes, or any claimed greater good.
