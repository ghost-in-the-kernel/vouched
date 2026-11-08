# Automated site review: `www.vouched.id`

252 pages of `https://www.vouched.id`, read on 2026-11-08 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (9)

Each of these links answered an error or did not answer. A person is to look at every one, whatever the site means by it: nothing here is cleared by a rule. A link leaves this list only when the team lists it, with the status it answers, in the suite's expected-links block.

- `/kya-interest?hsLang=en` answered 404; linked from /ai-agents; broken (SITE-02)
- `/know-your-agent-2?hsLang=en` answered 404; linked from /ai-agents, /company/awards, /product/kya-os-server-know-your-agent; broken (SITE-02)
- `/news/tag/vouched-news/` answered 404; linked from /learn/news/vouched-helps-healthcare-providers-rapidly-improve-digital-offerings; broken (SITE-02)
- `/news/tag/identity-verification/` answered 404; linked from /learn/blog/news/4-ways-to-prevent-medical-identity-theft, /learn/news/enhanced-ssn-boosts-revenue-security; broken (SITE-02)
- `https://www.businesswire.com/news/home/20220420005041/en` no answer in time, asked twice; linked from /for/reset-a-password, /solutions/health-systems/epic, /for/recover-an-account, /solutions/health-systems/help-desk, /solutions/health-systems/patient-access and 1 more; broken (SITE-33)
- `https://identitymanagementinstitute.org/biometric-authentication-benefits-and-risks/` answered 520, asked twice; linked from /learn/blog/conclusion-biometric-authentication; broken (SITE-33)
- `https://www.businesswire.com/news/home/20250320722273/en/Vouched-Named-Best-Identity-Verification-Solution-in-2025-FinTech-Breakthrough-Awards-Program` no answer in time, asked twice; linked from /, /know-your-agent, /company/awards; broken (SITE-33)
- `https://www.businesswire.com/` no answer in time, asked twice; linked from /learn/news/vouched-the-ai-experts-on-identity-verification-won-seattles-startup-of-the-year-from-hackernoon-and-asked-chatgpt-to-generate-this-self-deprecating-news-release, /learn/vouched-now-available-for-epiccare-link, /learn/securing-ai-agents-vouched-s-new-know-your-agent-solution; broken (SITE-33)
- `https://www.businesswire.com/news/home/20220710005013/en` no answer in time, asked twice; linked from /solutions/industries/ecommerce; broken (SITE-33)

