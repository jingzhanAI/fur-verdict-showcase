<div align="center">

<img src="docs/banner.jpg" alt="Fur Verdict: AI-Powered Virtual Courtroom" width="100%">

# Fur Verdict — AI-Powered Virtual Courtroom

### Two people argue. An unexpected judge, a fair ruling. Friends vote as the jury.

**[▶ Try it live: fur-verdict.jennymy005.workers.dev](https://fur-verdict.jennymy005.workers.dev/)**

Tap *"Try an example: pineapple pizza"* on the home page for a guided tour in five steps (pick a judge, argue in a room, get the verdict, friends vote, share a picture). No sign-up needed.

<img src="docs/screenshots/hero-v3.jpg" alt="Fur Verdict in five steps: pick a judge, argue in a room, get the verdict, friends vote, share a picture" width="100%">

</div>

> **This is a showcase repository.** It holds the product story, pictures and architecture notes only. The source code of Fur Verdict is private. I am happy to walk through it in an interview or share access on request (see Contact below).

Fur Verdict is a mobile-first web app that I designed, built, tested and deployed end to end as a solo project: a lightweight single-page front end, a serverless Cloudflare backend, the Anthropic API as the judge, and an automated test suite. It is entertainment only; see its [Privacy](https://fur-verdict.jennymy005.workers.dev/privacy) and [Terms](https://fur-verdict.jennymy005.workers.dev/terms) pages.

## Our story: every family has a little judge

**Real Disputes. Unexpected Judge. Less Arguing. More Laughing.**

Every family has arguments. What if we could turn them into laughter?

Who should wash the dishes? Who gets the remote? Who is responsible for walking the dog? And why does Mom always have the final word?

Sometimes, the most unexpected judges in a family are the children and pets. Their innocent perspectives, surprising logic, and hilarious observations can turn an argument into a moment of laughter.

**That's the inspiration behind Fur Verdict.**

We created an AI-powered virtual courtroom where everyday disagreements are heard by fictional animal and kid judges. Each judge brings a unique personality, a different perspective, and a touch of humor to the courtroom.

**Different personalities. Same principles of fairness.**

The judges may be unexpected and look very different, and each brings a unique perspective. But the ruling is never arbitrary. Every judge decides from the facts in the two statements and the behavior they describe, never from mood or from who argues better. The personality only changes the voice: all of them follow the same principles of fairness, impartiality and evidence-based reasoning.

Our mission isn't to decide who wins or loses. It's to help people see things differently, break the tension, and reconnect through humor.

Fur Verdict is designed for entertainment, not legal advice or binding decisions.

> *Because sometimes, laughter is the best verdict.*

The inspiration is a child's playful point of view, without putting a real child in the position of settling a grown-ups' conflict. That is why the judges are cartoon characters, and why you can also use your own picture.

The same story is on the site: [Every Family Has a Little Judge](https://fur-verdict.jennymy005.workers.dev/about).

## Built for small, low-stakes disagreements

| Everyday dispute | Who argues about it |
|---|---|
| Who should wash the dishes tonight? | Couples, housemates |
| Who gets the last slice of pizza? | Families |
| Who should walk the dog? | Parents and children |
| Who started the argument? | Siblings |
| Who should choose the next vacation destination? | Couples and families |
| Who owes whom an apology? | Friends |
| Who cheated during the board game? | Game nights, social groups |

## Meet the judges

Fur Verdict has eight judges, each with its own personality, plus a ninth judge of your own choosing. Two of them carry the story.

<table>
  <tr>
    <td width="50%"><img src="docs/owl.jpg" alt="The Owl judge, the Fur Verdict mascot"></td>
    <td width="50%"><img src="docs/kid.jpg" alt="The Kid judge, a cartoon child with a gavel"></td>
  </tr>
  <tr>
    <td valign="top"><b>🦉 The Owl: the brand mascot.</b> Wise, calm and analytical. It is the face of Fur Verdict (the home page, the logo and the default judge) and it weighs every point methodically, separating facts from feelings.</td>
    <td valign="top"><b>🧒 The Kid: the little judge.</b> Playful, direct and imaginative. This is where the idea started: children as the unexpected little judges at home. It speaks in simple words and fresh, funny comparisons. It is a fully illustrated cartoon character, never a real child.</td>
  </tr>
</table>

### The whole bench

<img src="docs/judges.jpg" alt="The eight judges: Owl, Cat, Dog, Panda, Parrot, Horse, Monkey and Kid" width="100%">

The same case can get very different verdicts, which is a reason to hear it again with another judge.

| Judge | Personality | Verdict style |
|---|---|---|
| 🦉 Owl | Wise, calm, analytical | Weighs each point methodically and separates facts from feelings |
| 🧒 Kid | Playful, direct, imaginative | Simple words and fresh, funny comparisons |
| 🐼 Panda | Gentle, loving, a peacemaker | Looks for common ground and a way to meet in the middle |
| 🐱 Cat | Clever, sharp, a little sassy | Dry wit, spots the telling detail, gets to the point |
| 🐶 Dog | Loyal, enthusiastic, sympathetic | Assumes good intentions and cheers for both sides |
| 🦜 Parrot | Funny, chatty, dramatic | Theatrical flourishes and playful exaggeration |
| 🐴 Horse | Strict, rational, loves the rules | Names the fairness rule behind the ruling |
| 🐵 Monkey | Cheeky, funny, full of surprises | Playful twists and silly-but-apt comparisons |

The character only changes the voice. Who is right comes from the facts in the two statements, never from the judge's personality, and the jokes never target a person's character, looks or background.

## How an argument plays out

The home page has a pre-written **pineapple-pizza example** that walks through all of this in about a minute. It needs no sign-up and makes no AI call. The five pictures at the top of this page are that walk-through: pick a judge, argue in a room, get the verdict, friends vote, share a picture.

1. **Choose a judge** (owl, cat, dog, panda, parrot, horse, monkey, kid, or your own picture) or **The Full Bench** (all of them vote), and a tone (serious, sassy, gentle).
2. **Argue.** Both sides tell their story separately, and the judge goes by facts and behavior, not by who argues better.
   - *Same phone:* Side A writes, passes the phone, Side B writes.
   - *Link room:* Side A writes and sends a link. Side B opens it on their own phone, reads the statement and answers. After that either person can add a statement or ask for the verdict at any time, round after round.
3. **The judge rules.** The backend asks Claude for a structured verdict: a one-line ruling, each side's share of responsibility, reasoning, a case summary, and advice for each person.
4. **Friends vote** on a jury link. They see the verdict, never the statements. New rounds reset the vote.
5. **Share** the result as a generated picture (judge, both sides, ruling, percentage bar and what each side said).

Also: voice input, photo avatars for both sides, a 60-second "take back my statement" window, report and delete buttons.

## The loop that matters most: friends vote, then the verdict gets shared

I think this is the part of the design that matters most. The verdict is only the start: the people in the dispute send a jury link to friends, and the final picture is made to be dropped into a group chat.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/jury.jpg" alt="Friend jury page: vote form and live tally with comments"></td>
    <td width="50%"><img src="docs/screenshots/share-card.jpg" alt="The shareable verdict picture"></td>
  </tr>
  <tr>
    <td valign="top"><b>Friends vote.</b> Anyone with the jury link reads the verdict (never the statements), picks who is more in the wrong and leaves a line. The tally updates live.</td>
    <td valign="top"><b>Share a picture.</b> One tap makes a card with the judge, both sides, the ruling, the split, what each side said and a link back to the app.</td>
  </tr>
</table>

## The Full Bench: nine judges, one ruling

Tick **The Full Bench** and the whole bench hears the case: the eight judges, plus a ninth judge of your own choosing when you add a picture. **Each judge votes alone first**: none of them sees another judge's opinion, so the first votes cannot influence each other. Then the bench **deliberates**: every judge reads the others' first votes and may keep or change its own, and the app records who changed. The majority decides, and **the Owl, as Chief Justice, writes the opinion and breaks ties**. The ninth seat is the person's own picture, when they have uploaded one.

<table>
  <tr>
    <td width="20%"><img src="docs/screenshots/bench-1.jpg" alt="Home page with The Full Bench ticked"></td>
    <td width="20%"><img src="docs/screenshots/reveal-1.jpg" alt="Score 0 to 0, nine votes pending"></td>
    <td width="20%"><img src="docs/screenshots/reveal-2.jpg" alt="Four of nine votes revealed"></td>
    <td width="20%"><img src="docs/screenshots/reveal-3.jpg" alt="Eight votes revealed, button for the Chief Justice vote"></td>
    <td width="20%"><img src="docs/screenshots/bench-3.jpg" alt="Final 6 to 2 with a Concur, Dissent or Abstain card per judge and both opinions"></td>
  </tr>
  <tr>
    <td valign="top"><b>1. Tick the bench.</b> The whole bench hears the case.</td>
    <td valign="top"><b>2. Nine votes pending.</b> The score starts at 0 to 0.</td>
    <td valign="top"><b>3. Tap to reveal.</b> One judge at a time, each in its own voice.</td>
    <td valign="top"><b>4. The Owl votes last.</b> Reveal the Chief Justice's vote, or show all.</td>
    <td valign="top"><b>5. The verdict.</b> 6 to 2, a card per judge, both written opinions.</td>
  </tr>
</table>

Step by step, with what happens when a judge is not available:

1. **Every judge votes alone** (the eight judges, plus the person's own ninth judge when they have added one). Each one is a separate AI call and sees only the case.
2. **A judge that fails gets one more try.** If an answer is missing or unreadable, that judge is asked once more, so a small hiccup does not cost a seat.
3. **If it still cannot be reached, the seat stays empty and the page says so**: "1 judge (Kid) could not be reached and sat this one out." The bench carries on as long as at least five judges, the Owl among them, have voted. Otherwise nothing is charged and the person is asked to try again.
4. **Votes are revealed one at a time**, Owl last, with the score building from 0 to 0.
5. **Deliberation.** Every judge reads the others' first votes and may keep or change its own. The page shows who changed ("Changed vote") and the first and final score, for example 6 to 3 and then 6 to 2.
6. **Verdict.** The score, a Concur, Dissent or Abstain card per judge, the majority opinion and the dissenting opinion.

```mermaid
flowchart TD
  A[Dispute submitted] --> B[Case and statements recorded]
  B --> C["Nine judges, each in its own call<br/>(none sees another judge's answer)"]
  C --> C2{"A judge's answer<br/>missing or unreadable?"}
  C2 -- yes --> C3["Ask that judge once more"]
  C3 --> C4{"Answered now?"}
  C4 -- no --> C5["Seat stays empty, page says<br/>'1 judge could not be reached and sat this one out'"]
  C4 -- yes --> D
  C5 --> D
  C2 -- no --> D[First votes recorded]
  D --> E["Deliberation: every judge reads the others' first votes<br/>and may keep or change its own"]
  E --> F[Final votes recorded, with who changed]
  F --> G["Server counts the votes<br/>(median ruling, Chief Justice breaks ties)"]
  G --> H[Majority opinion]
  G --> I[Dissenting opinion]
  H --> J[Final verdict]
  I --> J
```

- **A full record.** Each case keeps the statements, every judge's first and final vote, who changed, and both opinions, so the decision process can be inspected afterwards.
- **The model writes, the server decides.** The tally and the ruling are computed by the backend, never taken from the model: a justice votes for the side it holds more responsible, the ruling is the median share (so it always agrees with the majority), and an exact tie between the two sides is broken by the Chief Justice.
- **Same rules as one judge.** Every justice judges only from the facts, jokes never target a person's character, looks or background, and the safety path for violence or abuse still returns a gentle redirect instead of a vote.
- **It travels.** The bench verdict works in link rooms and on the friend jury page, and the share picture shows a row of nine faces ringed by how each judge voted.
- **It costs more.** A bench is one round for the person, but ten AI calls (nine short ones, one longer one), roughly five times the tokens of a single verdict (an estimate, not measured).
- Whether the bench is more fun, or gets shared more than a single judge, is **not validated yet**.

## Bring your own judge

In the story, a child or a pet is sometimes the unexpected little judge. So any picture can take the bench (it is also the ninth seat of the Full Bench): tap **Your own**, pick a picture of your dog, your cat or a character you made, and it presides over your case, appears on the share picture and speaks in a friendly all-round voice.

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/pet-1.jpg" alt="A pet dog picture as the judge on the home page"></td>
    <td width="33%"><img src="docs/screenshots/pet-2.jpg" alt="The verdict presided over by the custom judge"></td>
    <td width="33%"><img src="docs/screenshots/pet-3.jpg" alt="The share picture with the pet dog as judge"></td>
  </tr>
  <tr>
    <td valign="top"><b>Upload a picture.</b> A pet, a drawing or a character becomes the "Your own" judge.</td>
    <td valign="top"><b>Your picture presides.</b> The verdict names it as the presiding judge.</td>
    <td valign="top"><b>Share the verdict.</b> The pet judge is on the picture that goes to the group chat.</td>
  </tr>
</table>

- The picture is shrunk on the phone and stays on the device. It is sent to the server only when a case is shared with friends or opened as a room, and it is then kept with the case for at most 7 days, like everything else.
- A custom picture gets the friendly all-round voice; the personalities belong to the eight built-in judges.
- Pictures are not moderated automatically, so there is a report button, a delete button and an admin review page.
- Whether a pet judge makes people share more is **not validated yet**.

## What it is, and what it is not

- **It is** a consumer social-entertainment app. The product loop is: a small dispute, a funny verdict, friends vote, and a picture to share.
- **It is not** advice, mediation or a substitute for a real court. Anything involving violence, threats, abuse or self-harm is not judged: the judge gently says this court is not the right place and points to real help instead.
- **Who uses it:** adults and teens, alone or together as a family. It is not meant for children under 13.

## Status

Fur Verdict is a working prototype. Whether people will come back to it, and whether any of it could earn money, is **not yet validated**. What I want to learn first, and the app already counts privately, with no names or contents:

- how many visitors get a verdict,
- how many rooms get a second side (Side B joins),
- how many friends vote on a verdict,
- how many verdicts are shared as a picture,
- how many verdicts use the Full Bench,
- how many people open the app again on later days.

The sharing loop (jury link and verdict picture) is the part of the design that I think matters most, and I also want to find out whether a pet judge, or the Full Bench, makes people share more.

## Engineering highlights

| Area | What I built |
|---|---|
| **Backend** | One small serverless Cloudflare Worker with no framework: it serves the page, the JSON API, the Anthropic calls and private admin pages. |
| **Storage** | Cloudflare Workers KV only, with expiring records. A case lives 7 days after its latest verdict, is hidden for 3 more, then deleted. |
| **Cost and abuse control** | Per-address and global daily caps on AI calls, rate limits on every write, and a call that fails, times out or hits the safety path is not counted against the user. Real token usage is tracked to estimate cost per verdict. |
| **AI integration** | A strict structured-output contract, server-side validation and clamping of every field, user statements passed as data and not as instructions, and a separate safety path for violence, abuse or self-harm that returns a gentle redirect instead of a verdict. Judge personalities change the voice only, never who is right. |
| **Privacy by design** | No accounts and no emails. A random device id stays in the browser. Statements typed on one phone are sent to the AI and never stored. Short retention, a self-serve "Delete this case now", a report flow and a private admin review page. Privacy and Terms pages are built in. |
| **Frontend** | Plain JavaScript and CSS with no framework: a small view router, a string dictionary ready for translation, canvas-generated share pictures, client-side image shrinking, and live polling that keeps focus and cursor. Everything builds into a single self-contained HTML file. |
| **Product analytics, privately** | A private stats page shows the last 14 days of anonymous counts and AI cost, with no names or contents. |
| **Tests** | **364 automated checks**: server tests that call the finished backend directly, and browser tests that drive the real page against it. The AI service and storage are mocked. |

## Architecture

```mermaid
flowchart LR
  A["Side A (phone)"] -->|statement| W
  B["Side B (phone)"] -->|opens link, answers| W
  F["Friends"] -->|jury link: vote| W
  W["Cloudflare Worker<br/>page + JSON API"] -->|both statements| AI["Anthropic API"]
  AI -->|structured verdict| W
  W <--> KV[("Workers KV<br/>cases, votes,<br/>usage counters")]
  O["Owner"] -->|private stats page| W
```

### Case lifecycle

```mermaid
stateDiagram-v2
  [*] --> Open: room created or verdict made
  Open --> Open: new statement / new verdict (a fresh 7 days)
  Open --> Locked: 7 days after the latest verdict
  Locked --> Deleted: 3 days pass, or a party deletes it
  Open --> Deleted: a party or the owner deletes it
```

While a case is locked, nobody can read its verdict, statements or votes; the page only says that the case has expired.

### How an AI call is limited

```mermaid
sequenceDiagram
  participant P as Person asking for a verdict
  participant W as Worker
  participant K as KV
  participant A as Anthropic
  P->>W: request verdict
  W->>K: daily caps
  W->>K: count one round for this device
  W->>A: statements as data, strict JSON contract
  alt model fails, times out, bad JSON, or safety redirect
    W->>K: give the round back
    W-->>P: error / gentle redirect (not counted)
  else valid verdict
    W->>K: save case, new 7 days
    W-->>P: verdict
  end
```

## Design decisions and trade-offs

- **No accounts.** A random device id in the browser identifies a person. That keeps the product friction-free and the data minimal, at the cost that clearing browser data resets the usage counter. A case link is the only credential for a case.
- **A key-value store, not a database.** Workers KV is cheap and global but eventually consistent, with no transactions. Counters and rate limits are therefore guard rails, not accounting. I accepted that and designed it so the worst case is a few extra free calls, never lost data.
- **Lesson learned: never list keys on a hot path.** An early version counted votes by listing keys on every refresh. On the free plan that ran out within hours. Votes now live in one record per case and round, so reading them is a single lookup.
- **Any language in, English for the judges.** People can write in English, Chinese, Spanish or any other language. If the text is not plainly English, one small AI call translates both statements into English first, the judges work from the English, and the verdict is written back in the language the people used. Plainly English text skips that call, and a failed translation never blocks a verdict (the judges just read the original).
- **The model writes, the server decides.** For the Full Bench the model only supplies each judge's votes and opinions. The tally, the median ruling and the tie-break are computed in the Worker, so the result is deterministic, testable, and cannot contradict itself (the ruling always agrees with the majority).
- **Short retention.** A case expires 7 days after its latest verdict, which limits what can leak or be abused. People in a case can delete it earlier.
- **Prompt safety.** Statements are wrapped as quoted data, the model is told to ignore instructions inside them, output is parsed and clamped, and sensitive content takes a separate safety path with no verdict.

## Known limitations

- The Full Bench is tested against a mocked AI only. How varied the nine votes are with the real model, whether judges really change their vote in deliberation, how long a bench takes, and what it costs are not measured yet.
- The translation step is also tested against a mocked AI only: how well it handles slang, mixed languages and very short messages, and whether the written-back verdicts read naturally in each language, is not measured yet.
- Uploaded pictures are not moderated automatically. There is a report button, a delete button and an admin review page, but a human has to look.
- Voice input uses the browser's speech recognition, so it depends on the browser.
- The interface is English only for now.
- Not load tested. The daily caps are meant to bound cost, not to serve traffic spikes.

## Contact

Built by **Jing Zhan**. Questions, feedback, or want to see the code? Email [fur_verdict@yahoo.com](mailto:fur_verdict@yahoo.com).

## Rights

Copyright © 2026 Jing Zhan. **All rights reserved.** See [LICENSE](LICENSE). The text, screenshots and character artwork in this repository may be viewed for evaluation but not copied, reused or redistributed without written permission.
