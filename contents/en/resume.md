# Resume

Hi, I am Genji Fujimori.
I am a UX writer and technical writer at [Cybozu] in Tokyo, where I write for [Orito], a platform that securely connects a company's systems and builds AI into everyday work.
I write the words people see in the product, I build the help site that explains it, and I build the tools that help a small writing team do both in English and Japanese.

I moved from California to Japan in 2019 and started my career as a developer advocate for [Kintone].
That technical start still shapes how I write.
I read the code to check what the product really does, and I treat documentation like software.


## How I work

* **Check the words against the product.**
  Before I publish a guide, I confirm every step with the developers or in the code.
* **Treat documentation like software.**
  Reviews, tests, and automated checks catch a broken page before a reader does.
* **Automate the tedious parts.**
  When writers spend less time on manual work, they have more time for research, communication, and the writing itself.


## Experience


### UX writer and technical writer at Cybozu

October 2022 - present

I joined the team behind a new Cybozu product as its English UX writer.
Since then, my role has grown to cover UX writing, technical writing, and the tools behind both.
The product starts its limited release as [Orito] in December 2026.


#### Help documentation

* Built and now run the [Orito help site][orito-help], which grew from a few drafts to 40 pages in English and Japanese in its first year.
* Set up automatic deployment and a preview build for every pull request, and opened the site to the first beta customers in November 2025.
* Added the features that a documentation site needs: related guides on every page, status banners, a Markdown version of every English page for AI agents, and a redirect that sends browsers set to Japanese to the Japanese pages.
* Restructured the site for the internal release in August 2026, moved every page to its final path with redirects, and rebuilt the home page around feature cards.
* Wrote the English guides for identity provider integration, directory sync, and remote and private Model Context Protocol (MCP) servers, and checked every step with the developers who built each feature.
* Created the article templates that let product managers outline each article and writers draft it at the same pace.


#### UX writing

* Wrote UX copy for identity management and AI agent features, including password management, audit logs, identity provider integration, custom user attributes, AI chat, and remote and private MCP servers.
* Read the code and the developer documentation to write each error message for the exact situation that triggers it.
* Fixed UX copy keys directly in the codebase, which made the hand-off to developers faster and clearer.
* Set up the email template and mobile app UX writing workflows, and documented them so that any writer can use them.
* Applied the new Orito brand to all UX copy, the style guides, and the help site.
  I tested every change in advance to keep the pause in other writing work short.


#### Content systems and AI workflows

* Proposed and created the content style guide repository as the single home for the team's writing rules, glossary, and AI skills.
  Mobile developers and translators now set up their AI agents to use it.
* Built AI skills that keep Figma designs in sync with the product copy, and a fact-checker that compares each help article with the code before a human review.
* Improved the Phrase Strings sync scripts with plural key support, copy linters, and automatic flags for keys that a writer should check.
* Wrote the localization architecture document that explains how and why the products manage their copy in Phrase Strings.
* Ran the writing repositories like production code, with automated tests, pinned dependencies, and supply chain and license checks.
  Every pull request on the help site checks English and Japanese parity, redirects, and the build, so writers can safely merge their own changes.


#### Team

* Onboarded a teammate to Figma and GitHub, and explained the technical side of the help site and the UX copy work to them.
* Helped product managers set up their AI tools.
* Acted as the main contact between the developers and the writing team.


### Developer advocate at Cybozu

April 2019 - present

I joined Cybozu as a new graduate on the Global Developer Relations team for [Kintone], a low-code platform for building web databases.

* Created developer content for Kintone and worked with the Kintone USA office for five years.
* Translated Japanese technical documentation into English, including API documentation, JavaScript tutorials, and promotional materials.
* Hosted technical [workshops][talks], and sponsored and supported hackathon events.
* Moved the Kintone developer community from Zendesk to Discourse.
* Managed the English style guide, and improved team efficiency through automation and documentation.


## Skills

* **Writing:** UX copy, error messages, help documentation, setup guides, email templates, style guides, and glossaries
* **Localization:** English and Japanese content, translation review, and Phrase Strings
* **Docs as code:** Markdown, VitePress, Git, GitHub, GitHub Actions, markdownlint, and Prettier
* **AI workflows:** Claude Code, AI agent skills, AI fact-checking, and MCP servers
* **Development:** JavaScript, Node.js, zsh, React, and Vue.js
* **Design:** Figma
* **Languages:** English (native) and Japanese


## Education

* University of California, Santa Cruz: studied Information Management and Technology


## Connect

Want to talk about UX writing, documentation as code, or moving to Japan?
Find me on [GitHub][github].

* [About][about] - a shorter introduction
* [Talks][talks] - workshops and talks from my developer advocate work
* [Projects][projects] - personal projects on GitHub
* [Dev.to][devto] - English technical blog
* [Qiita][qiita] - Japanese technical blog

<!-- Links -->

[about]: ./about.md
[cybozu]: https://cybozu.co.jp/en/company/
[devto]: https://dev.to/ahandsel
[github]: https://github.com/ahandsel
[Kintone]: https://kintone.dev/
[orito]: https://www.orito.ai/en/
[orito-help]: https://help.orito.ai/
[projects]: ./projects.md
[qiita]: https://qiita.com/ahandsel
[talks]: ./talks.md
