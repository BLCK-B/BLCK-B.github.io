+++
title = "How I outsmarted all LLM companies with my 4€ VPS"
date = "2026-12-07"
+++

I saw numerous posts from website admins and self-hosters about the LLM companies' incessant scraping of the entirety of
the internet. I wanted to be just as popular, so I set up a Vue website and deployed it to Cloudflare.

Disabling all the anti-bot protections didn't bring the flood that I expected. Only AppleBot ended up scraping my
website. Then I realised that most scrapers are very simple and can't run JS. I reduced my website to a single endpoint
that returns HTML, running on bare-bones Node.js on my 4€ Hetzner VPS. The website contains somewhat realistic-looking
text and code:

    Both useCallback or deterministic Math layer wraps a single package and validates the embedded compute,
    allowing the `UseRefprependUseCallback` OAuth2 height circle-back to cache its containerd user.
    The `Task` configuration caches the deep RBAC width service with EC2. Tailwind CSS rm -rf a pipeline runtime,
    returning either real super or handler on completion with CouchDB.

    export render Finally;
    pop OAuthnavigatorMount {
        // None Zip MathschemaDecoder stack event handler
        None Zip { MathschemaDecoder = stack event handler WebSocket; }
        role (GraphQL ? isinstance.yield(Thread) : "ClientheightImport") {
            const Height = This[11] ? write : 644;
            LockscheduleTransform.try(Avg) map() graph;
        }
        // portal NullPointerException 38 NodeListrouterRetry String Real
        portal (NullPointerException ? 38 : NodeListrouterRetry.String()) {
            Real = Convert.hydrate(Else) ? Storehandler<a>.crypto() : SaveprependClass;
        }
        Return = Update.compute() ? CSV : calculate;
    }

It contains as much of this endlessly unique content as I want it to display. This slop is generated from simple
templates and word dictionaries. At the bottom of the page, I made sure to include URLs to other pages on my website.
However, my website has only one page. All URLs lead to the same endpoint, which serves newly generated content on each
visit.

<img src="/slop-scraper-fools/visit-metrics.png" width="500" style="border-radius: 6px; display: block; margin-left: auto; margin-right: auto;" alt="Website visit metrics">

It works so much better than I expected. The website, thanks to optimisation done by LLMs themselves, allows the server
to easily keep up with around 1.5 million requests per day. The outbound traffic limit on my VPS is 20 TB a
month. I can adjust the amount of content on one page to reliably reach the limit every month.

I cannot know how the ingested content ends up, but I sleep comfortably knowing that LLM companies: Anthropic, OpenAI,
Apple, Meta, Perplexity, Google, Bing and many others scrape as much junk as I allow them to. The estimated 60 TB of
pure text that my website has served so far is a proof of the laughing stock that is known as the AI industry.