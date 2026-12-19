<!-- Last updated: 2026-12-20T04:35+10:00 -->

# Apple's rules, quoted

The quotes `SKILL.md` rests on, verbatim and in Apple's US English. Each section names the page, how it was read and when. When a rule is questioned, quote from here rather than from the summary in `SKILL.md`.

The HIG pages were fetched with `curl` from the docs JSON behind each page (`developer.apple.com/tutorials/data/design/human-interface-guidelines/<page>.json`) and read in full on 2026-12-20. The Apple Style Guide was downloaded as the June 2026 PDF (4,158,788 bytes), converted to text with PDFKit and searched by entry on 2026-12-20.

## HIG: Writing

https://developer.apple.com/design/human-interface-guidelines/writing

| Topic | Quote |
|---|---|
| Terms | "Create a list of common terms, and reference that list to keep your language consistent." |
| Length | "Check each word to be sure it needs to be there. If you can use fewer words, do so. When in doubt, read your writing out loud." |
| Plain language | "Choose simple, plain language and write with accessibility and localization in mind, avoiding jargon and gendered terminology." |
| Order | "Pay attention to the order of elements on a screen, and put the most important information first." |
| Labels | "When labeling buttons and links, it's almost always best to use a verb." and "just saying "Send" often works better than "Let's do it!"" |
| Links | "For links, avoid using "Click here" in favor of more descriptive words or phrases, such as "Learn more about UX Writing."" |
| Capitalization | "Choose a style for each UI element type and use it consistently throughout your app — for example, title case for all alerts or sentence case for all headlines." |
| Flows | "Begin with language like "Get Started" to indicate you're starting a flow." Then "Continue" or "Next", "but be consistent with what you choose. Make it clear when a flow is complete by using language like "Done."" |
| Possessives | "Possessive pronouns like my and your are often unnecessary to establish context. For example, "Favorites" conveys the same message as "Your Favorites," and is more succinct." |
| We | "Avoid using we altogether because it may be unclear who the "we" in question refers to." and ""Unable to load content" is much clearer." than "We're having trouble loading this content." |
| Gestures | "not saying "click" for a touch device like iPhone or iPad where you mean "tap."" |
| Small screens | "iPhone and Apple Watch, for example, offer opportunities for personalization, but their small screens require brevity." |
| Empty states | "guide people on actions they can take, and give them a button or link to do so if possible." and "don't show crucial information that could then disappear." |
| Errors | "display it as close to the problem as possible, avoid blame, and be clear about what someone can do to fix it." |
| Error example | ""That password is too short" isn't as helpful as "Choose a password with at least 8 characters."" |
| Interjections | "Interjections like "oops!" or "uh-oh" are typically unnecessary and can sound insincere." |
| Settings | "Describe what it does when turned on, and people can infer the opposite." and "If you need to direct someone to a setting, provide a direct link or button, rather than trying to describe its location." |
| Text fields | ""Use only letters for your name" is better than "Don't use numbers or symbols." Avoid robotic error messages with no helpful information, like "Invalid name."" |

## HIG: Alerts

https://developer.apple.com/design/human-interface-guidelines/alerts

| Topic | Quote |
|---|---|
| When | "Avoid using an alert merely to provide information." and "Avoid showing an alert when your app starts." |
| Undoable actions | "Avoid displaying alerts for common, undoable actions, even when they're destructive." |
| Tone | "be direct, and use a neutral, approachable tone." and "avoid being oblique or accusatory, or masking the severity of the issue." |
| Title | "As much as possible, describe what happened, the context in which it happened, and why. Avoid writing a title that doesn't convey useful information — like "Error" or "Error 329347 occurred" — but also avoid overly long titles that wrap to more than two lines." |
| Title punctuation | "If the title is a complete sentence, use sentence-style capitalization and appropriate ending punctuation. If the title is a sentence fragment, use title-style capitalization, and don't add ending punctuation." |
| Message | "Include informative text only if it adds value. If you need to add an informative message, keep it as short as possible, using complete sentences, sentence-style capitalization, and appropriate punctuation." |
| Explaining buttons | "Avoid explaining alert buttons." |
| Button titles | "Aim for a one- or two-word title that describes the result of selecting the button." |
| OK | "In informational alerts only, you can use "OK" for acceptance, avoiding "Yes" and "No."" |
| Cancel | "Always use "Cancel" to title a button that cancels the alert's action." |
| Specific titles | "A specific button title like "Erase," "Convert," "Clear," or "Delete" helps people understand the action they're taking." |

In the page's JSON, "sentence-style capitalization" is a link to the Apple Style Guide entry. The JSON holds a reference ID there, and the rendered page shows the phrase.

## HIG: Feedback

https://developer.apple.com/design/human-interface-guidelines/feedback

| Topic | Quote |
|---|---|
| Matching | "match the significance of the information to the way it's delivered." and "a warning about possible data loss needs to interrupt people" |
| Status | "When status feedback is available near the items it describes, people get important information without having to take action or leave their current context." |
| Success | "because people typically expect their action or task to succeed, they only need to know when it doesn't." |
| Data loss | "Warn people when they initiate a task that can cause data loss that's unexpected and irreversible. In contrast, don't warn people when data loss is the expected result of their action." |
| Failure | "Show people when a command can't be carried out and help them understand why." |

## HIG: Privacy

https://developer.apple.com/design/human-interface-guidelines/privacy

| Topic | Quote |
|---|---|
| Purpose strings | "Aim for a brief, complete sentence that's straightforward, specific, and easy to understand. Use sentence case, avoid passive voice, and include a period at the end." |
| Where it shows | "The standard alert displays your copy (called a purpose string or usage description string) after your app name and before the buttons people use to grant or deny their permission." |
| Timing | "Avoid requesting permission at launch unless the data or resource is required for your app to function." |
| Pre-alert button | "Use a term like "Continue" or "Next" to title the single button in your custom screen or window, clarifying that its action is to open the system alert." |
| No Allow | "Another type of manipulation is using a term like "Allow" to title the custom screen's button." |
| No exit | "don't provide a way for people to leave the screen or window without viewing the system alert — like offering an option to close or cancel." |

## Apple Style Guide, June 2026

https://help.apple.com/pdf/applestyleguide/en_US/apple-style-guide.pdf

| Entry | Quote |
|---|---|
| iPhone | "In general references, don't use the with iPhone. It's OK to use another article or a possessive adjective. If you need to refer to a specific iPhone, it's OK to use the." |
| iPhone | "Don't refer to iPhone as phone for short; always use iPhone or the specific model name" |
| Other devices | The same article rule is written for iPad, Apple Watch, AirPods, Apple Pencil and Apple TV 4K. |
| tap | "Don't use tap on." Correct: "Tap Return to move from one field to another." Incorrect: "Tap on the video you want to play." |
| please | "Avoid using please in instructional text and cross-references." |
| contractions | "contractions are used and recommended throughout most documentation, interface text, and marketing copy. Keep localization in mind when deciding how or whether to use contractions." |
| OK | "Not okay." |
| we | "Don't use first person; rewrite in terms of the reader or the product." |
| error message | "Don't use except in developer materials. Instead, use message, alert, alert message, or alert sound." |
| sentence-style capitalization | "Capitalize only the first letter of the first word, proper nouns, and proper adjectives." |
| turn on, turn off | "You can also use turn on to describe enabling features such as file sharing" |
| click and drag | "Don't use. You either click or drag." |
