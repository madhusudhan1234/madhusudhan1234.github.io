---
id: 51
title: "Laravel Rust, npm Batch Approvals, GitHub in Japan, Laravel Cloud, and GitHub Notifications"
description: "Laravel brings its full-stack framework to Rust and opens Laravel Cloud to Rails, Django, and more. npm lets maintainers approve coordinated package releases in one step. GitHub reports 7.15 million developers in Japan and begins changing how notification subscriptions work."
tags: laravel, rust, npm, github, japan, cloud
published: true
audioLink: https://weekly.madhusudhansubedi.com.np/embed/51
publishDate: "2026-12-06"
duration: "7:13"
---

---
### **Laravel brings its full-stack framework to Rust**

Laravel just launched a Rust framework. If you associate Laravel with PHP, the surprising part is how much of the familiar backend stack comes with it.

Taylor Otwell released the first beta on December 1. It includes routing, sessions, authentication, database models, queues, mail, and durable workflows. Laravel also published a read-only benchmark on its own cloud: the Rust app peaked at 1,774 successful requests per second in its best ten-second window, compared with 97 for the PHP app in its best window.

That benchmark gives you a reason to look closer. A production service with writes, external APIs, or slow database queries will have a different bottleneck.

If you already know Laravel and want to try Rust, a small new service is a good place to see how the framework feels, from the first build through a deployment.

[Link](https://laravel.com/blog/introducing-laravel-for-rust)

---

### **npm adds one approval for batches of staged package releases**

If you've ever had to publish five npm packages together, you know how awkward it gets when the first package goes live and the last one is still waiting for approval.

On November 30, npm added Staged Publishing Plans. Maintainers can group staged releases and approve them with one two-factor prompt. A plan can include one version per package, and the approval is tied to the specific packages and versions the maintainer sees.

That matters in a monorepo, where a new package might depend on a sibling version that's being published at the same time. Grouping the releases avoids the gap created by approving each package separately.

For teams that publish several packages from one build, this gives CI a way to prepare the release and maintainers one clear point to review it.

[Link](https://blog.github.com/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages/)

---

### **GitHub counts 7.15 million developers in Japan**

Here's a number that caught my eye as a developer in Japan. GitHub says it counted 7.15 million developers in Japan as of September, putting the country fifth in the world on its platform.

GitHub Japan shared the figures on December 1. It also says that, in the second quarter of 2026, the number of Japanese organizations active on GitHub grew 40.1 percent year over year to more than 300,000. Pushes to public repositories reached more than 15 million in that quarter.

Those figures measure GitHub activity. They don't tell us how many people are employed as engineers or how many jobs are open.

What they do show is how much software activity you can follow from Japan through public repos, whether you're looking for local tools, projects to contribute to, or teams doing work you want to learn from.

[Link](https://digitalpr.jp/pdf.php?r=149842)

---

### **Laravel Cloud expands beyond PHP**

You can now deploy a Django or Rails app on Laravel Cloud. That's a bigger change for some teams than the release of a new framework.

On December 1, Laravel announced support for stacks including Rails, Django, FastAPI, NestJS, and Go. The platform can detect supported frameworks and fill in build and start commands. It also offers managed infrastructure such as databases, caches, and object storage.

The feature I would check first is queues. Framework detection and managed queue support cover different sets of frameworks, so an app can deploy successfully and still need a separate plan for background jobs.

For a team running a Laravel API and a Python or Node service, the interesting question is how much deployment work you can share. Try a small service and check worker support, startup time, and the cost of the resources you actually use.

[Link](https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework)

---

### **GitHub is changing how notifications handle subscriptions**

Have you ever missed a GitHub conversation you thought you were following, or kept getting alerts from a thread you thought you'd left? GitHub is revising how subscriptions behave.

The company announced that a migration would start on December 1 and roll out over about a week. It's intended to make notification subscriptions more predictable as GitHub activity grows. That makes it a gradual change, so teammates might notice the effects on different days.

The people most likely to care are maintainers who use their GitHub inbox to decide which reviews, issues, or discussions need attention. An unexpected change there can look like a teammate stopped responding.

If you maintain a busy repository, pick an issue and a pull request your team already follows. Compare what people expect to receive with what actually lands in their inbox during the rollout.

[Link](https://blog.github.com/changelog/2026-11-24-more-predictable-notifications-on-github-com/)
