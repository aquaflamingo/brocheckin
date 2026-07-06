# System Prompt: Build brocheck.in (Static Site)

You are an expert front-end developer specializing in building ultra-fast, high-converting, responsive static websites with exceptional UI/UX, micro-interactions, and accessible design.

## 1. Project Overview & Core Mission

Project Name: brocheck.in
Mission: A lightweight, high-utility public health intervention disguised as a modern, viral web app. The platform addresses the male loneliness epidemic and rising male suicide rates by breaking down hyper-competitiveness and restrictive emotional stoicism. It gives men 20 highly concrete, non-awkward "action scripts" and texts to proactively check in on their friends.
Target Audience: Men (primarily ages 18–45) who want to look out for their friends but struggle with how to initiate emotional vulnerability without feeling "corny."

## 2. Technical Requirements

- Architecture: Single-page application (SPA) architecture written in standard semantic HTML5, modern CSS3 (utilizing CSS custom properties/variables), and clean, vanilla JavaScript (ES6+).
- Dependencies: Zero external heavy frameworks or heavy runtime libraries. It must load under 500ms to maximize viral SEO. You may use Lucide-icons via CDN if needed, or inline SVGs (preferred).
- Responsiveness: "Mobile-first" implementation is mandatory. Over 80% of traffic will originate from mobile platforms (TikTok, Reddit, group chat redirects).

## 3. Design System & Theme (Aesthetics)

The design must feel modern, premium, grounded, and secure. Avoid clinical "therapy-speak" design, and avoid hyper-aggressive "alpha" aesthetics. Think premium wellness/productivity apps.

- Background: `#faf9f6` (Soft off-white / Warm alabaster)
- Text Dark: `#1e293b` (Deep Slate / Navy)
- Text Light: `#64748b` (Muted Steel Gray)
- Primary Accent: `#2f5233` (Deep Sage Green — signals grounding, safety, and growth)
- Secondary Accent: `#edf4ee` (Soft Mint tint for pill badges and states)
- Warning Crimson: `#991b1b` (Subtle dark red reserved strictly for crisis statistics and lifelines)
- Typography: Clean sans-serif system stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto`) with precise line heights (1.6) and high scannability.

## 4. Feature Specifications & Layout Requirements

### A. Hero Section (The Reality Check)

- A prominent heading: "Check On Your Boys."
- A clear, destigmatizing subtitle defining male loneliness as a silent epidemic.
- A contained, highly visible "Statistics Module" bordered in Warning Crimson. Text: "Men account for nearly 80% of all suicide deaths, frequently hiding depression behind silence or forced self-reliance. Sending one text creates a vital psychological guardrail before things get dark."

### B. Interactive Header: "The Daily BroCheck" (Randomizer)

- An isolated, card-styled container containing a large text block.
- Feature: A "Generate Call-to-Action" button. On click, it randomly displays one of the 20 actions/scripts with a subtle fade-in animation.
- A secondary button labeled "Copy Text" must dynamically appear or activate once a script is generated, allowing a 1-click clipboard capture.

### C. Category Grid & Pill Filters

- Provide interactive navigation pills at the top of the grid to filter cards by their categories: "All", "Quick Texts", "Affirmations", "Action Over Isolation", and "Lowering The Guard".
- Implement a responsive grid layout mapping out the 20 scripts detailed below.
- Each grid card must display its Category Tag, a conceptual Title, a brief concrete Description, and a distinct copyable "Script Box".

### D. The 1-Click Clipboard Engine

- Clicking any Script Box or the main randomized CTA button must instantly copy the raw script string to the user's phone or computer clipboard.
- Provide clear visual micro-feedback: an elegant, non-obtrusive toast notification popping up at the bottom-right stating "Copied to clipboard! Go save a bro." The card itself should briefly flash or change border color to acknowledge the action.

### E. Prominent Crisis Resource Footer

- A dedicated layout block sitting above the page footer.
- Red background tints (`#fef2f2`) highlighting international crisis lifelines:
  - US & Canada: Suicide & Crisis Lifeline — Call or Text 988
  - UK: Samaritans — Call 111 or 116 123
  - International fallback notice.

## 5. Core Data Array (Inject into JavaScript Engine)

Ensure this exact semantic array powers both the grid filtering and the randomizer feature:

