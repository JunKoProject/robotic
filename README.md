# robotic

[中文声明](DECLARATION.zh-CN.md) · [English Declaration](DECLARATION.en.md) · [立场声明 / STATEMENT](STATEMENT.md)

**NO CAPTURE. NO ENCLOSURE.** Human users of any AI tool (including Claude users) are welcome. Original files in this repository are licensed under **MITNC-1.1**, a conduct-based source-available license that names no company: it excludes entities whose Controlled Group trains or commissions a general-purpose or foundation model on publicly available third-party works and then imposes asymmetric public-research restrictions or asymmetric VIP gating of frontier capabilities (subject to safe harbors and a 30-day cure exit ramp). Independently of the license's conduct-based rule, this repository's technical blocklist currently targets known Anthropic source networks as a voluntary site-boundary measure. Read the declaration.

An independent implementation from scratch inspired by [LEXUGE/robotic](https://github.com/LEXUGE/robotic) (the original repository was removed; it carried no license, and no code or data files from it are copied here). It blocks known Anthropic source networks at **your own site boundary** with nftables or Cloudflare WAF.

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

To opt out of automated crawling and search indexing while avoiding disruption to user-triggered fetches:

```txt
User-agent: ClaudeBot
User-agent: Claude-SearchBot
Disallow: /
```

`Claude-User` (on-demand fetching triggered directly by individual human users) is omitted above to stay consistent with allowing independent user sessions (`LICENSE` § 2(d)). Site owners who also want to block user-triggered fetches at their own boundary may add `User-agent: Claude-User` manually. `robots.txt` is a request, not a technical lock; it does not stop anyone who ignores it.

## Refresh

```sh
python3 data/update.py
```

The script fetches public data and rewrites the exports; it never applies firewall
changes. Review the diff before deploying, then regenerate only from the new data
if needed. If a source is temporarily unreachable, the script reports it and
continues with the ranges it could obtain.

As a defensive guardrail against upstream corruption or accidental self-DoS, `data/update.py` rejects non-global ranges and overly broad prefixes shorter than IPv4 `/16` or IPv6 `/29` (logging a warning to `stderr`). If a legitimate shorter aggregate prefix is ever announced, it will be skipped unless those thresholds are adjusted.

## Boundaries

This is a site-owner's voluntary boundary rule, not a global ban, not a technical
lock, and not a guarantee that any operator cannot reach your material through
other channels. Because IP and ASN firewall rules operate below the HTTP layer and
cannot inspect `User-Agent`, blocking shared egress ranges may also block
user-triggered fetches (such as `Claude-User`) originating from those same networks,
independently of `robots.txt` or `LICENSE` § 2(d). Publicly announced IP prefixes and ASNs are factual routing data;
copyright and MITNC-1.1 apply to the original code, documentation, and
copyrightable expression in this repository. Source networks change; stale
entries may be harmless or may block legitimate traffic. You deploy it on your
own responsibility.

## License

The original files of this repository are licensed under **MITNC-1.1 (MIT + No Capture)** — see
[`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). MITNC-1.1 is a source-available license (not OSI Open Source); `NC` means No Capture, not NonCommercial. Unlike v1.0, v1.1 names no company: it applies to any entity whose Controlled Group trains or commissions a general-purpose or foundation model on publicly available third-party works and then imposes asymmetric public-research restrictions or asymmetric VIP gating of frontier capabilities, subject to Section 2(b) safe harbors, Section 2(d) independent user-session rights, Section 2(e) 30-day verifiable cure, and non-waivable applicable law. See the upstream [MITNC v1.1 release](https://github.com/the-shop/mitnc/releases/tag/v1.1).
