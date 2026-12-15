<div align="center">

<img src="docs/banner.jpg" alt="Fur Verdict: AI-Powered Virtual Courtroom" width="100%">

# Fur Verdict — AI-Powered Virtual Courtroom

### Two people argue. An unexpected judge rules. Friends vote as the jury.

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

Our mission isn't to decide who wins or loses. It's to help people see things differently, break the tension, and reconnect through humor.

Fur Verdict is designed for entertainment, not legal advice or binding decisions.

> *Because sometimes, laughter is the best verdict.*

The inspiration is a child's playful point of view, without putting a real child in the position of settling a grown-ups' conflict. That is why the judges are cartoon characters, and why you can also use your own picture.

The same story is on the site: [Every Family Has a Little Judge](https://fur-verdict.jennymy005.workers.dev/about).

### Built for small, low-stakes disagreements

| Everyday dispute | Who argues about it |
|---|---|
| Who should wash the dishes tonight? | Couples, housemates |
| Who gets the last slice of pizza? | Families |
| Who should walk the dog? | Parents and children |
| Who started the argument? | Siblings |
| Who should choose the next vacation destination? | Couples and families |
| Who owes whom an apology? | Friends |
| Who cheated during the board game? | Game nights, social groups |

### Meet the judges

Fur Verdict has nine judges (eight cartoon judges + one judge of your own choosing), each with its own personality, and anyone can add their own. Two of them carry the story.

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

#### The whole bench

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

#### The Full Bench: nine judges, one ruling

Tick **The Full Bench** and the whole bench hears the case: eight judges, or nine when you add your own picture. **Each judge votes alone first**: none of them sees another judge's opinion, so the first votes cannot influence each other. Then the bench **deliberates**: every judge reads the others' first votes and may keep or change its own, and the app records who changed. The majority decides, and **the Owl, as Chief Justice, writes the opinion and breaks ties**. The ninth seat is the person's own picture, when they have uploaded one.

<img src="docs/screenshots/bench-v2.jpg" alt="The Full Bench: tick it on the home page, the votes are revealed one by one, then each judge concurs or dissents" width="100%">

The same three moments, one phone screen at a time:

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/bench-1.jpg" alt="Home page with The Full Bench ticked and a custom picture as the ninth seat"></td>
    <td width="33%"><img src="docs/screenshots/bench-2.jpg" alt="Votes revealed one by one: Luca 1, Maya 3, five of nine revealed"></td>
    <td width="33%"><img src="docs/screenshots/bench-3.jpg" alt="Final 6 to 2 score with a Concur, Dissent or Abstain card per judge and the majority and dissenting opinions"></td>
  </tr>
  <tr>
    <td valign="top"><b>Tick the bench.</b> The eight judges are dimmed because the whole bench hears the case. The ninth seat is your own picture.</td>
    <td valign="top"><b>Votes are in.</b> The running score (here 1 to 3 with 5 of 9 revealed) and each judge's vote with a one-line reason.</td>
    <td valign="top"><b>Concur or dissent.</b> The 6 to 2 score, a card per judge (with who changed their vote) and both written opinions.</td>
  </tr>
</table>

<img src="docs/screenshots/reveal.jpg" alt="The votes are revealed one judge at a time: nine votes pending, four revealed, the Owl as Chief Justice last, then the verdict" width="100%">

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/reveal-1.jpg" alt="Score 0 to 0, all nine votes pending"></td>
    <td width="33%"><img src="docs/screenshots/reveal-2.jpg" alt="Four of nine votes revealed, Maya leads 3 to 0 with one even"></td>
    <td width="33%"><img src="docs/screenshots/reveal-3.jpg" alt="Eight votes revealed and a button to reveal the Chief Justice vote"></td>
  </tr>
  <tr>
    <td valign="top"><b>0 of 9 revealed.</b> Every seat shows Pending and the score is 0 to 0.</td>
    <td valign="top"><b>4 of 9 revealed.</b> Each tap shows one judge: a percentage for the side they hold more responsible, and a line in their own voice.</td>
    <td valign="top"><b>The Owl votes last.</b> "Reveal the Chief Justice's vote" ends the suspense, and there is a "Show all votes" shortcut.</td>
  </tr>
</table>

The votes are revealed **one judge at a time**: the score starts at 0 to 0, nine judges show Pending, and each tap reveals one vote, with the Owl last. The verdict then shows the score, a Concur or Dissent card for each judge, the majority opinion, the dissenting opinion, and who changed their vote after deliberation.

Step by step, with what happens when a judge is not available:

1. **Every judge votes alone** (eight judges, or nine with the person's own picture). Each one is a separate AI call and sees only the case.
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

#### Bring your own judge

In the story, a child or a pet is sometimes the unexpected little judge. So any picture can take the bench (it is also the ninth seat of the Full Bench): tap **Your own**, pick a picture of your dog, your cat or a character you made, and it presides over your case, appears on the share picture and speaks in a friendly all-round voice.

<img src="docs/screenshots/own-judge.jpg" alt="A pet dog as the judge: upload a picture, the pet presides, share the verdict" width="100%">

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/pet-1.jpg" alt="A pet dog picture as the judge on the home page"></td>
    <td width="33%"><img src="docs/screenshots/pet-2.jpg" alt="The verdict presided over by the custom judge"></td>
    <td width="33%"><img src="docs/screenshots/pet-3.jpg" alt="The share picture with the pet dog as judge"></td>
  </tr>
  <tr>
    <td valign="top"><b>Upload a picture.</b> A pet, a drawing or a character becomes the "Your own" judge and shows on the home page.</td>
    <td valign="top"><b>Your picture presides.</b> The verdict says "Presiding: Serious Judge (Your own)" with the same stamp and split.</td>
    <td valign="top"><b>Share the verdict.</b> The pet judge is on the picture that goes to the group chat.</td>
  </tr>
</table>

- The picture is shrunk on the phone and stays on the device. It is sent to the server only when a case is shared with friends or opened as a room, and it is then kept with the case for at most 7 days, like everything else.
- A custom picture gets the friendly all-round voice; the personalities belong to the eight built-in judges.
- Pictures are not moderated automatically, so there is a report button, a delete button and an admin review page.
- Whether a pet judge makes people share more is **not validated yet**.

### What it is, and what it is not

- **It is** a consumer social-entertainment app. The product loop is: a small dispute, a funny verdict, friends vote, and a picture to share.
- **It is not** advice, mediation or a substitute for a real court. Anything involving violence, threats, abuse or self-harm is not judged: the judge gently says this court is not the right place and points to real help instead.
- **Who uses it:** adults and teens, alone or together as a family. It is not meant for children under 13.

### Status

Fur Verdict is a working prototype. Whether people will come back to it, and whether any of it could earn money, is **not yet validated**. What I want to learn first, and the app already counts privately, with no names or contents:

- how many visitors get a verdict,
- how many rooms get a second side (Side B joins),
- how many friends vote on a verdict,
- how many verdicts are shared as a picture,
- how many verdicts use the Full Bench,
- how many people open the app again on later days.

The sharing loop (jury link and verdict picture) is the part of the design that I think matters most, and I also want to find out whether a pet judge, or the Full Bench, makes people share more.

## Try the guided example

The home page has a pineapple-pizza example case that walks through the whole product in five steps. It is pre-written, so it needs no sign-up and makes no AI call. It starts as **The Full Bench** (nine judges vote); untick it to see a single judge instead.

<img src="docs/screenshots/tour-bench-v2.jpg" alt="The guided example in five steps: pick a judge, argue in a room, get the verdict, friends vote, share a picture" width="100%">

Each step as a phone screen:

<table>
  <tr>
    <td width="20%"><img src="docs/screenshots/tour-1.jpg" alt="Step 1: pick a judge, or the Full Bench"></td>
    <td width="20%"><img src="docs/screenshots/tour-2.jpg" alt="Step 2: argue in a room, both statements visible"></td>
    <td width="20%"><img src="docs/screenshots/tour-3.jpg" alt="Step 3: get the verdict, with the votes coming in"></td>
    <td width="20%"><img src="docs/screenshots/tour-4.jpg" alt="Step 4: the 6 to 2 score with a card per judge"></td>
    <td width="20%"><img src="docs/screenshots/tour-5.jpg" alt="Step 5: the share picture"></td>
  </tr>
  <tr>
    <td valign="top"><b>1. Pick a judge.</b> Eight characters, or The Full Bench.</td>
    <td valign="top"><b>2. Argue in a room.</b> Luca and Maya each tell their story.</td>
    <td valign="top"><b>3. Get the verdict.</b> The bench votes one judge at a time, the Owl last.</td>
    <td valign="top"><b>4. Scroll the verdict.</b> The 6 to 2 score and a Concur, Dissent or Abstain card per judge, before friends vote.</td>
    <td valign="top"><b>5. Share a picture.</b> The verdict as a card for the group chat.</td>
  </tr>
</table>

1. **Pick a judge.** Eight characters, each with a personality, plus three speaking styles.
2. **Argue in a room.** Both sides have their say and can read each other.
3. **Get the verdict.** A ruling with each person's share of responsibility, reasoning and advice.
4. **Friends vote.** The jury sees the verdict (never the statements) and votes. You can cast a vote in the example; nothing is saved.
5. **Share a picture.** The verdict becomes a card you can send to a group chat.

## See it in action

<table>
  <tr>
    <td width="25%"><img src="docs/screenshots/room.jpg" alt="Dispute room with both statements"></td>
    <td width="25%"><img src="docs/screenshots/verdict-card.jpg" alt="The verdict with percentage split, reasoning and advice"></td>
    <td width="25%"><img src="docs/screenshots/jury.jpg" alt="Friend jury page: vote form and live tally with comments"></td>
    <td width="25%"><img src="docs/screenshots/share-card.jpg" alt="The shareable verdict picture"></td>
  </tr>
  <tr>
    <td valign="top"><b>1. Dispute room.</b> Side A writes and sends a link. Side B joins from their own phone. Either side can add a statement or ask for the verdict, any time.</td>
    <td valign="top"><b>2. The verdict.</b> A one-line ruling, each side's share of responsibility, reasoning, a case summary and advice.</td>
    <td valign="top"><b>3. Friends vote.</b> Anyone with the jury link reads the verdict (never the statements), picks who is more in the wrong, and leaves a line. The tally updates live.</td>
    <td valign="top"><b>4. Share a picture.</b> One tap makes a card with the judge, both sides, the ruling, the split and what each side said.</td>
  </tr>
</table>

More screens:

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/home.jpg" alt="Home page: the Owl mascot, the tagline and the judge picker"></td>
    <td width="33%"><img src="docs/screenshots/verdict.jpg" alt="The full verdict screen with the paw stamp, the ruling and the 6 to 2 bench score"></td>
    <td width="33%"><img src="docs/screenshots/share-card.jpg" alt="The shareable verdict picture with the Owl as judge"></td>
  </tr>
  <tr>
    <td valign="top"><b>Home.</b> The Owl mascot, the one-line pitch and the judge picker, with a short note on the selected judge's personality.</td>
    <td valign="top"><b>The full verdict.</b> The paw stamp, the one-line ruling, the percentage split and the bench score, in one long screen.</td>
    <td valign="top"><b>The picture you share.</b> Judge, both sides, ruling, split, the nine-face bench ring and a link back to the app.</td>
  </tr>
</table>

## What it does

1. **Choose a judge** (owl, cat, dog, panda, parrot, horse, monkey, kid, or your own picture) or **The Full Bench** (all of them vote), and a tone (serious, sassy, gentle).
2. **Two ways to argue**
   - *Same phone:* Side A writes, passes the phone, Side B writes.
   - *Link room:* Side A writes and sends a link. Side B opens it on their own phone, reads the statement and answers. After that either person can add a statement or ask for the verdict at any time, round after round.
3. **The judge rules.** The backend asks Claude for a structured verdict: a one-line ruling, each side's share of responsibility, reasoning, a case summary, and advice for each person. On the Full Bench, each judge votes alone first, the bench then deliberates, and the backend records who changed their vote and works out the tally and the ruling.
4. **Friends vote** on a jury link (they see the verdict, never the statements). New rounds reset the vote.
5. **Share** the result as a generated picture (judge, both sides, verdict, percentage bar and the statements).

Also: voice input, photo avatars for both sides, a 60-second "take back my statement" window, report and delete buttons, and a guided five-step example that costs nothing to try.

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