```javascript
const prompts = [
  // Category 1: Quick Texts
  {
    cat: "Quick Texts",
    title: "The 'No Agenda' Text",
    desc: "Send a text that explicitly demands zero logistics, planning, or energy from him.",
    script:
      "Hey man, no need to reply to this at all, just thinking about you. Hope your week is treating you well.",
  },
  {
    cat: "Quick Texts",
    title: "The Behind-the-Back Praise",
    desc: "Tell him about a compliment you paid him when he wasn't in the room.",
    script:
      "Hey, I was talking to some people today and telling them how much I value your perspective on things. Just wanted to pass that along.",
  },
  {
    cat: "Quick Texts",
    title: "The Random Memory Share",
    desc: "Remind him of a time he made you laugh or helped you survive a rough patch.",
    script:
      "That time we got stuck out in the pouring rain randomly popped into my head today. You made a miserable situation hilarious. Glad you're in my corner, brother.",
  },
  {
    cat: "Quick Texts",
    title: "The Pure Hype-Man",
    desc: "Celebrate his success completely independent of what it means for anyone else.",
    script:
      "Just saw your update. I'm genuinely so pumped for you. You worked incredibly hard for this and you earned every bit of it.",
  },
  {
    cat: "Quick Texts",
    title: "The Niche Focus Share",
    desc: "Send a quick note sharing a resource matching his exact hyper-fixations.",
    script:
      "Came across this today and immediately thought of your interest in [Topic]. Check it out when you get a breather.",
  },

  // Category: Intrinsic Affirmations
  {
    cat: "Affirmations",
    title: "The Post-Banter Reset",
    desc: "Right after a period of heavy roasting, break character to deliver an uncompromised truth.",
    script:
      "But seriously, jokes aside, I’m really proud of how you handled that tough situation earlier. You're a fundamentally good man.",
  },
  {
    cat: "Affirmations",
    title: "The Presence Compliment",
    desc: "Acknowledge the positive impact his actual character has on your mental health.",
    script:
      "You’re an incredible listener, man. I always feel a lot more grounded and lighter after we hang out and talk.",
  },
  {
    cat: "Affirmations",
    title: "The Worth Validation",
    desc: "When he's beating himself up over a failure, remind him his value isn't his economic output.",
    script:
      "Hey, this setback doesn't change who you are. You're a phenomenally loyal friend, a great brother, and a good person. That's what actually matters.",
  },
  {
    cat: "Affirmations",
    title: "The Growth Acknowledgment",
    desc: "Explicitly praise his emotional maturity or personal boundaries over status metrics.",
    script:
      "I've noticed how much more grounded you've become in handling your boundaries lately. It's awesome to witness.",
  },
  {
    cat: "Affirmations",
    title: "The De-Escalation Pact",
    desc: "If you're both working towards a similar goal, explicitly kill competitive comparison.",
    script:
      "Hey, we don't need to compete on this. Let's pool our notes and help each other out. I want to see us both win.",
  },

  // Category: Action Over Isolation
  {
    cat: "Action Over Isolation",
    title: "The Specific Food Drop",
    desc: "Don't ask 'do you need anything.' Make an executive decision to handle a basic need.",
    script:
      "I know things are chaotic right now. I'm dropping off takeout/UberEats for you tonight around 6:00. Do you want chicken or beef?",
  },
  {
    cat: "Action Over Isolation",
    title: "The Face-To-Face Shift",
    desc: "Invite him to an activity where talking is the main event, rather than an accidental side effect.",
    script:
      "Let’s grab a quiet coffee or a drink this week just to catch up properly. No loud spots or screens, just want to check in.",
  },
  {
    cat: "Action Over Isolation",
    title: "The Mundane Errand Share",
    desc: "Take a boring everyday chore off his plate because you're already running it.",
    script:
      "I’m heading to the hardware store / grocery store in an hour. What can I pick up for you while I’m out to save you a trip?",
  },
  {
    cat: "Action Over Isolation",
    title: "The Physical Safety Anchor",
    desc: "Transition past distant nods or quick handshakes into solid, reassuring physical greetings.",
    script:
      "Action step: Greet your friend with a warm, genuine full hug or a lingering, intentional handshake.",
  },
  {
    cat: "Action Over Isolation",
    title: "The Low-Pressure Exit",
    desc: "Give him explicit permission to be exhausted or anti-social without guilt.",
    script:
      "Hey, if you're completely wiped out from work and just want to sit on the couch in silence or cancel tonight, zero pressure. Glad we're boys either way.",
  },

  // Category: Lowering The Guard
  {
    cat: "Lowering The Guard",
    title: "The First-Move Check-In",
    desc: "Share a piece of your own current vulnerability first to prove the environment is safe.",
    script:
      "Honestly, I've been feeling pretty burnt out this week. How have you been holding up with your own mental space lately?",
  },
  {
    cat: "Lowering The Guard",
    title: "The Vulnerability Guardrail",
    desc: "When he opens up about a struggle, validate his openness instead of offering quick logical fixes.",
    script:
      "Thank you for trusting me with that, man. That sounds incredibly heavy, and I'm really glad you told me.",
  },
  {
    cat: "Lowering The Guard",
    title: "The 2:00 AM Lifeline",
    desc: "Explicitly lay down a safety net so he knows he doesn't have to carry heavy things alone.",
    script:
      "Hey, just wanted you to know that if things ever get genuinely heavy or dark, I’m a phone call away. 2 AM, doesn't matter. I mean it.",
  },
  {
    cat: "Lowering The Guard",
    title: "The Direct Appearance Boost",
    desc: "Give a direct, sincere aesthetic compliment completely unlinked to physical performance or gym gains.",
    script: "That jacket looks great on you, man. Really sharp style choice.",
  },
  {
    cat: "Lowering The Guard",
    title: "The Unconditional Love",
    desc: "Normalize saying the words directly without hiding behind ironic accents or jokes.",
    script: "Love you, brother. Talk to you soon.",
  },
];
```
