---
title: Stop covering your ass!   
description: Start covering the product! 
date: 2026-12-16 14:00:00 +0100
categories: [Screenshots]
tags: waste screenshots evidence trust # TAG names should always be lowercase
image:
    path: /assets/img/screenshots.png
---

When test evidence becomes more important than testing, we've lost the plot. I'm soooo tired of screenshots. Not screenshots themselves. They can be useful. I'm tired of the obsession with collecting screenshots as test evidence. The endless waste to capture images to prove that testing happened. Somewhere along the way, we seem to have confused documenting testing with doing good testing. I think we seriously need to talk about what is really going on here.

## What Does a Screenshot Actually Prove?
Imagine a tester executing a test. They enter some data, click a button, check the result, and take a screenshot. There it is. Evidence! But evidence of what, exactly? That a particular screen looked a particular way at a particular moment? Sure. But does it prove that the application behaved correctly? That the data was processed correctly? That the tester investigated relevant risks? That important problems would have been noticed? No, not at all! 
A screenshot shows something. Whether that something is meaningful evidence depends entirely on the claim we're trying to support. Yetin many organizations I see testers collect these images, carefully attaching them to test cases or uploading them into ADO or Jira as if the existence of a screenshot somehow strengthens the quality of the testing. It doesn't. It just is a freaking waste of time!

A screenshot is not evidence of good testing. It's a picture.It might contain useful evidence, but that usefulness doesn't come from the fact that someone pressed Print Screen.

## From Product Coverage to Ass Covering
Here's what really bothers me. When testers are required to collect screenshots for every test, what are we actually trying to achieve? Are we trying to learn something about the product? Or are we trying to prove that someone did their job? Because those are two very different objectives. Testing is about laerning and investigating products, discovering problems, evaluating risks, and providing information that helps people make informed decisions. 
Collecting screenshots to demonstrate that tests were executed is something else entirely. It's administrative self-defense. It is a very expernsive insurance. It's creating a paper trail so that, when something goes wrong, someone can point to a folder full of images and say: "Look! We tested it! Here's the evidence!" Congratulations. You've successfully documented your innocence. But have you learned anything useful about the product?
We've replaced product coverage with ass covering. The Elephant in the Room: Trust! Let's address what I believe is the underlying problem. Why do we need screenshots to prove that testers have done their work? Why isn't a professional test report sufficient? Why isn't a conversation about what was investigated, what was discovered, and which risks remain enough? Why do we need photographic proof?

I suspect that, in many organizations, the answer is uncomfortable. We don't trust the testers. Or perhaps we don't trust the testing process. Or management doesn't trust the reports it receives. Or someone higher up demands evidence because they don't understand what testing actually involves.

Whatever the reason, the response is often the same: more documentation, more screenshots, more mandatory fields, more administrative controls. Instead of addressing the lack of trust, we build an expensive bureaucracy around it. And somehow, we expect that bureaucracy to improve quality. It won't. You cannot screenshot your way into trust.

## But What About Audits and Compliance?
I can already hear the objections. "But we need evidence for our auditors!". Or "we have regulatory requirements!" and "We need traceability!" Fine. Let's talk about that.

I'm not arguing against evidence. I'm arguing against collecting evidence without understanding what it is supposed to demonstrate. If an auditor needs evidence that a particular control was executed, let's determine what evidence actually supports that claim. Auditors want testers to be in control of their testing. 

And let's stop pretending that screenshots are valuable simply because it is attached to a test case. Compliance should not become an excuse for collecting meaningless artifacts.

## The Hidden Cost of Screenshot Theater
Consider what happens when every test requires screenshots. The tester performs an test. Takes a screenshot. Saves it. Names it. Uploads it. Attaches it to the correct test case. Repeats. Now multiply that by hundreds of tests, multiple test cycles, and dozens of testers. How much time are we spending on this? And more importantly, what could those testers have discovered if they had spent that time investigating the product instead? Every minute spent producing unnecessary artifacts is a minute not spent testing.
Of course, some documentation is valuable. Good notes, observations, logs, and recordings can help testers investigate, communicate, and reconstruct what happened. But documentation should serve testing. Testing should not become an activity performed to generate documentation.

## Dangerous assumptions
There's another dangerous assumption hiding behind all those screenshots. The idea that proving tests were executed somehow proves that the product is good. It doesn't. You can execute a thousand tests, attach a thousand screenshots, and still miss a catastrophic problem. You can have perfect traceability, complete documentation, and beautifully organized test evidence while knowing remarkably little about the actual risks. Because testing isn't about demonstrating that predefined steps were followed. It's about investigating the product and learning things that matter.
So, Should We Stop Taking Screenshots? No. We should stop taking screenshots by default. Take a screenshot when it helps explain a bug. Take one when a visual observation matters. Capture evidence when it helps reconstruct an investigation, supports a specific claim, or provides information someone genuinely needs. But don't collect screenshots merely because (you think) a process demands them.

A tester should be able to explain what they investigated, how they investigated it, what they learned, and what concerns remain. That's professional accountability. It doesn't require a photo album.

## Fix the Real Problem

If you find yourself demanding screenshots to prove that testing happened, stop for a moment. Ask yourself why. Do you need evidence to support a specific claim? Do you need information to make a decision? Do you need to understand what happened during an investigation? Or do you simply want reassurance that someone did their job? Because if it's the last one, screenshots won't solve your problem. You have a trust problem! And trust isn't built by requiring intelligent professionals to continuously document that they're doing what they were hired to do.

Trust is built through competence, transparency, meaningful reporting, and conversations about the work. Hold testers accountable for the quality of their investigations and the information they provide. Challenge their reasoning. Discuss their coverage. Question their assumptions. Explore the risks they identified and the risks they might have missed.

Less ass covering. More product coverage! And for f*ck sake, start trusting your testers.

Another major pet peeve of mine is being asked to explain why I didn’t find a particular bug. Here’s some inspiration from Michael Bolton:
- [Why didn't we catch this in QA?](https://developsense.com/blog/2020/08/why-didnt-we-catch-this-in-qa){:target="_blank"}
- [When management asks why didn't you find that bug](https://developsense.com/blog/2022/12/when-management-asks-why-didnt-you-find-that-bug){:target="_blank"}


<script src="https://giscus.app/client.js"
        data-repo="huibschoots/huibschoots.github.io"
        data-repo-id="R_kgDOQSZ_8w"
        data-category="General"
        data-category-id="DIC_kwDOQSZ_884C2OCH"
        data-mapping="pathname"
        data-strict="1"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="bottom"
        data-theme="preferred_color_scheme"
        data-lang="en"
        crossorigin="anonymous"
        async>
</script>