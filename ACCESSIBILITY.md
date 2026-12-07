# Accessibility

<!-- Based on the Accessibility Toolkit template:
     https://github.com/open-source-accessibility/accessibility-toolkit
     This is the accessibility policy for every repository in the
     deafblindtech organization. Each repository's README links here.
     Items marked TODO need a decision from the maintainers. -->

DeafBlind Tech exists to support the DeafBlind community, so everything we make has to work for DeafBlind people first. This includes our website, software, hardware documentation, and the way we run the project. We want everyone to be able to use our work and take part in it. That includes people who use refreshable braille displays, screen readers, screen magnification, high contrast, or a keyboard alone.

This policy covers every repository in the [deafblindtech organization](https://github.com/deafblindtech). It explains what we aim for, what we expect from contributors, and how to tell us about a problem. Individual projects may add their own details in their README.

## Priorities

- **Accessibility target:** For web content and software, we work toward [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/). This is a goal that guides our work. It is not a claim that any project has been checked and meets that standard.
- **Braille display support:** Documentation and pages are short, plain, and organized by headings, so they are quick to read and move through on a braille display. Links make sense on their own.
- **Screen reader support:** We use standard, semantic structure (real headings, lists, tables and controls) so content works with VoiceOver, JAWS, NVDA, and similar tools.
- **Low vision support:** Text can be enlarged and reflows without scrolling sideways. Colors have high contrast, and we support system contrast themes.
- **Keyboard support:** Everything interactive can be reached and used with a keyboard, with a large, visible focus outline.
- **More than one way to take part:** We offer text-based, asynchronous ways to contribute, so that taking part does not depend on hearing, sight, or being available at a set time.
- **Video and audio:** Every video has captions and a full text transcript, because captions alone do not help braille readers.
- **Language:** Content states its language so screen readers pronounce it correctly.

## Contributor expectations

If you add content or code to any of our repositories, please follow these rules. The [pull request checklist](https://github.com/deafblindtech/.github/blob/main/.github/PULL_REQUEST_TEMPLATE.md) walks you through them.

- **Content**
  - Use headings in order (`#`, then `##`, then `###`) without skipping levels, with one top-level heading per document.
  - Use real lists, not lines that just look like a list.
  - Write link text that makes sense on its own. Don't use "click here" or "read more".
  - Give images meaningful alternative text, or mark them as decorative. The [W3C alt text decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/) can help. Put a text description near any complex image or diagram.
  - Give tables column and row headers.
  - Give videos captions and a transcript.
  - Don't use color, position or styling as the only way to show meaning.
  - Use plain language and spell out abbreviations the first time you use them.
- **Code and styles**
  - Use standard HTML elements. Add ARIA only when HTML can't do the job.
  - Keep the focus outline visible and the tab order logical.
  - Make touch and click targets at least 24 by 24 CSS pixels.
  - Respect reduced motion settings, and don't add animations unless there is a strong reason.
- **Testing**
  - Projects with a user interface run automated accessibility checks on every pull request where possible. For example, the website uses [pa11y-ci](https://github.com/pa11y/pa11y-ci). A pull request may be blocked until new problems are fixed, or until it explains why they can't be.
  - For any change to a user interface, do one pass with a keyboard only and one with a screen reader. If you can, also check with a braille display and at 200% zoom.
  - Automated tools find only some problems. Feedback from DeafBlind users is the real test.

## Reporting accessibility issues

If something in any of our projects doesn't work for you, please tell us. We treat accessibility reports as expertise, not complaints.

You can report a problem in either of these ways:

1. **By email:** write to <!-- TODO: add a shared contact email address -->. This is the easiest way, and you don't need an account.
2. **On GitHub:** if you have an account, open an issue in the project's repository and choose the **Accessibility issue** form. If you're not sure which repository to use, use the [website repository's accessibility form](https://github.com/deafblindtech/deafblindtech.github.io/issues/new?template=accessibility.yml).

If you can, tell us:

- What you were trying to do, and what went wrong.
- The project, and the page or feature.
- Your device, browser and assistive technology, such as your screen reader and braille display.

Share only what you are comfortable sharing. Partial reports are still useful. You do not need to tell us about any disability or diagnosis.

### Severity

When we sort reports, we use these levels. You don't need to choose one yourself.

- **Critical:** You can't complete a core task, such as reading a page or using a device at all.
- **Serious:** The task is very difficult, but there is a workaround.
- **Moderate:** Annoying, or works inconsistently.
- **Minor:** A small issue with little effect on use.

### How we respond

- We will thank you, and respond respectfully and promptly.
- We will never ask you to tell us about a diagnosis or other personal information.
- We will explain the next steps and any limits on what we can fix.
- Where we can, we will give you a workaround while we work on a fix.
- We will update you when the status or timeline changes.
- We may ask you to check that a fix works for you before we close the issue.

### Resolution expectations

<!-- TODO: Confirm these targets are ones the team can keep. -->

After we sort a report, we give it a severity, an owner and a target date for a fix.

- **Critical:** fixed within 30 days.
- **Serious:** fixed within 60 days.
- **Moderate:** fixed within 90 days.
- **Minor:** fixed within 90 days.

These targets start when the issue is opened. If we can't meet one, we'll explain why, share any workaround, and give a new date.

## Ownership and maintenance

<!-- TODO: Name the person or role responsible. -->

Accessibility is owned by **[maintainer name or role]**. The owner:

- Sorts accessibility reports.
- Tracks accessibility work and known problems.
- Shares status updates, and raises unresolved problems with the project maintainers.
- Keeps this page up to date, and reviews it at least once a year.

## Supported environments and known limitations

Each project lists the platforms and assistive technology it supports, what has been tested, and any known problems in its own README. For example, the website's [Accessibility page](https://deafblindtech.github.io/accessibility/) covers the website.

## Feedback

Accessibility is ongoing work, not a one-time fix. If you have ideas for improving this policy or how we work, please open an issue or a pull request in this repository, or email us. Thank you for helping make DeafBlind Tech usable by everyone.
