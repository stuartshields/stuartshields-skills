---
name: writing-ui-copy
description: Use when writing or changing text a person reads in an app or on a site, including a button or menu label, an alert title or message, a notice, an error, an empty state, a settings label or description, hint text in a field, or a permission purpose string such as NSCameraUsageDescription. Also use when the user says a message is confusing, too long, robotic or blaming, or asks how Apple words or capitalises something. Also use when a string changes while the stated task is something else, such as a bug fix or a new feature, because the copy is rarely the headline of the request that changes it. Holds the Apple Human Interface Guidelines and Apple Style Guide rules with their quotes. Not for documentation, docblocks or pull requests.
---

<!-- Last updated: 2026-12-20T04:35+10:00 -->

# Writing interface copy

Text read in a glance by someone in the middle of something else: a label, an alert, a notice, an error, an empty state, a settings description, a permission prompt. Every word they read is time taken from the task they came for, so the copy that helps is the copy that says what happened and what to do next.

The rules come from Apple's Human Interface Guidelines (HIG) and the Apple Style Guide. `references/apple.md` holds each quote with its page and the date it was read. When a rule is questioned, quote from there, not from this summary.

## 1. Read the words the app already uses

Apple: "Create a list of common terms, and reference that list to keep your language consistent."

1. Read the strings the app already ships: the string catalog (`*.xcstrings`, `Localizable.strings`), the locale files, or the labels in its components.
2. Reuse the term the app already has for the same thing. Two names for one control read as two controls.
3. Note the capitalisation style each element type already uses, and keep it. The HIG asks for one style per element type, "for example, title case for all alerts or sentence case for all headlines."
4. Follow the app's spelling, not Apple's. The Style Guide is US English, and an app written in British English keeps "Stabilisation".

Where the project keeps its own glossary or style guide, it wins over this skill. Say where the two disagree.

## 2. Choose how the message arrives

Decide the delivery before the words. The HIG asks you to "match the significance of the information to the way it's delivered."

| The message is | Deliver it |
|---|---|
| Status the person may want to check | Next to what it describes, without interrupting |
| A routine success the screen already shows | Not at all: people "only need to know when it doesn't" succeed |
| A command that can't be carried out | Say so, and why, next to the control |
| Unexpected, irreversible data loss | An alert, before it happens |
| Information with nothing to act on | Anything but an alert |
| A problem found at launch | A label in context, not an alert |

## 3. Write it for the element

**Buttons and links.** A verb that names the result: "Send", not "Let's do it!". A link says where it goes, never "Click here". An alert button is one or two words. "Cancel" always cancels, and "OK" appears only in an alert that is purely informational. A multi-step flow opens with "Get Started", moves on with one of "Continue" or "Next", and ends with "Done".

**Alert title.** What happened, in what context, and why, in no more than two lines. Never "Error" or an error code. A complete sentence takes sentence-style capitalisation and a full stop. A fragment takes title-style capitalisation and no ending punctuation.

**Alert message.** Only when it adds something the title doesn't. Complete sentences, as short as possible, and no explanation of what the buttons do.

**Error.** Next to the problem, without blame, saying how to fix it: "Choose a password with at least 8 characters", not "That password is too short". No "oops" and no "we". "Unable to load content" beats "We're having trouble loading this content."

**Empty state.** The next step, with a button or link that takes it. Nothing essential, because the screen fills and the text goes.

**Setting.** A practical label. Where a description is needed, say what the setting does when on, and the reader infers the off state. To send someone to a setting, link to it rather than describing the path.

**Text field.** Hint text that shows the format, such as "name@example.com". An error beside the field that says what to enter: "Use only letters for your name", not "Invalid name".

**Permission purpose string.** The system shows it after the app's name, in the alert that grants or denies access. Write one brief, complete, specific sentence, in sentence case and the active voice, ending with a full stop. A custom screen shown before that alert has one button, titled "Continue" or "Next", never "Allow", and no way to close it.

## 4. Check the words against the Style Guide

| Write | Not | Entry |
|---|---|---|
| iPhone is getting hot | The iPhone is getting hot | iPhone: no "the" in general references. "Your iPhone" is fine, and "the" is fine for one specific iPhone. The same article rule covers iPad, Apple Watch and AirPods |
| iPhone | phone | iPhone |
| Tap Record | Tap on Record, Click Record | tap; HIG Writing on gestures |
| Choose a clip | Please choose a clip | please |
| can't, don't, isn't | cannot, do not, is not | contractions, with localisation in mind |
| OK | okay | OK |
| Unable to save the clip | We couldn't save your clip | we; HIG Writing on "we" |
| message, alert | error message | error message |
| Favorites | Your Favorites | HIG Writing on possessives |

## 5. Read it back before handing it over

1. Read each string aloud. Apple: "When in doubt, read your writing out loud."
2. Cut every word whose removal leaves the meaning intact.
3. Search the tests, UI tests and snapshots for the old wording of any string you changed, and update them in the same edit. In the first evals of this skill, a run without it fixed the message and left a test asserting the old wording.
4. Report each string as old, then new, with the rule behind the change.

## On other platforms

On the web or Android, the HIG's rules for writing, alerts and feedback still describe copy that works, and I apply them. The Style Guide's word list applies wherever the copy names an Apple product. Where the project follows another style guide, it decides wording, and I name each place it departs from Apple.
