---
id: 50
title: "Drupal's Exploited Patch Gap, Do Coding Agents Over-Edit?, the Hex Breach, Laravel 13.44, the 2026 Job Market"
description: "An AI-found Drupal bug was exploited within days of its patch, and the patch itself left sites open. The Hex package registry was breached through a single unsafe deserialisation, and a Microsoft study finds coding agents write bigger patches that are mostly tests, not bloat. Plus Laravel 13.44 gets ready for PHP 8.6, and a look at which engineering roles are growing in 2026."
published: true
tags: cybersecurity, aiagents, laravel, career
publishDate: "2026-11-30"
duration: 8:08
audioLink: https://weekly.madhusudhansubedi.com.np/embed/50
---

---

### **Drupal Installer Patch Left a Gap Attackers Are Already Exploiting**

An AI found the bug, a patch shipped, and attackers still got in. That's the short version of Drupal's last two weeks.

On November 18, Drupal fixed a critical flaw in its site installer that let an anonymous attacker reinstall a live site and take it over. The bug was found by Anthropic's automated open-source scanner. Within days it was exploited, and CISA added it to its known-exploited list on November 24. Then, on November 25, Drupal admitted the first patch didn't cover every site: sites in unusual or half-finished install states stayed open, and a second takeover flaw is also being exploited. The fixed versions are 11.4.14, 11.3.23 and 10.6.23, plus an update hook on production sites.

The lesson is speed. AI tools are finding bugs faster, and attackers are turning patches into exploits within a day.

If you run any CMS, block public access to the installer and treat patch day as day zero.

[Link](https://www.securityweek.com/drupal-installer-patch-left-a-gap-attackers-are-already-exploiting/)

---

### **How Much Do Coding Agents Over-Edit, and Why?**

Do AI coding agents write bloated code? A new Microsoft Research paper actually measured it, and the answer is more interesting than yes.

The researchers took 7,660 passing GitHub Copilot CLI runs from 18 frontier models. Then they reverted each block of each patch, one at a time, and reran the tests to see whether that block was really needed. On SWE-bench Verified, agent patches changed a median of 2.33 times as many lines as the human fix. But most of the extra lines were tests, 61%, and documentation, 13%. Outside tests, agents changed only slightly more code than developers, and most of it was needed. About 11% of agent code units were unnecessary, which is roughly the same rate as human patches.

So bigger isn't the same as sloppier. The authors suggest benchmarks should report how much of a patch is needed, not just whether it passes.

For code review, that's practical advice: judge an agent's patch by what each change does, not by its size.

[Link](https://arxiv.org/abs/2611.34875)

---

### **Hex Package Manager Warns of Potential Data Breach**

A package registry got hacked this week, and it's a reminder that our dependencies are only as safe as the place we download them from.

On November 23, attackers exploited a flaw in hex.pm, the package manager for Elixir and Erlang. A crafted request body was deserialised without checks, which let them run commands on six web servers. The attack lasted about 13 minutes before Hex replaced the servers and blocked the traffic. Hex found no sign that packages or the database were changed, but it can't rule out that email addresses, password hashes, API key hashes, sessions and two-factor secrets were read. The same class of bug turned up in the Ash Framework too.

Hex rotated its own credentials and logged everyone out. If you use Hex, change your password, reset two-factor, rotate your API keys and fetch only from repo.hex.pm for now.

And if your code deserialises anything from a request, this is a good week to check it.

[Link](https://www.securityweek.com/hex-package-manager-warns-of-potential-data-breach/)

---

### **Form Request Model Lookups and PHP 8.6 Support in Laravel 13.44**

Last week we covered PHP 8.6. This week Laravel 13.44 makes your app ready for it, and adds a few nice touches along the way.

The headline is form request model lookups: new `model()`, `modelOrFail()` and `models()` methods load Eloquent models straight from IDs in the request, and Laravel can work out the model class from the field name. There's also `DB::whenTransactionRunsLongerThan()`, which runs a callback when a transaction takes too long, a great hook for alerts. PostgreSQL users get `lockForNoKeyUpdate()`, which avoids a classic deadlock where `lockForUpdate()` blocks foreign key checks on child inserts. And `migrate` can now load the schema dump only, with a `--schema-only` flag.

On the PHP side, 13.44 fixes the deprecations Laravel itself triggered on 8.6, including the `SORT_LOCALE_STRING` flag and `strcoll()`.

If you planned to test PHP 8.6 in CI, upgrade to 13.44 first, so the warnings you see are your own.

[Link](https://laravel-news.com/laravel-13-44-0)

---

### **The State of the 2026 Software Engineering Market**

Tech companies have cut more than 1.3 million jobs since 2022, yet they still struggle to fill their hardest roles. Lemon.io's latest market report tries to explain that contradiction.

Comparing its client requests from January to late November in 2025 and 2026, requests for AI engineers rose 56% and moved from fifth to second place. DevOps and data engineers grew too, and forward-deployed engineers appeared for the first time. Frontend requests fell 56% and mobile 53%, while backend held roughly steady. Senior postings on Indeed are up 19% since January 2025, but employment of developers aged 22 to 25 is down nearly 20% since 2024, according to Stanford.

This comes from a hiring platform using partly internal data, so treat it as a direction, not a law.

Still, the pattern is consistent with what we hear: fundamentals plus AI, data or cloud skills hold their value, and the market is hardest for people just starting out.

[Link](https://lemon.io/blog/software-engineering-job-market/)

---
