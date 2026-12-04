# Mobile Journal Design

Design boards and decisions for the notebook-style BitacoraFit mobile journal. These are product-design references for the current client work, not final interaction specifications.

## Mockup boards

### Welcome and onboarding

![Welcome, account access, verification, and optional setup screens](<BitacoraFit_onboarding_journal_screens-2.png>)

The flow welcomes new and returning users, then shows account creation and email verification before personal-context setup. Setup covers journal interests, cycle context, GLP-1 use, food, weight, and movement; users can skip each setup step.

### My journal and entries

![Journal dashboard, entry writing, optional context, and entry detail screens](<BitacoraFit_core_journal_screens-3.png>)

The journal opens on the latest reflection, with recent entries, a path to the full history, and on-demand weight progress. A reflection can be saved on its own or with optional food, movement, cycle, or weight context.

### History, patterns, and settings

![History, patterns, progress, reflection guide, and settings screens](<BitacoraFit_history_ patterns_and account-1.png>)

This board explores dated history entries, pattern views, the weight chart, an optional AI reflection guide, journal preferences, and privacy settings.

## Kindle Scribe notes and mockup direction

The notes below are an early draft of ideas, not a finished specification. The
boards above provide an initial structure for those ideas. The notes were
shared with [issue #72](https://github.com/Theffy92/BitacoraFit/issues/72);
the summary here organizes their content and calls out where the mockups make
a choice or leave a question open.

### Ideas captured in the Scribe notes

- **Notebook experience:** The whole app should feel like navigating a real
  book or notebook, and each journal entry should look like a notebook page.
- **Dashboard:** Show the latest entry and its date, current weight, notes,
  goal, and recent entries. The weight-over-time chart could stay hidden until
  the user chooses **My progress**.
- **Welcome page:** Show a page before login or onboarding. The notes leave
  open whether it should be a simple login page with an onboarding action or
  introduce the app with a menu for login and onboarding.
- **Onboarding topics:** Consider age, whether the user menstruates and
  whether their period is regular, weight-loss context including GLP-1 use,
  food or diet, and fitness. The notes specifically raise training frequency
  and strength/cardio as possible movement details.
- **Food detail:** The notes explicitly leave open what to ask about diet,
  food intake, and food types.
- **Account flow and privacy:** The notes explore collecting personal answers
  before account creation, then moving into name, email, and password and
  sending an email verification. They emphasize secure credential handling.
- **Disclaimer:** Explain that the app is for journaling, not healthcare.

### Structure chosen in the initial mockups

- **Welcome and onboarding:** The welcome screen introduces the journal and
  offers **Start my journal** and **Log in**, choosing the informative
  welcome-page direction. New users create an account and verify their email
  before answering personal questions. Each personal setup step is skippable.
  This resolves the sequencing question differently from the Scribe draft's
  onboarding-first option.
- **Journal dashboard:** The dashboard uses a notebook layout, leads with the
  latest reflection, shows recent entries, and makes **Write an entry** the
  primary action. **My progress so far** opens the weight chart on demand.
- **Dashboard detail to resolve:** The Scribe sketch also calls out current
  weight and goal, but these are not explicit dashboard elements in the
  current board. Decide whether to add them or keep the dashboard focused on
  reflections and recent pages.
- **Entries and context:** A reflection stands on its own. Food, movement,
  cycle, and weight can be attached as optional context.
- **History and patterns:** The boards provide full history and pattern
  destinations, with an optional AI reflection guide for possible
  connections and questions. The AI board depicts a free trial.

## Journal history decisions

- Users can open **History** from the persistent bottom navigation or choose **View all history** on the journal dashboard. The history board shows entries newest first; users can return to **Journal** from the bottom navigation or back control.
- A dashboard recent-entry preview shows its date and a short reflection excerpt. The history board shows a date, an optional weight value, and a reflection note for each entry. Optional context is shown only when the entry includes it.
- The boards do not show an empty journal screen. Proposed empty state: explain that the journal is ready for its first page and offer **Write an entry**; do not show sample or fabricated entries. This copy and layout remain to be validated.
- The existing [weight-history design from issue #61](../weight-history/README.md) separately specifies that weight-history entries show their date, weight, unit, and optional note, and defines its loading, empty, error, and signed-out states.
- These decisions are relevant to the connected history screen in [issue #59](https://github.com/Theffy92/BitacoraFit/issues/59).

## Open questions

- Should setup ask for an age range? If so, what ranges are useful, and should answering remain optional?
- How much detail should setup request about food and movement? Should setup collect only broad preferences, or ask for specific habits and details?
- Where should the journaling-only disclaimer appear, and what exact wording should it use?
- Should the proposed empty-journal state and wording be used as shown?
- Should dashboard previews expose any optional context beyond the date and reflection excerpt?

## Implementation follow-ups

Track the design as separate implementation tasks:

- [Implement journal onboarding (#73)](https://github.com/Theffy92/BitacoraFit/issues/73)
- [Implement writing and editing journal entries (#74)](https://github.com/Theffy92/BitacoraFit/issues/74)
- [Implement the optional AI reflection guide (#75)](https://github.com/Theffy92/BitacoraFit/issues/75)
- [Implement journal history and pattern exploration (#76)](https://github.com/Theffy92/BitacoraFit/issues/76)