**6 major, 9 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 37 checks, 36 ran on this crawl; 1 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (10 of 10 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose

Markup, accessibility and search (12 of 12 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice

Loading and speed (5 of 6 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail
- Pages that did not finish loading: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## major SITE-20 15 scripts, style sheets and data requests on 15 pages failed to load

**Why it matters.** A script or style sheet that does not load leaves part of the page unstyled or not working: a menu that does not open, a button that does nothing, a list that never fills. Visitors see it; nothing tells the site's owner.

**Likely fix.** Point each at a file that exists \(a path changed in a release is the usual cause\), or remove the reference.

<details>
<summary>15 pages</summary>

- `/ai-agents` 1 request: player.vimeo.com/cdn-cgi/challenge-platform/scripts/precursor/main.js \(csp\)
- `/product/kya-os-server-know-your-agent?hsLang=en` 1 request: player.vimeo.com/cdn-cgi/challenge-platform/scripts/precursor/main.js \(csp\)
- `/learn/blog/know-your-agent-technology` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/it-tech-pulse-exclusive-interview-with-rosalyn-curato-chief-innovation-officer-and-gm-of-agentic-security-at-vouched` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/blog/the-buyers-guide-5-essential-features-every-healthcare-identity-verification-solution-needs` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/blog/hipaa-compliance-full-form` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/best-of-2025-real-life-ai-agents-are-at-work-in-these-fields` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/blog/ai-agent-identity-verification` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/blog/ai-powered-facial-recognition-software` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/casestudies/bhg` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/you-can-now-add-your-us-passport-to-your-apple-wallet.-heres-what-that-means-for-travel` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/author/siliconangle` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/news/vouched-appoints-identity-verification-industry-veteran-david-otoole-as-vice-president-of-revenue-growth-and-customer-success` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/blog/facial-recognition-authentication-guide` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)
- `/learn/tag/verification` 1 request: dashboard.searchatlas.com/scripts/dynamic\_optimization.js \(ERR\_BLOCKED\_BY\_ORB\)

</details>

## major SITE-33 5 links to other sites lead nowhere: the pages are gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>5 pages</summary>

- `https://www.businesswire.com/news/home/20220420005041/en` no answer in time, asked twice; linked from /for/reset-a-password, /solutions/health-systems/epic, /for/recover-an-account, /solutions/health-systems/help-desk, /solutions/health-systems/patient-access and 1 more
- `https://identitymanagementinstitute.org/biometric-authentication-benefits-and-risks/` answered 520, asked twice; linked from /learn/blog/conclusion-biometric-authentication
- `https://www.businesswire.com/news/home/20250320722273/en/Vouched-Named-Best-Identity-Verification-Solution-in-2025-FinTech-Breakthrough-Awards-Program` no answer in time, asked twice; linked from /, /know-your-agent, /company/awards
- `https://www.businesswire.com/` no answer in time, asked twice; linked from /learn/news/vouched-the-ai-experts-on-identity-verification-won-seattles-startup-of-the-year-from-hackernoon-and-asked-chatgpt-to-generate-this-self-deprecating-news-release, /learn/vouched-now-available-for-epiccare-link, /learn/securing-ai-agents-vouched-s-new-know-your-agent-solution
- `https://www.businesswire.com/news/home/20220710005013/en` no answer in time, asked twice; linked from /solutions/industries/ecommerce

</details>

## major SITE-12 5 pages tell search engines the real page is somewhere it is not

**Why it matters.** A canonical link tells Google which address is the real page; one naming an error, a redirect or another site can drop the page from search results altogether.

**Likely fix.** Point each page's canonical link at its own final address \(or at the page it truly copies\).

<details open>
<summary>5 pages</summary>

- `/learn/news/vouched-unveils-ai-driven-identity-verificati-ing-security-to-boost-sales?hsLang=en` canonical names another site: `https://www.prnewswire.com/news-releases/vouched-unveils-ai-driven-identity-verification-solution-for-automotive-sector-accelerating-onboarding-and-fortifying-security-to-boost-sales-301980984.html?tc=eml_cleartime`
- `/learn/news/vouched-the-ai-experts-on-identity-verification-won-seattles-startup-of-the-year-from-hackernoon-and-asked-chatgpt-to-generate-this-self-deprecating-news-release` canonical names another site: `https://www.businesswire.com/news/home/20240212855690/en/Vouched-the-AI-Experts-on-Identity-Verification-Won-Seattle%E2%80%99s-Startup-of-the-Year-from-Hackernoon-and-Asked-ChatGPT-to-Generate-this-Self-Deprecating-News-Release`
- `/learn/news/ceo-of-vouched-speaks-on-community-bank-opportunities-and-fintech-partnerships` canonical names another site: `https://www.bankingexchange.com/news-feed/item/10063-ceo-of-vouched-speaks-on-community-bank-opportunities-and-fintech-partnerships`
- `/learn/news/vouched-wins-2023-ai-breakthrough-award-for-best-overall-biometrics-solution?hsLang=en` canonical names another site: `https://www.prnewswire.com/news-releases/vouched-wins-2023-ai-breakthrough-award-for-best-overall-biometrics-solution-301855831.html`
- `/learn/news/vouched-appoints-identity-verification-industry-veteran-david-otoole-as-vice-president-of-revenue-growth-and-customer-success` canonical names another site: `https://www.prnewswire.com/news-releases/vouched-appoints-identity-verification-industry-veteran-david-otoole-as-vice-president-of-revenue-growth-and-customer-success-301956416.html`

</details>

## major SITE-02 4 broken links: the site links to addresses that answer an error

**Why it matters.** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix.** Point each link at a page that exists, or bring the page back \(or redirect its old address to where it went\).

<details open>
<summary>4 pages</summary>

- `/kya-interest?hsLang=en` answered 404; linked from /ai-agents
- `/know-your-agent-2?hsLang=en` answered 404; linked from /ai-agents, /company/awards, /product/kya-os-server-know-your-agent
- `/news/tag/vouched-news/` answered 404; linked from /learn/news/vouched-helps-healthcare-providers-rapidly-improve-digital-offerings
- `/news/tag/identity-verification/` answered 404; linked from /learn/blog/news/4-ways-to-prevent-medical-identity-theft, /learn/news/enhanced-ssn-boosts-revenue-security

</details>

## major SITE-21 The site's own scripts throw 8 errors on 4 pages

**Why it matters.** An error nothing catches stops the script that threw it: whatever it was doing \(a form's checks, a cart, tracking\) is left undone. Visitors never report it; it is seen only in the browser's console.

**Likely fix.** Open the page with the browser's developer tools, read the console, and fix each error at the line it names.

<details open>
<summary>4 pages</summary>

- `/learn/podcast/peter-horadan-ceo-of-vouched-on-digital-identity-ai-agents-and-building-billion-dollar-platforms` 2 errors: A network error occurred. and 1 more
- `/learn/podcast/why-ai-agents-need-their-own-identity` 2 errors: A network error occurred. and 1 more
- `/learn/podcast/ai-agents-identity-the-future-of-saas` 2 errors: A network error occurred. and 1 more
- `/learn/podcast/know-your-agent-solving-identity-for-ai-agents` 2 errors: A network error occurred. and 1 more

</details>

## major SITE-07 6 links and buttons on 3 pages have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does; accessibility law \(the ADA, the European Accessibility Act\) counts it, and so do automated accessibility audits.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>3 pages</summary>

- `/learn/podcast/why-ai-agents-need-their-own-identity` 2 links and buttons: \`\<a `` href="https://open.spotify.com/episode/5pi81bNtRi2AYQhov…` `` and 1 more
- `/learn/podcast/ai-agents-identity-the-future-of-saas` 2 links and buttons: \`\<a `` href="https://open.spotify.com/episode/5pi81bNtRi2AYQhov…` `` and 1 more
- `/dtc-healthcare?hsLang=en` 2 links and buttons: \`\<a href="\#tab1"\>\`, \`\<a href="\#tab2"\>\`

</details>

## minor SITE-03 59 of the site's own links redirect before they arrive

**Why it matters.** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix.** Link to each page's final address \(with or without its trailing slash, as the server serves it\).

<details>
<summary>59 pages</summary>

- `/company/securityandprivacy` 301 to /company/security-and-privacy
- `/idv-for-humans` 301 to /identity-verification
- `/product/data-verification` 301 to /identity-verification/data-verification
- `/medical-identity-verification-solutions` 301 to /solutions/industries/healthcare/telemedicine
- `/for` 301 to /
- `/company/jointheteam?hsLang=en` 301 to /company/careers
- `/industries/healthcare-identity-verification-solutions?hsLang=en` 301 to /solutions/health-systems
- `/solutions?hsLang=en` 301 to /
- `/kya-get-started?hsLang=en` 301 to /get-started
- `/product/fraud-detection` 301 to /identity-verification/fraud-detection
- `/solutions` 301 to /
- `/company/contactus` 301 to /get-started
- `/kya-pricing?hsLang=en` 302 to /know-your-agent
- `/hhs-epic?hsLang=en` 301 to /solutions/health-systems/epic
- `/identityverificationpricing` 301 to /pricing
- `/for?hsLang=en` 301 to /
- `/identityverificationpricing?hsLang=en` 301 to /pricing
- `/product/visual-identity-verification` 301 to /identity-verification/visual-identity-verification
- `/industries/bankingandkyc?hsLang=en` 301 to /solutions/industries/financialservices/banking
- `/industries/bankingandkyc` 301 to /solutions/industries/financialservices/banking
- `/industries/realestate` 301 to /solutions/industries/realestate
- `/industries/creditcardsandkyc?hsLang=en` 301 to /solutions/industries/financialservices/creditcards
- `/industries/creditcardsandkyc` 301 to /solutions/industries/financialservices/creditcards
- `/industries/onlinegamblingandgaming?hsLang=en` 301 to /solutions/industries/gaming
- `/industries/onlinegamblingandgaming` 301 to /solutions/industries/gaming
- `/industries/telehealth?hsLang=en` 301, 301 to /solutions/industries/healthcare/telemedicine
- `/industries/telehealth` 301, 301 to /solutions/industries/healthcare/telemedicine
- `/industries/automotive?hsLang=en` 301 to /solutions/industries/automotive
- `/industries/hospitality` 301 to /solutions/industries/hospitality
- `/industries/cryptocurrency?hsLang=en` 301 to /solutions/industries/financialservices/cryptocurrency
- `/industries/cryptocurrency` 301 to /solutions/industries/financialservices/cryptocurrency
- `/industries/gigeconomy?hsLang=en` 301 to /solutions/industries/gigeconomy
- `/industries/gigeconomy` 301 to /solutions/industries/gigeconomy
- `/industries/lendingandkyc?hsLang=en` 301 to /solutions/industries/financialservices/lending
- `/webinars` 301 to /learn/webinars
- `/identityverificationsolutions?hsLang=en` 301 to /
- `/identityverificationsolutions` 301 to /
- `/industries/lendingandkyc` 301 to /solutions/industries/financialservices/lending
- `/industries/hospitality?hsLang=en` 301 to /solutions/industries/hospitality
- `/webinars?hsLang=en` 301 to /learn/webinars
- `/podcast` 301 to /learn/podcast
- `/customers` 301 to /learn/case-studies
- `/industries/realestate?hsLang=en` 301 to /solutions/industries/realestate
- `/industries/automotive` 301 to /solutions/industries/automotive
- `/cs/c/?cta_guid=009c9fd9-b3ca-4d1d-a77a-a2258da79e7a&signature=secret-removed&portal_id=5810427&pageId=190202209864&placement_guid=4f868eac-3dce-47f8-83db-550c6a647b43&click=c7bcdf4e-b7c9-4439-9f43-62555334580b&redirect_url=APefjpFywsGAiVgb04scncHxw1n4jt6tFNhPmzjNKvqYVKGomUz4aLsQ_bUrDW9Ubi9CaUkdAopj`… 301 to /get-started
- `/podcast?hsLang=en` 301 to /learn/podcast
- `/kya-interest-0?hsLang=en` 301, 301 to /get-started
- `/get-started-old?hsLang=en` 301 to /get-started
- `/product/mcp-i-server-know-your-agent` 301 to /product/kya-os-server-know-your-agent
- `/customers/casestudies/riders-share` 301 to /learn/casestudies/riders-share
- `/product/anti-money-laundering` 301 to /identity-verification/anti-money-laundering
- `/learn/blog/decentralized-identity-management` 301 to /learn/blog/what-is-decentralized-identity-management
- `/news/tag/fraud-prevention/` 301 to /learn/blog
- `/news/tag/ssn-verification/` 301 to /learn/blog
- `/learn/securing-ai-agents-voucheds-new-know-your-agent-solution` 301 to /learn/securing-ai-agents-vouched-s-new-know-your-agent-solution
- `/learn/blog/your-agent-has-a-token.-can-it-prove-why` 301 to /learn/blog/your-agent-has-a-token-can-it-prove-why
- `/customers/casestudies/healthcare` 301 to /learn/casestudies/healthcare
- `/podcast/know-your-agent-solving-identity-for-ai-agents` 301 to /learn/podcast/know-your-agent-solving-identity-for-ai-agents
- `/product/white-labeling` 301 to /identity-verification/white-labeling

</details>

## minor SITE-17 37 pages share one

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details>
<summary>37 pages</summary>

- `/learn/blog?hsLang=en` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/blog/author/vouched-team` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/blog/page/1` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/blog/author/vouched-team/page/1` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/blog` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/webinars` shares \`Join Vouched webinars to learn the latest in identity ver...\`
- `/learn/webinars/author/vouched-team` shares \`Join Vouched webinars to learn the latest in identity ver...\`
- `/learn/webinars?hsLang=en` shares \`Join Vouched webinars to learn the latest in identity ver...\`
- `/learn/casestudies/orientalbank?hsLang=en` shares \`See how our customers leverage Vouched's ID verification...\`
- `/learn/casestudies/bhg` shares \`See how our customers leverage Vouched's ID verification...\`
- `/learn?type=News&hsLang=en` shares \`Stay updated with the latest news from Vouched.id, a lead...\`
- `/learn` shares \`Stay updated with the latest news from Vouched.id, a lead...\`
- `/learn/author/health-info-security` shares \`Stay updated with the latest news from Vouched.id, a lead...\`
- `/learn/author/wall-street-blockchain-alliance` shares \`Stay updated with the latest news from Vouched.id, a lead...\`
- `/learn/page/1` shares \`Stay updated with the latest news from Vouched.id, a lead...\`
- `/learn/author/siliconangle` shares \`Stay updated with the latest news from Vouched.id, a lead...\`
- `/learn/rogue-openai-agent-hacks-australian-medicare-site` shares \`Google's new selfie video feature offers biometric accoun...\`
- `/learn/googles-fix-for-account-recovery-will-cost-you-your-face` shares \`Google's new selfie video feature offers biometric accoun...\`
- `/learn/why-your-ai-agent-needs-its-own-identity` shares \`Google's new selfie video feature offers biometric accoun...\`
- `/learn/podcast?hsLang=en` shares \`Explore Verified Care, Vouched’s podcast series, along wi...\`
- `/learn/podcast/author/vouched-team` shares \`Explore Verified Care, Vouched’s podcast series, along wi...\`
- `/learn/podcast/author/software-leaders-uncensored` shares \`Explore Verified Care, Vouched’s podcast series, along wi...\`
- `/learn/podcast/page/1` shares \`Explore Verified Care, Vouched’s podcast series, along wi...\`
- `/learn/podcast/author/vouched-team/page/1` shares \`Explore Verified Care, Vouched’s podcast series, along wi...\`
- `/learn/podcast` shares \`Explore Verified Care, Vouched’s podcast series, along wi...\`
- `/learn/podcast/why-ai-agents-need-their-own-identity` shares \`The identity infrastructure decision most buyers are gett...\`
- `/learn/podcast/ai-agents-identity-the-future-of-saas` shares \`The identity infrastructure decision most buyers are gett...\`
- `/learn/webinars/next-gen-identity-verification-for-banks-physical-digital-and-intelligent-agent-onboarding-with-built-in-compliance` shares \`Learn how banks use Vouched’s identity verification to sp...\`
- `/learn/webinars/agentic-commerce-is-here-what-merchants-need-to-know-now` shares \`Learn how banks use Vouched’s identity verification to sp...\`
- `/learn/blog/page/2` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/blog/author/vouched-team/page/2` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/blog/page/3` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/blog/author/vouched-team/page/3` shares \`Explore the Vouched blog for insightful articles on digit...\`
- `/learn/podcast/page/2` shares \`Explore Verified Care, Vouched’s podcast series, along wi...\`
- `/learn/podcast/author/vouched-team/page/2` shares \`Explore Verified Care, Vouched’s podcast series, along wi...\`
- `/learn/vouched-now-available-for-epiccare-link` shares \`As AI agents increasingly act on behalf of individuals an...\`
- `/learn/it-tech-pulse-exclusive-interview-with-rosalyn-curato-chief-innovation-officer-and-gm-of-agentic-security-at-vouched` shares \`As AI agents increasingly act on behalf of individuals an...\`

</details>

## minor SITE-28 The sitemap lists 5 addresses that are broken or moved

**Why it matters.** A sitemap tells search engines every page to index, and how fresh each is; without one they find pages only by following links, and one listing wrong addresses spends their visits on errors.

**Likely fix.** Publish /sitemap.xml listing each page's final address \(most site builders and CMSs have a setting or plugin for it\), and name it in robots.txt \(Sitemap: ...\).

<details open>
<summary>5 pages</summary>

- `/sitemap.xml` /industries/lendingandkyc redirects
- `/sitemap.xml` /industries/telehealth redirects
- `/sitemap.xml` /industries/onlinegamblingandgaming redirects
- `/sitemap.xml` /industries/realestate redirects
- `/sitemap.xml` /medical-identity-verification-solutions redirects

</details>

## minor SITE-13 7 images on 4 pages have no alt text

**Why it matters.** A screen reader reads the file name instead, or nothing; search engines lose the words that say what the image shows.

**Likely fix.** Add alt="what the image shows"; for an image that is decoration only, alt="".

<details open>
<summary>4 pages</summary>

- `/learn/vouched-secures-17m-series-a-for-ai-identity-verification` 1 image: \`\<img `` src="https://www.vouched.id/hs-fs/hubfs/Screenshot%20b…` ``
- `/learn/vouched-secures-17m-series-a-to-enhance-digital-identity-solutions` 1 image: \`\<img `` src="https://therealpreneur.com/wp-content/uploads/202…` ``
- `/learn/blog/know-your-agent-extending-kyc-principles-to-ai-agents` 4 images: \`\<img `` src="https://www.vouched.id/hs-fs/hubfs/undefined-Oct-…` `` and 3 more
- `/learn/google-dodges-one-antitrust-bullet-anthropic-keeps-the-ai-boom-going-ai-winners-and-losers` 1 image: \`\<img `` src="https://d15shllkswkct0.cloudfront.net/wp-content/…` ``

</details>

## minor SITE-16 26 links on 3 pages point to a part of the page that is not there

**Why it matters.** A visitor clicks and nothing happens: the link names a \#part no element on the page has.

**Likely fix.** Give the part it means the id the link names, or point the link at the right one.

<details open>
<summary>3 pages</summary>

- `/company/legal/privacy-statement?hsLang=en` 8 links: \`\<a href="\#information-we-collect"\>\`, \`\<a href="\#Categories-of-Personal-Information"\>\`, \`\<a href="\#how-we-share-your-information"\>\`, \`\<a href="\#International-Data-Transfers"\>\`, \`\<a href="\#Data-Retention"\>\` and 3 more
- `/legal/declaration-confidentialite-utilisateurs-finaux-vouched?hsLang=en` 10 links: \`\<a href="\#nos-pratiques-en-matiere-de-donnes"\>\`, \`\<a href="\#categories-de-renseignment-personnels"\>\`, \`\<a href="\#comment-nous-communiquons"\>\`, \`\<a href="\#securite"\>\`, \`\<a href="\#nos-fondements-juridiques"\>\` and 5 more
- `/company/legal/end-user-privacy-statement?hsLang=en` 8 links: \`\<a href="\#information-we-collect"\>\`, \`\<a href="\#categories-of-personal-information"\>\`, \`\<a href="\#how-we-disclose-the-information-we-collect"\>\`, \`\<a href="\#security"\>\`, \`\<a href="\#our-lawful-bases-for-processing"\>\` and 3 more

</details>

## minor SITE-18 3 addresses go through a chain of redirects

**Why it matters.** Each redirect is another round trip before the page starts to load, and search engines may give up on a long chain.

**Likely fix.** Redirect each old address straight to the final one, and link to the final address.

<details open>
<summary>3 pages</summary>

- `/solutions/industries/healthcare/telemedicine?hsLang=en` /industries/telehealth → /medical-identity-verification-solutions → /solutions/industries/healthcare/telemedicine \(301, 301\)
- `/solutions/industries/healthcare/telemedicine` /industries/telehealth → /medical-identity-verification-solutions → /solutions/industries/healthcare/telemedicine \(301, 301\)
- `/get-started?hsLang=en` /kya-interest-0 → /kya-get-started → /get-started \(301, 301\)

</details>

## minor SITE-24 2 security headers no page sends

**Why it matters.** Each header closes a door attackers use \(a downgrade to http, a script slipped in, the site framed in another to trick a click\). Security reviews and compliance checklists ask for them, and they cost a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Strict-Transport-Security.

<details open>
<summary>2 pages</summary>

- `/` no page of the site sends X-Frame-Options or frame-ancestors \(another site cannot frame it to trick a click\)
- `/` no page of the site sends X-Content-Type-Options: nosniff

</details>

## minor SITE-35 Requests to 1 host of other sites failed during the crawl, as seen from the crawler's machine and network

**Why it matters.** A script on the page asked another site's host for data \(a third party's logging, analytics or a widget\) and got an error or no answer. This was seen from the crawler's own machine and network only: an ad blocker, the region, DNS filtering or the crawler's own network can cause the same failure, and it may not fail for real visitors. The crawl cannot tell whether a page needs the answer. Where the crawl looked the name up from here, the line says so; "does not resolve" is stronger than "the requ…

**Likely fix.** If a name does not resolve, the host is probably gone: remove its snippet or tag from the site. Otherwise open the page from an ordinary browser and network; if the request works there, there is nothing to fix.

<details open>
<summary>1 page</summary>

- `/solutions/industries/ecommerce?hsLang=en` \`sa.searchatlas.com\`: 152 pages asked it for data and the request failed \(404\); the name resolves from here, so the request failed for another reason

</details>

## minor SITE-29 The site has no security.txt: someone who finds a hole has no way to report it

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 page</summary>

- `/.well-known/security.txt` answered 404

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
