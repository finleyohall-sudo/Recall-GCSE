[README.md](https://github.com/user-attachments/files/36453193/README.md)
# Recall GCSE

A standalone GCSE revision prototype. Open `index.html` in a modern browser; it does not need an install, account or build step.

## What is in this prototype

- 1,366 concise built-in flashcards across Biology, Chemistry, Physics, Maths, English Language, English Literature, Geography, History, Computer Science and French. Decks are no longer capped at 100 cards.
- Each built-in topic has at least six cards after closely related topic labels are combined; card counts vary with the available material.
- Two ways to revise each card: flip to reveal the summary, or answer a multiple-choice question first. Multiple choice has Easy (3 options), Standard (4) and Challenge (5) settings; Challenge is the default and favours closely matched answers from the same topic.
- A French present-tense -er verb table with separate, direct prompts for each subject ending and a six-ending summary card.
- Search, saved cards, a needs-practice list, study progress, a daily goal, custom subjects and personal cards.
- An exam-practice section with 30 guided original practice questions per subject (300 total), answer space, topic filtering, suggested marking points and self-marking.
- Official past-paper links for AQA, Pearson Edexcel, OCR, WJEC / Eduqas and CCEA. “Mixed / not sure” shows all five link groups.
- A card-request form that saves a copyable brief on this device.
- A test planner with subject, date and notes, a countdown on the overview, and a one-click route into that subject's cards.
- Light and dark themes, festive tinsel, Halloween ghosts, ocean and lavender looks; responsive desktop and phone layouts.
- A Capacitor iOS starter in `app-store/`, with an offline web bundle, a privacy page, an app-icon design source and steps for generating the native Xcode project on a Mac. It is a starter, not a signed iOS app or an App Store submission.

## Content and sources

The built-in cards and guided practice questions are original summaries and short-answer prompts informed by selected official AQA specifications and common GCSE concepts. They are not copied from past papers. The board setting changes which official paper links are shown; it does not convert the content into another board’s specification. Check your own specification and subject options with your teacher.

English Literature texts, History units, Geography case studies and other course choices depend on what a school teaches. Those can be tailored once the student supplies their options. Use official exam-board papers and mark schemes for board-specific practice.

## Requests and storage

Card requests, custom cards, saved cards, themes, board choice, test dates and progress are stored in local browser storage. Requests are not sent to a person or AI service and do not automatically generate cards in this offline prototype. A copyable request brief is provided so a student can share the exact topic and type of deck they want.

There is no account or cloud sync. Clearing browser storage removes this data. To make requests shared between students, the request form needs a server endpoint and database; see [PUBLISHING.md](PUBLISHING.md).

## Publish or sell it

For the steps from a private prototype to a public site with shared requests or paid access, read [PUBLISHING.md](PUBLISHING.md). The current files are static and ready to host, but they do not yet include a shared request inbox, user accounts or payment access control.
