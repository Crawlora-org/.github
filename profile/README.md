# Crawlora

Crawlora provides developer APIs for structured public web data. Use it to
collect normalized search, marketplace, social, finance, media, reviews, and
geodata signals without maintaining scraper infrastructure yourself.

## Start Here

- Website: [https://crawlora.net](https://crawlora.net?utm_source=github&utm_medium=referral&utm_campaign=github-org-profile&utm_content=website)
- API docs: [https://crawlora.net/docs](https://crawlora.net/docs?utm_source=github&utm_medium=referral&utm_campaign=github-org-profile&utm_content=api-docs)
- Playground: [https://crawlora.net/playground](https://crawlora.net/playground?utm_source=github&utm_medium=referral&utm_campaign=github-org-profile&utm_content=playground)
- Pricing: [https://crawlora.net/pricing](https://crawlora.net/pricing?utm_source=github&utm_medium=referral&utm_campaign=github-org-profile&utm_content=pricing)
- API status: https://uptime.crawlora.net/status/crawlora-api
- Support: support@crawlora.net

The public API is available at:

```text
https://api.crawlora.net/api/v1
```

Most endpoints use API key authentication:

```sh
curl -sS \
  -H "x-api-key: $CRAWLORA_API_KEY" \
  "https://api.crawlora.net/api/v1/bing/search?q=coffee&count=10"
```

## Current Release Snapshot

| Surface | Current release | Coverage |
| --- | --- | --- |
| Public SDKs | `v1.53.7` source across six SDKs; current published packages are Go, TypeScript, Python, Ruby and PHP `v1.53.7`; Maven Central is `1.51.0`; Rust is `v1.50.0` | 5,611 operations in six SDK sources; 4,140 in Rust |
| MCP catalog | [`crawlora-mcp@1.17.28`](https://www.npmjs.com/package/crawlora-mcp) | 5,524 tools across 576 catalog groups |
| Agent Skills | [`crawlora-skills@1.24.57`](https://github.com/Crawlora-org/crawlora-skills) | 232 installable skills, including 182 bundled skills; the `crawlora` public-data catalog has 6,081 tools across 631 groups |
| OpenClaw | [`crawlora-openclaw-skill@1.3.2`](https://github.com/Crawlora-org/crawlora-openclaw-skill) | Hosted-MCP skill plus native tool plugin |
| n8n | [`n8n-nodes-crawlora@0.10.0`](https://www.npmjs.com/package/n8n-nodes-crawlora) | 266 curated operations across 26 resources |

The generated SDKs and MCP catalog track the same public API contract. The n8n,
Zapier, and Make integrations intentionally expose smaller, workflow-oriented
surfaces.

## Focused Platform Clients

Choose a focused package when you want just one platform's endpoints. Each
client calls Crawlora's hosted API and needs `CRAWLORA_API_KEY`; create an
account at [crawlora.net](https://crawlora.net/signup?utm_source=github&utm_medium=referral&utm_campaign=platform-clients&utm_content=client-packages-signup) and get a key in the
[console](https://crawlora.net/app?utm_source=github&utm_medium=referral&utm_campaign=platform-clients&utm_content=client-packages-console). Service usage follows your Crawlora
account plan; each package README includes runnable examples and API reference links.
Platform clients are versioned and released independently; each package's registry
page shows its current version.

| Platform | Operations | Release | Repository | Language registries |
| --- | ---: | --- | --- | --- |
| Reddit | 12 | `0.1.2` | [`crawlora-reddit`](https://github.com/Crawlora-org/crawlora-reddit) | [npm](https://www.npmjs.com/package/@crawlora-org/reddit) · [PyPI](https://pypi.org/project/crawlora-reddit/) · [Go module](https://github.com/Crawlora-org/crawlora-reddit) · [RubyGems](https://rubygems.org/gems/crawlora-reddit) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-reddit) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-reddit/packages) · [Packagist](https://packagist.org/packages/crawlora/reddit) · [crates.io](https://crates.io/crates/crawlora-reddit) |
| TikTok | 25 | `0.1.3` | [`crawlora-tiktok`](https://github.com/Crawlora-org/crawlora-tiktok) | [npm](https://www.npmjs.com/package/@crawlora-org/tiktok) · [PyPI](https://pypi.org/project/crawlora-tiktok/) · [Go module](https://github.com/Crawlora-org/crawlora-tiktok) · [RubyGems](https://rubygems.org/gems/crawlora-tiktok) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-tiktok) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-tiktok/packages) · [Packagist](https://packagist.org/packages/crawlora/tiktok) · [crates.io](https://crates.io/crates/crawlora-tiktok) |
| Amazon | 5 | `0.1.2` | [`crawlora-amazon`](https://github.com/Crawlora-org/crawlora-amazon) | [npm](https://www.npmjs.com/package/@crawlora-org/amazon) · [PyPI](https://pypi.org/project/crawlora-amazon/) · [Go module](https://github.com/Crawlora-org/crawlora-amazon) · [RubyGems](https://rubygems.org/gems/crawlora-amazon) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-amazon) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-amazon/packages) · [Packagist](https://packagist.org/packages/crawlora/amazon) · [crates.io](https://crates.io/crates/crawlora-amazon) |
| IMDb | 30 | `0.1.2` | [`crawlora-imdb`](https://github.com/Crawlora-org/crawlora-imdb) | [npm](https://www.npmjs.com/package/@crawlora-org/imdb) · [PyPI](https://pypi.org/project/crawlora-imdb/) · [Go module](https://github.com/Crawlora-org/crawlora-imdb) · [RubyGems](https://rubygems.org/gems/crawlora-imdb) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-imdb) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-imdb/packages) · [Packagist](https://packagist.org/packages/crawlora/imdb) · [crates.io](https://crates.io/crates/crawlora-imdb) |
| SofaScore | 109 | `0.3.5` | [`crawlora-sofascore`](https://github.com/Crawlora-org/crawlora-sofascore) | [npm](https://www.npmjs.com/package/@crawlora-org/sofascore) · [PyPI](https://pypi.org/project/crawlora-sofascore/) · [Go module](https://github.com/Crawlora-org/crawlora-sofascore) · [RubyGems](https://rubygems.org/gems/crawlora-sofascore) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-sofascore) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-sofascore/packages) · [Packagist](https://packagist.org/packages/crawlora/sofascore) · [crates.io](https://crates.io/crates/crawlora-sofascore) |
| Flashscore | 54 | `0.3.5` | [`crawlora-flashscore`](https://github.com/Crawlora-org/crawlora-flashscore) | [npm](https://www.npmjs.com/package/@crawlora-org/flashscore) · [PyPI](https://pypi.org/project/crawlora-flashscore/) · [Go module](https://github.com/Crawlora-org/crawlora-flashscore) · [RubyGems](https://rubygems.org/gems/crawlora-flashscore) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-flashscore) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-flashscore/packages) · [Packagist](https://packagist.org/packages/crawlora/flashscore) · [crates.io](https://crates.io/crates/crawlora-flashscore) |
| FotMob | 31 | `0.1.9` | [`crawlora-fotmob`](https://github.com/Crawlora-org/crawlora-fotmob) | [npm](https://www.npmjs.com/package/@crawlora-org/fotmob) · [PyPI](https://pypi.org/project/crawlora-fotmob/) · [Go module](https://github.com/Crawlora-org/crawlora-fotmob) · [RubyGems](https://rubygems.org/gems/crawlora-fotmob) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-fotmob) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-fotmob/packages) · [Packagist](https://packagist.org/packages/crawlora/fotmob) · [crates.io](https://crates.io/crates/crawlora-fotmob) |
| YouTube | 14 | `0.1.9` | [`crawlora-youtube`](https://github.com/Crawlora-org/crawlora-youtube) | [npm](https://www.npmjs.com/package/@crawlora-org/youtube) · [PyPI](https://pypi.org/project/crawlora-youtube/) · [Go module](https://github.com/Crawlora-org/crawlora-youtube) · [RubyGems](https://rubygems.org/gems/crawlora-youtube) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-youtube) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-youtube/packages) · [Packagist](https://packagist.org/packages/crawlora/youtube) · [crates.io](https://crates.io/crates/crawlora-youtube) |
| Better Business Bureau | 16 | `0.3.1` | [`crawlora-bbb`](https://github.com/Crawlora-org/crawlora-bbb) | [npm](https://www.npmjs.com/package/@crawlora-org/bbb) · [PyPI](https://pypi.org/project/crawlora-bbb/) · [Go module](https://github.com/Crawlora-org/crawlora-bbb) · [RubyGems](https://rubygems.org/gems/crawlora-bbb) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-bbb) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-bbb/packages) · [Packagist](https://packagist.org/packages/crawlora/bbb) · [crates.io](https://crates.io/crates/crawlora-bbb) |
| Google | 40 | `0.1.1` | [`crawlora-google`](https://github.com/Crawlora-org/crawlora-google) | [npm](https://www.npmjs.com/package/@crawlora-org/google) · [PyPI](https://pypi.org/project/crawlora-google/) · [Go module](https://github.com/Crawlora-org/crawlora-google) · [RubyGems](https://rubygems.org/gems/crawlora-google) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-google) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-google/packages) · [Packagist](https://packagist.org/packages/crawlora/google) · [crates.io](https://crates.io/crates/crawlora-google) |
| Bing | 5 | `0.1.1` | [`crawlora-bing`](https://github.com/Crawlora-org/crawlora-bing) | [npm](https://www.npmjs.com/package/@crawlora-org/bing) · [PyPI](https://pypi.org/project/crawlora-bing/) · [Go module](https://github.com/Crawlora-org/crawlora-bing) · [RubyGems](https://rubygems.org/gems/crawlora-bing) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-bing) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-bing/packages) · [Packagist](https://packagist.org/packages/crawlora/bing) · [crates.io](https://crates.io/crates/crawlora-bing) |
| Brave Search | 5 | `0.1.1` | [`crawlora-brave`](https://github.com/Crawlora-org/crawlora-brave) | [npm](https://www.npmjs.com/package/@crawlora-org/brave) · [PyPI](https://pypi.org/project/crawlora-brave/) · [Go module](https://github.com/Crawlora-org/crawlora-brave) · [RubyGems](https://rubygems.org/gems/crawlora-brave) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-brave) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-brave/packages) · [Packagist](https://packagist.org/packages/crawlora/brave) · [crates.io](https://crates.io/crates/crawlora-brave) |
| DuckDuckGo | 6 | `0.1.1` | [`crawlora-duckduckgo`](https://github.com/Crawlora-org/crawlora-duckduckgo) | [npm](https://www.npmjs.com/package/@crawlora-org/duckduckgo) · [PyPI](https://pypi.org/project/crawlora-duckduckgo/) · [Go module](https://github.com/Crawlora-org/crawlora-duckduckgo) · [RubyGems](https://rubygems.org/gems/crawlora-duckduckgo) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-duckduckgo) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-duckduckgo/packages) · [Packagist](https://packagist.org/packages/crawlora/duckduckgo) · [crates.io](https://crates.io/crates/crawlora-duckduckgo) |
| eBay | 10 | `0.1.1` | [`crawlora-ebay`](https://github.com/Crawlora-org/crawlora-ebay) | [npm](https://www.npmjs.com/package/@crawlora-org/ebay) · [PyPI](https://pypi.org/project/crawlora-ebay/) · [Go module](https://github.com/Crawlora-org/crawlora-ebay) · [RubyGems](https://rubygems.org/gems/crawlora-ebay) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-ebay) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-ebay/packages) · [Packagist](https://packagist.org/packages/crawlora/ebay) · [crates.io](https://crates.io/crates/crawlora-ebay) |
| Google Play | 11 | `0.1.1` | [`crawlora-googleplay`](https://github.com/Crawlora-org/crawlora-googleplay) | [npm](https://www.npmjs.com/package/@crawlora-org/googleplay) · [PyPI](https://pypi.org/project/crawlora-googleplay/) · [Go module](https://github.com/Crawlora-org/crawlora-googleplay) · [RubyGems](https://rubygems.org/gems/crawlora-googleplay) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-googleplay) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-googleplay/packages) · [Packagist](https://packagist.org/packages/crawlora/googleplay) · [crates.io](https://crates.io/crates/crawlora-googleplay) |
| App Store | 15 | `0.1.1` | [`crawlora-appstore`](https://github.com/Crawlora-org/crawlora-appstore) | [npm](https://www.npmjs.com/package/@crawlora-org/appstore) · [PyPI](https://pypi.org/project/crawlora-appstore/) · [Go module](https://github.com/Crawlora-org/crawlora-appstore) · [RubyGems](https://rubygems.org/gems/crawlora-appstore) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-appstore) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-appstore/packages) · [Packagist](https://packagist.org/packages/crawlora/appstore) · [crates.io](https://crates.io/crates/crawlora-appstore) |
| Airbnb | 7 | `0.1.1` | [`crawlora-airbnb`](https://github.com/Crawlora-org/crawlora-airbnb) | [npm](https://www.npmjs.com/package/@crawlora-org/airbnb) · [PyPI](https://pypi.org/project/crawlora-airbnb/) · [Go module](https://github.com/Crawlora-org/crawlora-airbnb) · [RubyGems](https://rubygems.org/gems/crawlora-airbnb) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-airbnb) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-airbnb/packages) · [Packagist](https://packagist.org/packages/crawlora/airbnb) · [crates.io](https://crates.io/crates/crawlora-airbnb) |
| Spotify | 38 | `0.1.1` | [`crawlora-spotify`](https://github.com/Crawlora-org/crawlora-spotify) | [npm](https://www.npmjs.com/package/@crawlora-org/spotify) · [PyPI](https://pypi.org/project/crawlora-spotify/) · [Go module](https://github.com/Crawlora-org/crawlora-spotify) · [RubyGems](https://rubygems.org/gems/crawlora-spotify) · [Maven Central](https://central.sonatype.com/artifact/net.crawlora/crawlora-spotify) / [GitHub Packages](https://github.com/Crawlora-org/crawlora-spotify/packages) · [Packagist](https://packagist.org/packages/crawlora/spotify) · [crates.io](https://crates.io/crates/crawlora-spotify) |
| HLTV | 16 | `0.1.0` | [`crawlora-hltv`](https://github.com/Crawlora-org/crawlora-hltv) | [npm](https://www.npmjs.com/package/@crawlora-org/hltv) · [PyPI](https://pypi.org/project/crawlora-hltv/) · [Go module](https://github.com/Crawlora-org/crawlora-hltv) · [RubyGems](https://rubygems.org/gems/crawlora-hltv) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-hltv/packages) · [Packagist](https://packagist.org/packages/crawlora/hltv) · [crates.io](https://crates.io/crates/crawlora-hltv) |
| LiveScore | 16 | `0.1.0` | [`crawlora-livescore`](https://github.com/Crawlora-org/crawlora-livescore) | [npm](https://www.npmjs.com/package/@crawlora-org/livescore) · [PyPI](https://pypi.org/project/crawlora-livescore/) · [Go module](https://github.com/Crawlora-org/crawlora-livescore) · [RubyGems](https://rubygems.org/gems/crawlora-livescore) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-livescore/packages) · [Packagist](https://packagist.org/packages/crawlora/livescore) · [crates.io](https://crates.io/crates/crawlora-livescore) |
| NetShort | 10 | `0.1.0` | [`crawlora-netshort`](https://github.com/Crawlora-org/crawlora-netshort) | [npm](https://www.npmjs.com/package/@crawlora-org/netshort) · [PyPI](https://pypi.org/project/crawlora-netshort/) · [Go module](https://github.com/Crawlora-org/crawlora-netshort) · [RubyGems](https://rubygems.org/gems/crawlora-netshort) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-netshort/packages) · [Packagist](https://packagist.org/packages/crawlora/netshort) · [crates.io](https://crates.io/crates/crawlora-netshort) |
| Alt | 9 | `0.1.0` | [`crawlora-alt`](https://github.com/Crawlora-org/crawlora-alt) | [npm](https://www.npmjs.com/package/@crawlora-org/alt) · [Go module](https://github.com/Crawlora-org/crawlora-alt) · [RubyGems](https://rubygems.org/gems/crawlora-alt) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-alt/packages) · [Packagist](https://packagist.org/packages/crawlora/alt) · [crates.io](https://crates.io/crates/crawlora-alt) |
| SNKRDUNK | 14 | `0.1.0` | [`crawlora-snkrdunk`](https://github.com/Crawlora-org/crawlora-snkrdunk) | [npm](https://www.npmjs.com/package/@crawlora-org/snkrdunk) · [Go module](https://github.com/Crawlora-org/crawlora-snkrdunk) · [RubyGems](https://rubygems.org/gems/crawlora-snkrdunk) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-snkrdunk/packages) · [Packagist](https://packagist.org/packages/crawlora/snkrdunk) · [crates.io](https://crates.io/crates/crawlora-snkrdunk) |
| TCGplayer | 9 | `0.1.0` | [`crawlora-tcgplayer`](https://github.com/Crawlora-org/crawlora-tcgplayer) | [npm](https://www.npmjs.com/package/@crawlora-org/tcgplayer) · [PyPI](https://pypi.org/project/crawlora-tcgplayer/) · [Go module](https://github.com/Crawlora-org/crawlora-tcgplayer) · [RubyGems](https://rubygems.org/gems/crawlora-tcgplayer) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-tcgplayer/packages) · [Packagist](https://packagist.org/packages/crawlora/tcgplayer) · [crates.io](https://crates.io/crates/crawlora-tcgplayer) |
| FUT.GG | 33 | `0.1.0` | [`crawlora-futgg`](https://github.com/Crawlora-org/crawlora-futgg) | [npm](https://www.npmjs.com/package/@crawlora-org/futgg) · [Go module](https://github.com/Crawlora-org/crawlora-futgg) · [RubyGems](https://rubygems.org/gems/crawlora-futgg) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-futgg/packages) · [Packagist](https://packagist.org/packages/crawlora/futgg) · [crates.io](https://crates.io/crates/crawlora-futgg) |
| Fanatics Collect | 15 | `0.1.0` | [`crawlora-fanaticscollect`](https://github.com/Crawlora-org/crawlora-fanaticscollect) | [npm](https://www.npmjs.com/package/@crawlora-org/fanaticscollect) · [Go module](https://github.com/Crawlora-org/crawlora-fanaticscollect) · [RubyGems](https://rubygems.org/gems/crawlora-fanaticscollect) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-fanaticscollect/packages) · [Packagist](https://packagist.org/packages/crawlora/fanaticscollect) · [crates.io](https://crates.io/crates/crawlora-fanaticscollect) |
| PineDrama | 6 | `0.1.0` | [`crawlora-pinedrama`](https://github.com/Crawlora-org/crawlora-pinedrama) | [npm](https://www.npmjs.com/package/@crawlora-org/pinedrama) · [Go module](https://github.com/Crawlora-org/crawlora-pinedrama) · [RubyGems](https://rubygems.org/gems/crawlora-pinedrama) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-pinedrama/packages) · [Packagist](https://packagist.org/packages/crawlora/pinedrama) · [crates.io](https://crates.io/crates/crawlora-pinedrama) |
| PlayStation | 10 | `0.1.0` | [`crawlora-playstation`](https://github.com/Crawlora-org/crawlora-playstation) | [npm](https://www.npmjs.com/package/@crawlora-org/playstation) · [Go module](https://github.com/Crawlora-org/crawlora-playstation) · [RubyGems](https://rubygems.org/gems/crawlora-playstation) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-playstation/packages) · [Packagist](https://packagist.org/packages/crawlora/playstation) · [crates.io](https://crates.io/crates/crawlora-playstation) |
| Limitless TCG | 30 | `0.1.0` | [`crawlora-limitless`](https://github.com/Crawlora-org/crawlora-limitless) | [npm](https://www.npmjs.com/package/@crawlora-org/limitless) · [Go module](https://github.com/Crawlora-org/crawlora-limitless) · [RubyGems](https://rubygems.org/gems/crawlora-limitless) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-limitless/packages) · [Packagist](https://packagist.org/packages/crawlora/limitless) · [crates.io](https://crates.io/crates/crawlora-limitless) |
| VK | 47 | `0.1.0` | [`crawlora-vk`](https://github.com/Crawlora-org/crawlora-vk) | [npm](https://www.npmjs.com/package/@crawlora-org/vk) · [Go module](https://github.com/Crawlora-org/crawlora-vk) · [RubyGems](https://rubygems.org/gems/crawlora-vk) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-vk/packages) · [Packagist](https://packagist.org/packages/crawlora/vk) · [crates.io](https://crates.io/crates/crawlora-vk) |
| TradingView | 37 | `0.1.0` | [`crawlora-tradingview`](https://github.com/Crawlora-org/crawlora-tradingview) | [npm](https://www.npmjs.com/package/@crawlora-org/tradingview) · [Go module](https://github.com/Crawlora-org/crawlora-tradingview) · [RubyGems](https://rubygems.org/gems/crawlora-tradingview) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-tradingview/packages) · [Packagist](https://packagist.org/packages/crawlora/tradingview) |
| Steam | 28 | `0.1.0` | [`crawlora-steam`](https://github.com/Crawlora-org/crawlora-steam) | [npm](https://www.npmjs.com/package/@crawlora-org/steam) · [Go module](https://github.com/Crawlora-org/crawlora-steam) · [RubyGems](https://rubygems.org/gems/crawlora-steam) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-steam/packages) · [Packagist](https://packagist.org/packages/crawlora/steam) |
| Crunchyroll | 30 | `0.1.0` | [`crawlora-crunchyroll`](https://github.com/Crawlora-org/crawlora-crunchyroll) | [npm](https://www.npmjs.com/package/@crawlora-org/crunchyroll) · [Go module](https://github.com/Crawlora-org/crawlora-crunchyroll) · [RubyGems](https://rubygems.org/gems/crawlora-crunchyroll) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-crunchyroll/packages) · [Packagist](https://packagist.org/packages/crawlora/crunchyroll) |
| Mastodon | 44 | `0.1.0` | [`crawlora-mastodon`](https://github.com/Crawlora-org/crawlora-mastodon) | [npm](https://www.npmjs.com/package/@crawlora-org/mastodon) · [Go module](https://github.com/Crawlora-org/crawlora-mastodon) · [RubyGems](https://rubygems.org/gems/crawlora-mastodon) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-mastodon/packages) · [Packagist](https://packagist.org/packages/crawlora/mastodon) |
| Gab | 33 | `0.1.0` | [`crawlora-gab`](https://github.com/Crawlora-org/crawlora-gab) | [npm](https://www.npmjs.com/package/@crawlora-org/gab) · [Go module](https://github.com/Crawlora-org/crawlora-gab) · [RubyGems](https://rubygems.org/gems/crawlora-gab) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-gab/packages) · [Packagist](https://packagist.org/packages/crawlora/gab) |
| DefiLlama | 27 | `0.1.0` | [`crawlora-defillama`](https://github.com/Crawlora-org/crawlora-defillama) | [npm](https://www.npmjs.com/package/@crawlora-org/defillama) · [Go module](https://github.com/Crawlora-org/crawlora-defillama) · [RubyGems](https://rubygems.org/gems/crawlora-defillama) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-defillama/packages) · [Packagist](https://packagist.org/packages/crawlora/defillama) |
| FlightAware | 20 | `0.1.0` | [`crawlora-flightaware`](https://github.com/Crawlora-org/crawlora-flightaware) | [npm](https://www.npmjs.com/package/@crawlora-org/flightaware) · [Go module](https://github.com/Crawlora-org/crawlora-flightaware) · [RubyGems](https://rubygems.org/gems/crawlora-flightaware) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-flightaware/packages) · [Packagist](https://packagist.org/packages/crawlora/flightaware) |
| Christie’s | 20 | `0.1.0` | [`crawlora-christies`](https://github.com/Crawlora-org/crawlora-christies) | [npm](https://www.npmjs.com/package/@crawlora-org/christies) · [Go module](https://github.com/Crawlora-org/crawlora-christies) · [RubyGems](https://rubygems.org/gems/crawlora-christies) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-christies/packages) · [Packagist](https://packagist.org/packages/crawlora/christies) |
| CoinMarketCap | 18 | `0.1.0` | [`crawlora-coinmarketcap`](https://github.com/Crawlora-org/crawlora-coinmarketcap) | [npm](https://www.npmjs.com/package/@crawlora-org/coinmarketcap) · [Go module](https://github.com/Crawlora-org/crawlora-coinmarketcap) · [RubyGems](https://rubygems.org/gems/crawlora-coinmarketcap) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-coinmarketcap/packages) · [Packagist](https://packagist.org/packages/crawlora/coinmarketcap) |
| Flightradar24 | 15 | `0.1.0` | [`crawlora-flightradar24`](https://github.com/Crawlora-org/crawlora-flightradar24) | [npm](https://www.npmjs.com/package/@crawlora-org/flightradar24) · [Go module](https://github.com/Crawlora-org/crawlora-flightradar24) · [RubyGems](https://rubygems.org/gems/crawlora-flightradar24) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-flightradar24/packages) · [Packagist](https://packagist.org/packages/crawlora/flightradar24) |
| DEX Screener | 13 | `0.1.0` | [`crawlora-dexscreener`](https://github.com/Crawlora-org/crawlora-dexscreener) | [npm](https://www.npmjs.com/package/@crawlora-org/dexscreener) · [Go module](https://github.com/Crawlora-org/crawlora-dexscreener) · [RubyGems](https://rubygems.org/gems/crawlora-dexscreener) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-dexscreener/packages) · [Packagist](https://packagist.org/packages/crawlora/dexscreener) |
| Truth Social | 13 | `0.1.0` | [`crawlora-truthsocial`](https://github.com/Crawlora-org/crawlora-truthsocial) | [npm](https://www.npmjs.com/package/@crawlora-org/truthsocial) · [Go module](https://github.com/Crawlora-org/crawlora-truthsocial) · [RubyGems](https://rubygems.org/gems/crawlora-truthsocial) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-truthsocial/packages) · [Packagist](https://packagist.org/packages/crawlora/truthsocial) |
| Eventbrite | 10 | `0.1.0` | [`crawlora-eventbrite`](https://github.com/Crawlora-org/crawlora-eventbrite) | [npm](https://www.npmjs.com/package/@crawlora-org/eventbrite) · [Go module](https://github.com/Crawlora-org/crawlora-eventbrite) · [RubyGems](https://rubygems.org/gems/crawlora-eventbrite) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-eventbrite/packages) · [Packagist](https://packagist.org/packages/crawlora/eventbrite) |
| Jobs | 168 | `0.1.0` | [`crawlora-jobs`](https://github.com/Crawlora-org/crawlora-jobs) | [npm](https://www.npmjs.com/package/@crawlora-org/jobs) · [Go module](https://github.com/Crawlora-org/crawlora-jobs) · [RubyGems](https://rubygems.org/gems/crawlora-jobs) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-jobs/packages) · [Packagist](https://packagist.org/packages/crawlora/jobs) |
| Threads | 10 | `0.1.0` | [`crawlora-threads`](https://github.com/Crawlora-org/crawlora-threads) | [npm](https://www.npmjs.com/package/@crawlora-org/threads) · [Go module](https://github.com/Crawlora-org/crawlora-threads) · [RubyGems](https://rubygems.org/gems/crawlora-threads) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-threads/packages) · [Packagist](https://packagist.org/packages/crawlora/threads) |
| Chrome Web Store | 12 | `0.1.0` | [`crawlora-chromewebstore`](https://github.com/Crawlora-org/crawlora-chromewebstore) | [npm](https://www.npmjs.com/package/@crawlora-org/chromewebstore) · [Go module](https://github.com/Crawlora-org/crawlora-chromewebstore) · [RubyGems](https://rubygems.org/gems/crawlora-chromewebstore) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-chromewebstore/packages) · [Packagist](https://packagist.org/packages/crawlora/chromewebstore) |
| Target | 8 | `0.1.0` | [`crawlora-target`](https://github.com/Crawlora-org/crawlora-target) | [npm](https://www.npmjs.com/package/@crawlora-org/target) · [Go module](https://github.com/Crawlora-org/crawlora-target) · [RubyGems](https://rubygems.org/gems/crawlora-target) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-target/packages) · [Packagist](https://packagist.org/packages/crawlora/target) |
| Pinterest | 8 | `0.1.0` | [`crawlora-pinterest`](https://github.com/Crawlora-org/crawlora-pinterest) | [npm](https://www.npmjs.com/package/@crawlora-org/pinterest) · [Go module](https://github.com/Crawlora-org/crawlora-pinterest) · [RubyGems](https://rubygems.org/gems/crawlora-pinterest) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-pinterest/packages) · [Packagist](https://packagist.org/packages/crawlora/pinterest) |
| COMC | 3 | `0.1.0` | [`crawlora-comc`](https://github.com/Crawlora-org/crawlora-comc) | [npm](https://www.npmjs.com/package/@crawlora-org/comc) · [Go module](https://github.com/Crawlora-org/crawlora-comc) · [RubyGems](https://rubygems.org/gems/crawlora-comc) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-comc/packages) · [Packagist](https://packagist.org/packages/crawlora/comc) |
| Goldin | 5 | `0.1.0` | [`crawlora-goldin`](https://github.com/Crawlora-org/crawlora-goldin) | [npm](https://www.npmjs.com/package/@crawlora-org/goldin) · [Go module](https://github.com/Crawlora-org/crawlora-goldin) · [RubyGems](https://rubygems.org/gems/crawlora-goldin) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-goldin/packages) · [Packagist](https://packagist.org/packages/crawlora/goldin) |
| Chewy | 14 | `0.1.0` | [`crawlora-chewy`](https://github.com/Crawlora-org/crawlora-chewy) | [npm](https://www.npmjs.com/package/@crawlora-org/chewy) · [Go module](https://github.com/Crawlora-org/crawlora-chewy) · [RubyGems](https://rubygems.org/gems/crawlora-chewy) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-chewy/packages) · [Packagist](https://packagist.org/packages/crawlora/chewy) |
| Map Genie | 10 | `0.1.0` | [`crawlora-mapgenie`](https://github.com/Crawlora-org/crawlora-mapgenie) | [npm](https://www.npmjs.com/package/@crawlora-org/mapgenie) · [Go module](https://github.com/Crawlora-org/crawlora-mapgenie) · [RubyGems](https://rubygems.org/gems/crawlora-mapgenie) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-mapgenie/packages) · [Packagist](https://packagist.org/packages/crawlora/mapgenie) |
| Xbox | 5 | `0.1.0` | [`crawlora-xbox`](https://github.com/Crawlora-org/crawlora-xbox) | [npm](https://www.npmjs.com/package/@crawlora-org/xbox) · [Go module](https://github.com/Crawlora-org/crawlora-xbox) · [RubyGems](https://rubygems.org/gems/crawlora-xbox) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-xbox/packages) · [Packagist](https://packagist.org/packages/crawlora/xbox) |
| Metacritic | 10 | `0.1.0` | [`crawlora-metacritic`](https://github.com/Crawlora-org/crawlora-metacritic) | [npm](https://www.npmjs.com/package/@crawlora-org/metacritic) · [Go module](https://github.com/Crawlora-org/crawlora-metacritic) · [RubyGems](https://rubygems.org/gems/crawlora-metacritic) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-metacritic/packages) · [Packagist](https://packagist.org/packages/crawlora/metacritic) |
| Box Office Mojo | 21 | `0.1.0` | [`crawlora-boxofficemojo`](https://github.com/Crawlora-org/crawlora-boxofficemojo) | [npm](https://www.npmjs.com/package/@crawlora-org/boxofficemojo) · [Go module](https://github.com/Crawlora-org/crawlora-boxofficemojo) · [RubyGems](https://rubygems.org/gems/crawlora-boxofficemojo) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-boxofficemojo/packages) · [Packagist](https://packagist.org/packages/crawlora/boxofficemojo) |
| PriceCharting | 6 | `0.1.0` | [`crawlora-pricecharting`](https://github.com/Crawlora-org/crawlora-pricecharting) | [npm](https://www.npmjs.com/package/@crawlora-org/pricecharting) · [Go module](https://github.com/Crawlora-org/crawlora-pricecharting) · [RubyGems](https://rubygems.org/gems/crawlora-pricecharting) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-pricecharting/packages) · [Packagist](https://packagist.org/packages/crawlora/pricecharting) |
| StockX | 5 | `0.1.0` | [`crawlora-stockx`](https://github.com/Crawlora-org/crawlora-stockx) | [npm](https://www.npmjs.com/package/@crawlora-org/stockx) · [Go module](https://github.com/Crawlora-org/crawlora-stockx) · [RubyGems](https://rubygems.org/gems/crawlora-stockx) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-stockx/packages/3469045?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/stockx) |
| Yelp | 8 | `0.1.0` | [`crawlora-yelp`](https://github.com/Crawlora-org/crawlora-yelp) | [npm](https://www.npmjs.com/package/@crawlora-org/yelp) · [Go module](https://github.com/Crawlora-org/crawlora-yelp) · [RubyGems](https://rubygems.org/gems/crawlora-yelp) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-yelp/packages/3469044?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/yelp) |
| Courtyard | 28 | `0.1.0` | [`crawlora-courtyard`](https://github.com/Crawlora-org/crawlora-courtyard) | [npm](https://www.npmjs.com/package/@crawlora-org/courtyard) · [Go module](https://github.com/Crawlora-org/crawlora-courtyard) · [RubyGems](https://rubygems.org/gems/crawlora-courtyard) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-courtyard/packages/3469059?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/courtyard) |
| CBS Sports | 5 | `0.1.0` | [`crawlora-cbssports`](https://github.com/Crawlora-org/crawlora-cbssports) | [npm](https://www.npmjs.com/package/@crawlora-org/cbssports) · [Go module](https://github.com/Crawlora-org/crawlora-cbssports) · [RubyGems](https://rubygems.org/gems/crawlora-cbssports) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-cbssports/packages/3469055?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/cbssports) |
| Fiverr | 3 | `0.1.0` | [`crawlora-fiverr`](https://github.com/Crawlora-org/crawlora-fiverr) | [npm](https://www.npmjs.com/package/@crawlora-org/fiverr) · [Go module](https://github.com/Crawlora-org/crawlora-fiverr) · [RubyGems](https://rubygems.org/gems/crawlora-fiverr) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-fiverr/packages/3469057?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/fiverr) |
| Apple Maps | 19 | `0.1.0` | [`crawlora-apple-maps`](https://github.com/Crawlora-org/crawlora-apple-maps) | [npm](https://www.npmjs.com/package/@crawlora-org/apple-maps) · [Go module](https://github.com/Crawlora-org/crawlora-apple-maps) · [RubyGems](https://rubygems.org/gems/crawlora-apple-maps) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-apple-maps/packages/3469048?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/apple-maps) |
| Google Patents | 6 | `0.1.0` | [`crawlora-googlepatents`](https://github.com/Crawlora-org/crawlora-googlepatents) | [npm](https://www.npmjs.com/package/@crawlora-org/googlepatents) · [Go module](https://github.com/Crawlora-org/crawlora-googlepatents) · [RubyGems](https://rubygems.org/gems/crawlora-googlepatents) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-googlepatents/packages/3469069?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/googlepatents) |
| ESPN | 14 | `0.1.0` | [`crawlora-espn`](https://github.com/Crawlora-org/crawlora-espn) | [npm](https://www.npmjs.com/package/@crawlora-org/espn) · [Go module](https://github.com/Crawlora-org/crawlora-espn) · [RubyGems](https://rubygems.org/gems/crawlora-espn) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-espn/packages/3469049?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/espn) |
| Reverb | 8 | `0.1.0` | [`crawlora-reverb`](https://github.com/Crawlora-org/crawlora-reverb) | [npm](https://www.npmjs.com/package/@crawlora-org/reverb) · [Go module](https://github.com/Crawlora-org/crawlora-reverb) · [RubyGems](https://rubygems.org/gems/crawlora-reverb) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-reverb/packages/3469050?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/reverb) |
| Twitch | 22 | `0.1.0` | [`crawlora-twitch`](https://github.com/Crawlora-org/crawlora-twitch) | [npm](https://www.npmjs.com/package/@crawlora-org/twitch) · [Go module](https://github.com/Crawlora-org/crawlora-twitch) · [RubyGems](https://rubygems.org/gems/crawlora-twitch) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-twitch/packages/3469060?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/twitch) |
| Letterboxd | 21 | `0.1.0` | [`crawlora-letterboxd`](https://github.com/Crawlora-org/crawlora-letterboxd) | [npm](https://www.npmjs.com/package/@crawlora-org/letterboxd) · [Go module](https://github.com/Crawlora-org/crawlora-letterboxd) · [RubyGems](https://rubygems.org/gems/crawlora-letterboxd) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-letterboxd/packages/3469056?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/letterboxd) |
| Skyscanner | 31 | `0.1.0` | [`crawlora-skyscanner`](https://github.com/Crawlora-org/crawlora-skyscanner) | [npm](https://www.npmjs.com/package/@crawlora-org/skyscanner) · [Go module](https://github.com/Crawlora-org/crawlora-skyscanner) · [RubyGems](https://rubygems.org/gems/crawlora-skyscanner) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-skyscanner/packages/3469053?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/skyscanner) |
| Depop | 10 | `0.1.0` | [`crawlora-depop`](https://github.com/Crawlora-org/crawlora-depop) | [npm](https://www.npmjs.com/package/@crawlora-org/depop) · [Go module](https://github.com/Crawlora-org/crawlora-depop) · [RubyGems](https://rubygems.org/gems/crawlora-depop) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-depop/packages/3469052?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/depop) |
| Grailed | 11 | `0.1.0` | [`crawlora-grailed`](https://github.com/Crawlora-org/crawlora-grailed) | [npm](https://www.npmjs.com/package/@crawlora-org/grailed) · [Go module](https://github.com/Crawlora-org/crawlora-grailed) · [RubyGems](https://rubygems.org/gems/crawlora-grailed) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-grailed/packages/3469058?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/grailed) |
| Poshmark | 8 | `0.1.0` | [`crawlora-poshmark`](https://github.com/Crawlora-org/crawlora-poshmark) | [npm](https://www.npmjs.com/package/@crawlora-org/poshmark) · [Go module](https://github.com/Crawlora-org/crawlora-poshmark) · [RubyGems](https://rubygems.org/gems/crawlora-poshmark) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-poshmark/packages/3469051?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/poshmark) |
| Walmart | 3 | `0.1.0` | [`crawlora-walmart`](https://github.com/Crawlora-org/crawlora-walmart) | [npm](https://www.npmjs.com/package/@crawlora-org/walmart) · [Go module](https://github.com/Crawlora-org/crawlora-walmart) · [RubyGems](https://rubygems.org/gems/crawlora-walmart) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-walmart/packages/3469066?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/walmart) |
| Web Retrieval | 9 | `0.1.0` | [`crawlora-web`](https://github.com/Crawlora-org/crawlora-web) | [npm](https://www.npmjs.com/package/@crawlora-org/web) · [Go module](https://github.com/Crawlora-org/crawlora-web) · [RubyGems](https://rubygems.org/gems/crawlora-web) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-web/packages/3469063?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/web) |
| Datasets | 226 | `0.1.0` | [`crawlora-datasets`](https://github.com/Crawlora-org/crawlora-datasets) | [npm](https://www.npmjs.com/package/@crawlora-org/datasets) · [Go module](https://github.com/Crawlora-org/crawlora-datasets) · [RubyGems](https://rubygems.org/gems/crawlora-datasets) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-datasets/packages/3469067?version=0.1.0) · [Packagist](https://packagist.org/packages/crawlora/datasets) |
| Kalshi | 21 | `0.1.0` | [`crawlora-kalshi`](https://github.com/Crawlora-org/crawlora-kalshi) | [npm](https://www.npmjs.com/package/@crawlora-org/kalshi) · [Go module](https://github.com/Crawlora-org/crawlora-kalshi) · [RubyGems](https://rubygems.org/gems/crawlora-kalshi) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-kalshi/packages) · [Packagist](https://packagist.org/packages/crawlora/kalshi) |
| CoinGecko | 21 | `0.1.0` | [`crawlora-coingecko`](https://github.com/Crawlora-org/crawlora-coingecko) | [npm](https://www.npmjs.com/package/@crawlora-org/coingecko) · [Go module](https://github.com/Crawlora-org/crawlora-coingecko) · [RubyGems](https://rubygems.org/gems/crawlora-coingecko) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-coingecko/packages) · [Packagist](https://packagist.org/packages/crawlora/coingecko) |
| OpenSea | 36 | `0.1.0` | [`crawlora-opensea`](https://github.com/Crawlora-org/crawlora-opensea) | [npm](https://www.npmjs.com/package/@crawlora-org/opensea) · [Go module](https://github.com/Crawlora-org/crawlora-opensea) · [RubyGems](https://rubygems.org/gems/crawlora-opensea) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-opensea/packages) · [Packagist](https://packagist.org/packages/crawlora/opensea) |
| Formula 1 | 34 | `0.1.0` | [`crawlora-formula1`](https://github.com/Crawlora-org/crawlora-formula1) | [npm](https://www.npmjs.com/package/@crawlora-org/formula1) · [Go module](https://github.com/Crawlora-org/crawlora-formula1) · [RubyGems](https://rubygems.org/gems/crawlora-formula1) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-formula1/packages) · [Packagist](https://packagist.org/packages/crawlora/formula1) |
| NHL | 32 | `0.1.0` | [`crawlora-nhl`](https://github.com/Crawlora-org/crawlora-nhl) | [npm](https://www.npmjs.com/package/@crawlora-org/nhl) · [Go module](https://github.com/Crawlora-org/crawlora-nhl) · [RubyGems](https://rubygems.org/gems/crawlora-nhl) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-nhl/packages) · [Packagist](https://packagist.org/packages/crawlora/nhl) |
| ESPNcricinfo | 25 | `0.1.0` | [`crawlora-cricinfo`](https://github.com/Crawlora-org/crawlora-cricinfo) | [npm](https://www.npmjs.com/package/@crawlora-org/cricinfo) · [Go module](https://github.com/Crawlora-org/crawlora-cricinfo) · [RubyGems](https://rubygems.org/gems/crawlora-cricinfo) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-cricinfo/packages) · [Packagist](https://packagist.org/packages/crawlora/cricinfo) |
| PGA TOUR | 31 | `0.1.0` | [`crawlora-pgatour`](https://github.com/Crawlora-org/crawlora-pgatour) | [npm](https://www.npmjs.com/package/@crawlora-org/pgatour) · [Go module](https://github.com/Crawlora-org/crawlora-pgatour) · [RubyGems](https://rubygems.org/gems/crawlora-pgatour) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-pgatour/packages) · [Packagist](https://packagist.org/packages/crawlora/pgatour) |
| Sportskeeda | 48 | `0.1.0` | [`crawlora-sportskeeda`](https://github.com/Crawlora-org/crawlora-sportskeeda) | [npm](https://www.npmjs.com/package/@crawlora-org/sportskeeda) · [Go module](https://github.com/Crawlora-org/crawlora-sportskeeda) · [RubyGems](https://rubygems.org/gems/crawlora-sportskeeda) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-sportskeeda/packages) · [Packagist](https://packagist.org/packages/crawlora/sportskeeda) |
| MotoGP | 26 | `0.1.0` | [`crawlora-motogp`](https://github.com/Crawlora-org/crawlora-motogp) | [npm](https://www.npmjs.com/package/@crawlora-org/motogp) · [Go module](https://github.com/Crawlora-org/crawlora-motogp) · [RubyGems](https://rubygems.org/gems/crawlora-motogp) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-motogp/packages) · [Packagist](https://packagist.org/packages/crawlora/motogp) |
| WTA | 28 | `0.1.0` | [`crawlora-wta`](https://github.com/Crawlora-org/crawlora-wta) | [npm](https://www.npmjs.com/package/@crawlora-org/wta) · [Go module](https://github.com/Crawlora-org/crawlora-wta) · [RubyGems](https://rubygems.org/gems/crawlora-wta) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-wta/packages) · [Packagist](https://packagist.org/packages/crawlora/wta) |
| Goodreads | 10 | `0.1.0` | [`crawlora-goodreads`](https://github.com/Crawlora-org/crawlora-goodreads) | [npm](https://www.npmjs.com/package/@crawlora-org/goodreads) · [Go module](https://github.com/Crawlora-org/crawlora-goodreads) · [RubyGems](https://rubygems.org/gems/crawlora-goodreads) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-goodreads/packages) · [Packagist](https://packagist.org/packages/crawlora/goodreads) |
| Substack | 19 | `0.1.0` | [`crawlora-substack`](https://github.com/Crawlora-org/crawlora-substack) | [npm](https://www.npmjs.com/package/@crawlora-org/substack) · [Go module](https://github.com/Crawlora-org/crawlora-substack) · [RubyGems](https://rubygems.org/gems/crawlora-substack) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-substack/packages) · [Packagist](https://packagist.org/packages/crawlora/substack) |
| JustWatch | 21 | `0.1.0` | [`crawlora-justwatch`](https://github.com/Crawlora-org/crawlora-justwatch) | [npm](https://www.npmjs.com/package/@crawlora-org/justwatch) · [Go module](https://github.com/Crawlora-org/crawlora-justwatch) · [RubyGems](https://rubygems.org/gems/crawlora-justwatch) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-justwatch/packages) · [Packagist](https://packagist.org/packages/crawlora/justwatch) |
| Ticketmaster | 15 | `0.1.0` | [`crawlora-ticketmaster`](https://github.com/Crawlora-org/crawlora-ticketmaster) | [npm](https://www.npmjs.com/package/@crawlora-org/ticketmaster) · [Go module](https://github.com/Crawlora-org/crawlora-ticketmaster) · [RubyGems](https://rubygems.org/gems/crawlora-ticketmaster) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-ticketmaster/packages) · [Packagist](https://packagist.org/packages/crawlora/ticketmaster) |
| Songkick | 22 | `0.1.0` | [`crawlora-songkick`](https://github.com/Crawlora-org/crawlora-songkick) | [npm](https://www.npmjs.com/package/@crawlora-org/songkick) · [Go module](https://github.com/Crawlora-org/crawlora-songkick) · [RubyGems](https://rubygems.org/gems/crawlora-songkick) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-songkick/packages) · [Packagist](https://packagist.org/packages/crawlora/songkick) |
| Scryfall | 22 | `0.1.0` | [`crawlora-scryfall`](https://github.com/Crawlora-org/crawlora-scryfall) | [npm](https://www.npmjs.com/package/@crawlora-org/scryfall) · [Go module](https://github.com/Crawlora-org/crawlora-scryfall) · [RubyGems](https://rubygems.org/gems/crawlora-scryfall) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-scryfall/packages) · [Packagist](https://packagist.org/packages/crawlora/scryfall) |
| itch.io | 22 | `0.1.0` | [`crawlora-itchio`](https://github.com/Crawlora-org/crawlora-itchio) | [npm](https://www.npmjs.com/package/@crawlora-org/itchio) · [Go module](https://github.com/Crawlora-org/crawlora-itchio) · [RubyGems](https://rubygems.org/gems/crawlora-itchio) · [GitHub Packages](https://github.com/Crawlora-org/crawlora-itchio/packages) · [Packagist](https://packagist.org/packages/crawlora/itchio) |

Install the focused clients for a platform such as SofaScore:

```sh
npm install @crawlora-org/sofascore
python -m pip install crawlora-sofascore
go get github.com/Crawlora-org/crawlora-sofascore@latest
gem install crawlora-sofascore
composer require crawlora/sofascore
```

For Java, add `net.crawlora:crawlora-sofascore` to your Maven dependencies. The
Java packages are also mirrored to GitHub Packages. See each repository README
for runnable calls and response formats.

## General SDKs

Stable SDKs are available in seven languages — Go, TypeScript/JavaScript, Python,
Ruby, Java, PHP, and Rust. The six established SDK source repositories are aligned
at `v1.53.7` with 5,611 public operations; five registries expose `v1.53.7`, while
Maven Central currently serves Java `1.51.0`. Rust remains on `v1.50.0` with 4,140 operations. SDKs include
API-key authentication, base URL overrides, retries, per-request options, grouped endpoint access,
generated typed endpoint helpers, typed dynamic operation calls, pagination,
operation reference docs, usage recipes, and CI-backed release checks. See each
repository README for language-specific details.

| Language | Repository | Current release |
| --- | --- | --- |
| Go | [`crawlora-go-sdk`](https://github.com/Crawlora-org/crawlora-go-sdk) | `v1.53.7` / latest; Go Proxy and GitHub Release visible |
| TypeScript / JavaScript | [`crawlora-typescript-sdk`](https://github.com/Crawlora-org/crawlora-typescript-sdk) | `@crawlora-org/sdk@1.53.7` on npm |
| Python | [`crawlora-python-sdk`](https://github.com/Crawlora-org/crawlora-python-sdk) | `crawlora==1.53.7` on PyPI (`pip install crawlora`) |
| Ruby | [`crawlora-ruby-sdk`](https://github.com/Crawlora-org/crawlora-ruby-sdk) | `crawlora` gem `1.53.7` on RubyGems |
| Java / JVM | [`crawlora-java-sdk`](https://github.com/Crawlora-org/crawlora-java-sdk) | SDK source `v1.53.7` / 5,611 operations; Maven Central currently serves `1.51.0`; `1.53.7` is pending |
| PHP | [`crawlora-php-sdk`](https://github.com/Crawlora-org/crawlora-php-sdk) | `crawlora/sdk` `v1.53.7` on Packagist (`^1.53`) |
| Rust | [`crawlora-rust-sdk`](https://github.com/Crawlora-org/crawlora-rust-sdk) | `v1.50.0` — [`crawlora`](https://crates.io/crates/crawlora) on crates.io |

Install:

```sh
go get github.com/Crawlora-org/crawlora-go-sdk@latest
npm install @crawlora-org/sdk@latest
pip install crawlora
cargo add crawlora@1.50.0
```

The six SDK source repositories are aligned at `v1.53.7`; Java Maven Central still
serves `1.51.0` pending its quota reset. Pin
`@crawlora-org/sdk@1.53.7` for TypeScript; Rust users can pin
`crawlora = "1.50.0"` in `Cargo.toml`.

The Ruby and PHP SDKs carry the same generated contract and client features and
are published as `crawlora` on RubyGems and `crawlora/sdk` on Packagist. Java
source is aligned at `1.53.7`, while Maven Central currently serves `1.51.0`.

```sh
# Ruby — from RubyGems (the stable release):
gem install crawlora

# PHP — Stable Composer release from Packagist:
composer require crawlora/sdk:^1.53
```

Java — from Maven Central (no extra repository needed):

```xml
<dependency>
  <groupId>net.crawlora</groupId>
  <artifactId>crawlora-sdk</artifactId>
  <version>1.51.0</version>
</dependency>
```

Python example:

```python
from crawlora import CrawloraClient

crawlora = CrawloraClient(api_key="...")
result = crawlora.bing.search(q="coffee shops", count=10)
```

Go and TypeScript also expose generated typed endpoint parameters. Python ships
type stubs for endpoint groups, keyword parameters, and typed dynamic operation
calls.

TypeScript is published to npmjs as `@crawlora-org/sdk`. Python is published
to PyPI as `crawlora==1.53.7` (install with `pip install crawlora`).

## Integrations

Crawlora also ships ready-made integrations for AI agents, the Model Context
Protocol (MCP), and no-code automation platforms. The hosted MCP server at
`https://mcp.crawlora.net/mcp` is the hosted endpoint. The `crawlora-mcp` package
catalog contains 5,524 tools across 576 groups using stable `family.action` names.

| Integration | Repository | What it is |
| --- | --- | --- |
| MCP server | [`crawlora-mcp`](https://github.com/Crawlora-org/crawlora-mcp) | Version `1.17.28`. The package and local stdio catalog contains 5,524 tools across 576 groups; the hosted endpoint is `https://mcp.crawlora.net/mcp`. |
| Agent Skills | [`crawlora-skills`](https://github.com/Crawlora-org/crawlora-skills) | Version `1.24.57`. 232 installable skills, including 182 bundled installable [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) (`SKILL.md` packages); the public-data catalog contains 6,081 tools across 631 groups. Per-platform skills teach coding agents how to use the REST API. Recent additions include creator/sports research, app releases, job comparisons, company identity, pet-provider shortlists, supply-chain concentration, podcasts, patents, SEC evidence, dataset-only AI-readiness snapshots, GoodRx health information, beginner-friendly football match analysis, Reddit sentiment, Reverb used-gear price history, BBB Scam Tracker patterns, AllRecipes recipe research, ClinicalTrials.gov study research, Modrinth mod compatibility, Lichess game research, SpotHero parking comparisons, Kick streamer research, Pokémon TCG metagame research, Wattpad story research, Itch.io game-jam and indie-game research, NASCAR race research, WTA tennis research, PGA Tour research, Formula 1, Formula E, MotoGP, IndyCar, WRC rally-stage, cycling stage-race, Moto2, WorldSBK, Moto3 race research, esports tournament research, short drama catalog research, Magic metagame research, and speedrun record research. Event and venue research also covers Songkick concert calendars. Other workflows cover Luma community events, FC 27 Evolutions, and WEBTOON reading discovery. Gaming workflows cover GTA VI collectibles, vehicles, missable content, completion tracking, radio songs, mission hints, garage comparisons and Map Genie locations. Other skills plan Steam achievements, track RDR2 completion, compare horses, analyze chess openings, suggest board games, research Dota 2 drafts, check flight delays and find restaurants in Japan. New workflows cover Fortnite islands, Pokémon GO events, Pokémon teams, Magic card legality, VALORANT teams, salary benchmarks, flight price calendars, F1 strategy, camera and lens comparisons, and meme origins. No MCP setup required. Also ships Claude Code, Codex, and Cursor plugin packages. |
| OpenClaw | [`crawlora-openclaw-skill`](https://github.com/Crawlora-org/crawlora-openclaw-skill) | Version `1.3.2`. ClawHub MCP skill plus a native tool plugin for the [OpenClaw](https://github.com/openclaw/openclaw) personal AI agent. |
| Zapier | [`zapier-crawlora`](https://github.com/Crawlora-org/zapier-crawlora) | Zapier integration with Get Page Content, Web Search, and Find Website Contacts actions for no-code Zaps. |
| n8n | [`n8n-nodes-crawlora`](https://github.com/Crawlora-org/n8n-nodes-crawlora) | Version `0.10.0`. n8n community node exposing 266 curated operations across 26 resources, generated from the OpenAPI spec and usable as a tool in the n8n AI Agent. |
| Make | [`make-app-crawlora`](https://github.com/Crawlora-org/make-app-crawlora) | Custom app definition for Make — Get Page Content, Web Search, and Find Website Contacts modules plus a universal "Make an API Call" module. |

The **Agent Skills** are standalone-REST recipes — an umbrella `crawlora` catalog
skill plus 231 focused skills, including `local-competitive-landscape`, `earnings-event-research`, `used-car-market-comparison`,
`software-vendor-shortlisting`, `restaurant-menu-benchmarking`,
`retail-assortment-gap-analysis`, `short-term-rental-market-research`, `google-maps-research`,
`local-business-prospecting`, `influencer-discovery`, `modrinth-research`,
`lichess-game-research`, `spothero-parking-research`,
`journalist-media-research`, `tiktok-ad-research`, `competitor-intelligence`,
`techstack-prospecting`, `customer-feedback-analysis`, `google-trends-research`,
`sec-filings-research`, `supplier-sourcing-research`, `podcast-guest-research`,
`startup-acquisition-research`, `housing-market-research`,
`app-market-opportunity-research`, `chrome-extension-research`,
`steam-market-opportunity-research`, `crowdfunding-campaign-research`,
`event-venue-research`, `hiring-demand-analysis`, `wattpad-story-research`,
`itchio-game-jam-research`, and `itchio-indie-game-research`. Install one (or all) into
any agent with the `skills` CLI, then set your API key:

```sh
npx skills add github.com/Crawlora-org/crawlora-skills --skill youtube-research
export CRAWLORA_API_KEY=...
```

Or add the repo as a Claude Code plugin marketplace:
`/plugin marketplace add Crawlora-org/crawlora-skills`.

The separate **OpenClaw integration** offers a hosted MCP connection and a native
tool plugin. The Agent Skills above are standalone REST packages and are also
distributed through ClawHub. See each repository README for setup.

The **Zapier**, **n8n**, and **Make** integrations wrap the same public API as
no-code actions — get page content, web search, and find website contacts — using
`x-api-key` authentication. The n8n node also exposes a curated endpoint set as
resources and operations and is usable as a tool in the n8n AI Agent. See each
repository for the integration definition and setup.

## API Coverage

Crawlora focuses on public, credential-free data sources and stable normalized
responses. Current endpoint families include:

- Search and SERP data from Google, Bing, Brave, Google Trends, Google Finance,
  Yahoo Finance, and CoinGecko
- Prediction-market data from Polymarket, Kalshi, and Metaculus
- Marketplace and product data from Amazon, eBay, Walmart, App Store, Google
  Play, Chrome Web Store, Product Hunt, Capterra, Etsy, Airbnb, Zillow, and TripAdvisor
- Social, media, and entertainment data from YouTube, TikTok, Instagram, Threads, Reddit,
  Spotify, Apple Podcasts, JustWatch, LinkedIn, IMDb, Rotten Tomatoes,
  Metacritic, AniList, Discogs, Letterboxd, TMDB, Goodreads, and Box Office Mojo
- Reviews, business, datasets, and geodata from Trustpilot, Yelp, SimilarWeb,
  Numbeo, Crunchbase, Geocoding, Google Maps, Chrome extension intelligence,
  journalist discovery, Box Office Mojo theatrical records, and startup revenue history

## Maintenance Model

The SDKs are generated from Crawlora's public API contract and include small
hand-written wrappers for authentication, base URL override, request execution,
and grouped endpoint access. Public endpoint changes are reflected in the API
docs and regenerated SDK contracts. SDK releases use final version tags plus a
moving `latest` tag; the TypeScript SDK is also published to GitHub Packages.
