---
title: How Much Testing Is Enough?  
description: Let Risk Guide Your testing
date: 2026-12-10 18:00:00 +0100
categories: [Risk]
tags: risk thinking skills depth broad # TAG names should always be lowercase
image:
    path: /assets/img/enough.png
---

One of the most difficult questions in software testing is: How much testing should we do?

The answer is not a fixed number of test cases, a percentage of coverage, or a standard checklist. It depends on the risks involved, what we need to learn about the product, and how much uncertainty we are willing to accept.

In Rapid Software Testing (RST), testing is an investigation. We test to discover problems that threaten the value of a product and to provide information that helps stakeholders make informed decisions. Risk plays a central role in deciding where to focus our testing efforts.

## Start with Risk, Not Test Cases
Before deciding what to test, we need to understand what could go wrong.
Consider questions such as:
•	What could fail?
•	What would the consequences be?
•	How likely is the problem to occur?
•	Who would be affected?
•	What do we already know, and what are we uncertain about?

These questions help us identify and assess product risks. Risk analysis is not a one-time activity. As we learn more about the product, our understanding of the risks changes, and our testing strategy should change accordingly. RST emphasizes risk assessment rather than pretending that risks can always be measured precisely. See my earlier blog [“How should we test this? Part 4 - Risk Analysis”](/posts/how-should-we-test-this-part4-risk-analysis){:target="_blank"}

## Test Coverage: Breadth and Depth
Test coverage is about how thoroughly we have examined a product with respect to a model of that product. Coverage has two important dimensions: breadth and depth. Both should be guided by our understanding of product risks.

### Breadth: What do we investigate?

Breadth concerns the scope of our testing. Which aspects of the product do we choose to examine? These might include functionality, business rules, data, interfaces, platforms, configurations, user workflows, and interactions with other systems.
The broader our testing, the more aspects of the product we investigate. However, examining many aspects does not necessarily mean we have investigated them thoroughly.
Broad testing is capable of revealing many different kinds of problems. For example, an experienced tester exploring an entire purchasing process might notice:
- Incorrect prices
- Confusing information
- Inconsistent behavior
- Usability problems
- Missing error messages
- Unexpected interactions between components

The tester isn't necessarily looking for each of these problems explicitly. Their knowledge, experience, and observations allow them to recognize different kinds of failures. This testing can be broad but shallow, because the tester may explore many possible problems without investigating each one extensively.

### Depth: How thoroughly do we investigate?
Depth concerns how extensively we investigate a particular aspect of the product. Variation is an important way to achieve depth. Rather than repeatedly testing similar situations, I like to deliberately vary conditions to explore different behaviors and uncover problems. You might vary inputs, sequences of actions, system states, configurations, timing, or interactions with other components.

### An example: Changing a product price
Imagine testing a feature that allows an administrator to change a product price. A basic test might involve changing a price from €100 to €120 and checking whether the new price appears on the website.This gives us some coverage of the price-changing functionality, but very little depth.

To investigate more deeply, we could introduce variation:
- Input variation: Zero, negative prices, very large values, invalid characters.
- Boundary variation: Prices just below, at, and above allowed limits.
- Data variation: Different currencies, decimal values, rounding situations.
- Sequence variation: Changing a price multiple times or undoing a change.
- Timing variation: Changing a price while a customer is checking out.
- Concurrency variation: Two administrators changing the same price simultaneously.
- Integration variation: Checking how price changes affect shopping carts, orders, and invoices.

Each variation helps us investigate different ways the functionality might behave or fail.

## Let Risk Guide Both
Risk helps us decide where to broaden our investigation and where to go deeper. For some risks, we need to examine many parts of the system. For others, we may need to investigate a relatively small area very thoroughly. We cannot investigate everything under every possible condition. The challenge is to choose the breadth and depth that provide the most valuable information about the risks that matter. Good test coverage is not simply about testing more. It is about making deliberate choices about what to investigate and how deeply to investigate it.

## Let Risk Shape Your Testing
Imagine a webshop where administrators can change product prices. Depending on the risks, we might choose different approaches.

|Risk Level	| Example Testing Approach |
|------|------------|
|Critical | Investigate pricing rules, boundaries, rounding, concurrent changes, integrations,<br>failure handling, and data consistency. Test deeply across relevant conditions.|
|High | Cover important business rules, boundaries, invalid inputs, and key integrations.<br> Investigate the most concerning failure scenarios.|
|Medium | Cover normal workflows, selected invalid inputs, and important boundaries.<br> Perform focused exploratory testing.|
|Low |Perform a basic functional check and investigate further only when there is a<br>reason to do so.|

This table is an illustration. A risk classification alone does not tell us which tests to perform.

### Consider two other examples.

#### Example 1: A Login Feature
Suppose a login feature protects access to sensitive financial information.
A successful login test provides very limited information about the important risks.
We would also want to investigate unauthorized access, session management, account recovery, authentication bypass, and relevant security boundaries.
The risk calls for different kinds of testing, not simply more login test cases.

#### Example 2: Changing a Profile Picture
Suppose users can change their profile picture on an internal application.
If a failure merely means that a picture does not update, a few focused tests might be sufficient.
However, if uploaded pictures could expose private information or compromise the system, security-related testing becomes much more important. The functionality is the same. The risks change what deserves our attention.

| | Breadth | Depth |
|-------|---------|-------|
|Main question | What variety of bugs might <br>we detect? | How can we maximize our chances<br> of finding elusive bugs that matter? |
|Focus | Diversity of detectable problems | Thoroughness of investigation |
|Example | End-to-end testing |Extensive variations of a calculation |
|Possible limitation | May miss subtle problems <br>requiring focused investigation |May miss entirely different kinds<br> of problems|

## How Do We Decide When to Stop?
Testing cannot prove the absence of problems. Nor does executing every planned test mean that testing is sufficient.
Instead, we should regularly ask:
- What have we learned?
- Which important risks have we investigated?
- What problems have we discovered?
- What remains untested or poorly understood?
- What additional testing would provide valuable information?
- Is that information worth the time and effort?

Sometimes another hour of testing is extremely valuable. Sometimes it is better spent elsewhere. In RST, test strategy is not a document created at the beginning of a project. It is the set of ideas guiding our testing choices, continuously informed by what we discover. It is a mental model. Only parts will be documented.

The tester's responsibility is to communicate findings, remaining uncertainties, and relevant risks. Stakeholders responsible for the product can then make informed decisions about accepting those risks.

Deciding if you have tested enough is a social activity. Talk to your PO and team about this. Debrief the testing done and access the remaining risks together.

## The Bottom Line
Risk-based testing is not about assigning a risk level and mechanically selecting a predefined number of test cases. It is about making deliberate choices. Test broadly enough to investigate the risks that matter, and deeply enough to provide useful information about them. Where the risks are significant, investigate more thoroughly. Where they are limited, lighter testing may be justified.

And remember: risks change as we learn. Good testing is not about maximizing coverage. It is about reducing important uncertainty. Done means having a compelling testing story with no important unanswered questions.

## More info: 
- [How Much is Enough? Testing as Storytelling](https://www.satisfice.com/blog/archives/6203){:target="_blank"}
- [When Do We Stop a Test?](https://developsense.com/blog/2009/09/when-do-we-stop-test){:target="_blank"}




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