Rifqa | رِفقة

A small sentence every day, and a big joy for every word. جملة صغيرة كل يوم، وفرحة كبيرة بكل كلمة.

Rifqa is an iOS app that helps parents support their child's speech and language development through everyday routines. It was built by Team 14 for the Apple Developer Academy challenge: design an app for people with disabilities.

The problem

Children with speech delay need many natural chances to hear and use language, but most parents don't know what to say during daily routines, and they have no simple way to track progress or share it with a specialist.

Persona: Sara, a mother whose child is five years old or older and has a speech delay. She wants simple ideas she can use between meals, play, and bedtime, and a clear record to show the speech-language therapist.

Features

The app focuses on two features.

1. Daily Routine Prompt
One card per day for a routine the parent picked: meal, drink, play, dressing, bath, sleep.
Each card shows a functional goal, short phrases, guidance on how to respond, and what to note.
Three communication levels (gesture/sound/picture, single word, phrase). The phrases on the card change with the child's level.
18 cards (3 per routine) that rotate so the same card does not repeat every time.
A "Done" button with a short celebration, and an "Another activity" option.
A reminder per routine (local notifications).
2. Word Journal
Log a new word or gesture with its date.
A progress chart for the last 5 weeks and simple counts.
A one-page PDF report (week / month / all) the parent can share with the specialist.
Also
Onboarding with descriptive, non-diagnostic questions that suggest a starting level.
Settings to edit names, change the level, and manage routines and reminders.
A "Content, safety and references" screen.
No sign-in. Data stays in the user's own iCloud.
Tech
Area	Choice
UI	SwiftUI (iOS 17+)
Architecture	MVVM (@Observable view models)
Persistence	SwiftData
Sync	CloudKit (ModelConfiguration with cloudKitDatabase: .automatic)
Charts	Swift Charts
Reminders	Local notifications (UNCalendarNotificationTrigger)
Report	ImageRenderer to PDF, shared with ShareLink
Version control	Git and GitHub

SwiftData models follow CloudKit rules: every property has a default, no unique constraints, relationships are optional with an inverse, and enums are stored as raw values.

Project structure
Kalima/
├── App/          App entry point and ModelContainer setup
├── Models/       Child, WordEntry, DayCompletion, RoutineSetting, levels
├── ViewModels/   Today, Journal, AddEntry, Progress, Report, Onboarding, Settings
├── Views/        SwiftUI screens
├── Services/     PhraseLibrary (content), NotificationService
└── Theme/        Colors, button style, UIKit appearance

The Xcode project and some type names still use the working name "Kalima". The product name is Rifqa.

Accessibility
VoiceOver labels, hints, headings, and selected-state traits on all main screens.
Dynamic Type support, with scalable sizes for large numbers and titles.
Reduce Motion is respected on the welcome and celebration screens.
Text contrast is 7:1 or higher against the app's backgrounds (WCAG AAA). Selection never depends on color alone.
Right-to-left layout, Arabic interface.
Privacy
No account, no analytics, no third-party SDKs.
Data is stored on the device and synced through the user's private iCloud database.
Reminders are local notifications. Nothing leaves the device except through the user's own iCloud and the PDF the user chooses to share.
Content and safety

Rifqa is not a diagnostic or assessment tool and does not compare children. The language content follows the principles in a guide from a speech-language specialist: natural models from the parent, accepting gestures and silence, and no testing questions or commands to the child.

Some content is still a draft pending specialist review: the gesture/sound/picture phrases, the 12 additional cards, the level-suggestion rule, and the scientific references.

Run the app
Open Kalima.xcodeproj in Xcode 16 or later.
Select an iPhone simulator or a connected iPhone (iOS 17+).
Press ⌘R.

To test iCloud sync on a device: sign in to iCloud on the device and use a development team with the iCloud (CloudKit) capability enabled.

Status
[x] Daily Routine Prompt
[x] Word Journal with progress and PDF report
[x] Communication levels and onboarding
[x] Accessibility pass
[ ] TestFlight build and usability testing
[ ] Improve one feature based on testing
[ ] Essential-communication panel and the mother's quick log
[ ] Specialist review of the draft content
Team

Team 14, Apple Developer Academy.
