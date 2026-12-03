# About this crawler / O tomto crawleru

**User-Agent:** `AcademicResearch-COMPONNetworkAnalysis/2.0`
**Contact / Kontakt:** 498079@mail.muni.cz
**Opt-out:** robots.txt or e-mail (see [below](#how-to-opt-out)) / robots.txt nebo e-mail ([níže](#chcete-z-dat-vypadnout))

*(Česká verze níže.)*

## What is this?

You are probably reading this because you saw our crawler in your web server
logs. It is a **non-commercial academic research crawler**, run by a
researcher affiliated with Masaryk University, Brno. It collects **publicly
available web pages** of organisations active in Czech climate and energy
policy, to study how these organisations work together: who mentions,
partners with, or links to whom, and how that changes over time.

The organisations are the members of the Czech climate-policy network
studied in the COMPON survey (Comparing Climate Change Policy Networks):
about **119 organisations from every sector**: ministries and other public
bodies, regions and municipalities, political parties, companies and
business associations, trade unions, universities and research institutes,
and NGOs. This repository started as a master's thesis about environmental
NGOs, which is why its name says "NGO"; the crawler itself covers the whole
network.

## The project, in phases

| phase | when | what the crawler did |
|---|---|---|
| Wave 1 | Nov 2025 – Jan 2026 | Full crawl of 19 environmental NGOs for a master's thesis that tested LLM-based extraction of collaboration networks against the COMPON survey. |
| Wave 2 | 2026 | Full crawl of all ~119 organisations, for peer-reviewed papers that build on the thesis. Finished. |
| Monitoring | since Oct 2026, ongoing | Slow **weekly** check of each site for **new** pages only, so that the network can be followed over time (for example during an energy crisis) with week-level dating. |

If you saw us in an earlier phase: same project, same operator.

## How gentle is it?

The crawler is slow on purpose. In the current monitoring phase:

- **Once a week per site.** A round reads your sitemap and RSS/Atom feeds and
  re-checks about 20 listing pages (homepage, news, press releases). Only pages
  we have not seen before are then fetched.
- **At least 20 seconds between requests** to the same site, with random
  extra spacing; never parallel requests to one site.
- **At most 300 requests per site per round**; what is left waits for the
  next round.
- **Night hours only**: rounds start between 00:00 and 06:00 Prague time.
- **Older archive pages (temporary backfill, from Dec 2026).** An earlier
  limit stopped the crawl from reaching older pages of some news archives.
  These are being fetched once, at the same pace (20 s apart, at most 300
  requests per site per night, night hours only), and only when no weekly
  round is waiting.
- **We stop when refused.** If a site answers 401, 403 or 429 to ten requests
  in a row and its homepage is refused too, the crawler stops crawling that
  organisation completely and does not try again automatically. A person
  reviews it, and we would rather ask than retry.

## What we collect and what we don't

- Public HTML pages only, reached from your homepage, sitemap and feeds. We
  keep page snapshots for text analysis and the link structure for network
  analysis. Unchanged pages are not stored again.
- Links to PDFs and other documents are **recorded, but the files are not
  downloaded**.
- We **respect robots.txt** (including `Crawl-delay`) and identify ourselves
  in every request: this User-Agent and a `From:` e-mail header. The same
  applies when a site needs a real browser to render: it sends the same
  User-Agent and header.
- We do not log in anywhere, do not submit forms, and do not collect anything
  behind authentication. Shops, carts, account and admin areas are excluded.
  No personal data is targeted; content is analysed at the level of
  organisations.

## How to opt out

- Add this to your robots.txt (honoured automatically, at the next request):

  ```
  User-agent: AcademicResearch-COMPONNetworkAnalysis
  Disallow: /
  ```

- Or e-mail **498079@mail.muni.cz**. We will exclude your domain and, on
  request, delete the snapshots we collected from your site.
- If our crawler causes you any trouble, or you would like it slower or at
  other hours, write to the same address. We reply.

## Data use

Collected data are used for academic research only. Published outputs
contain aggregated network analyses and short quotations where needed, not
republication of your content. Code and replication materials for the
published work are in this repository.

---

## Česky

### Co to je?

Tento crawler je **nekomerční akademický výzkumný nástroj**, který provozuje
výzkumník spojený s Masarykovou univerzitou v Brně. Sbírá **veřejně dostupné
webové stránky** organizací působících v české klimatické a energetické
politice a zkoumá, jak spolu tyto organizace spolupracují a jak se to
v čase mění.

Jde o celou síť organizací ze šetření COMPON, **asi 119 organizací ze všech
sektorů**: ministerstva a další veřejné instituce, kraje a obce, politické
strany, firmy a podnikatelská sdružení, odbory, univerzity a výzkumné ústavy
i nevládní organizace. Repozitář vznikl k diplomové práci o ekologických
NNO, odtud „NGO“ v názvu; crawler ale pokrývá celou síť.

**Fáze:** vlna 1 (11/2025 – 1/2026, 19 ekologických NNO, diplomová práce),
vlna 2 (2026, všech ~119 organizací, navazující odborné články, dokončena),
od října 2026 průběžné **týdenní sledování** nových stránek.

### Jak šetrně?

- **Jednou týdně na web**: sitemap, RSS/Atom a asi 20 přehledových stránek
  (úvod, aktuality, tiskové zprávy); stahujeme jen stránky, které ještě nemáme.
- **Nejméně 20 sekund mezi požadavky** na tentýž web, nikdy souběžně.
- **Nejvýše 300 požadavků na web za kolo**, jen v noci (začátek mezi
  0:00 a 6:00).
- **Starší archivní stránky** (dočasně, od prosince 2026): jednorázově
  doplňujeme starší stránky některých archivů zpráv, stejným tempem a jen
  v noci, kdy nečeká žádné týdenní kolo.
- **Při odmítnutí přestaneme.** Když web odpoví 401, 403 nebo 429 na deset
  požadavků za sebou a odmítne i úvodní stránku, crawler danou organizaci
  úplně přestane procházet a sám to znovu nezkouší.

Respektujeme robots.txt včetně `Crawl-delay`, v každém požadavku se
představujeme (User-Agent výše a hlavička `From:`), nestahujeme dokumenty
(PDF pouze evidujeme), nesbíráme nic za přihlášením a vynecháváme e-shopy,
košíky a administraci.

### Chcete z dat vypadnout?

Přidejte do robots.txt:

```
User-agent: AcademicResearch-COMPONNetworkAnalysis
Disallow: /
```

(respektujeme automaticky), nebo napište na **498079@mail.muni.cz**: vaši
doménu vyřadíme a stažené snímky na požádání smažeme. Na stejnou adresu
pište, pokud vám crawler působí potíže nebo ho chcete pomalejší či v jinou
dobu.
