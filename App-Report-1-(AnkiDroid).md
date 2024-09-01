# 1. AnkiDroid description

## General description :ledger:
Anki is a program that makes remembering things easy. Because using Anki is much more efficient than conventional study methods, you can both decrease the time you spend studying and increase the amount of things you learn.
<br>
It helps you memorize things by automatically repeating them across increasing intervals based on your responses, with no need for you to keep track of what to study or when to study it. You create notes (or download shared decks) with content you need to memorize, and the scheduler will make sure you see the content when you need to. Here you can learn different topics like:

Anyone who needs to remember things in their daily life can benefit from Anki. Since this program is content agnostic and supports images, audio, videos and scientific notation (via LaTeX), the possibilities are endless. With Anki you can, for example:

- learn a language :globe_with_meridians:
- study for medical and law exams  :books:
- memorize people's names and faces :man:
- review geography :mount_fuji:
- remember long poems very well :page_with_curl:
- practice guitar chords :guitar:
- and many other possibilities !!


There are two simple concepts behind Anki: ***active recall testing*** and ***spaced repetition***. Understanding how they work can make you a more effective learner.
But, what are those concepts? Well, here are the answers.

- The ***active recall*** is a study method that flips the original way of learning on its head. Active recall involves taking a topic you wish to learn, creating questions based on that topic, and then repeatedly testing yourself on those questions. By forcing your brain to retrieve the information, it ensures that you actively learn it instead of passively reading it. 

- The ***spaced repetition*** technique is a scientifically proven method that involves reviewing information at closer intervals, boosting your memory, and making it less likely you’ll forget everything. Studies show it can significantly improve learning and reduce the time spent studying. 

## Key concepts :key:
### Cards :page_facing_up:
A question and answer pair is called a **card**. This is based on a paper card with a question on one side and the answer on the back. In Anki, a card does not actually look like a physical card, and when it shows you the answer to the question remains visible by default. For example, if you are studying basic chemistry, you may see a question like:

`Q: Chemical symbol for Oxygen?`

After thinking about it for a moment, and deciding that the answer is O, you click the show answer button, and Anki shows you the following:

`Q: Chemical symbol for Oxygen?` <br>
`A: O`

After checking if you answered correctly, you will have to tell Anki how well you remembered the answer, and Anki will determine a date when it will show you the question again.

### Decks :blue_book:

A deck is a group of cards. You can put cards in different decks to study only specific parts of your card collection, as opposed to having to study them all at once. Each deck can have different settings, such as how many new cards it will show you each day, or how long you will have to wait until cards are shown again.

Decks can contain other decks, which allows you to arrange decks like a tree. Anki uses the “::” symbols to show different levels. A deck named “Chinese::Hanzi” refers to a “Hanzi” deck, which is part of a “Chinese” deck. If you select “Hanzi”, then only the cards in the Hanzi deck will be displayed. If you select “Chinese”, then all cards in the Chinese deck, including the cards in the Hanzi deck, will be displayed.

Decks that have been nested under another deck (that is, that have at least one “::” in their names) are usually called sub-decks, and first-level decks (decks without “::” in their names) are usually called super-decks or parent decks.

### Notes & Fields :pencil2:
When you are creating cards, it is generally desirable to be able to create more than one type of card using the same information. For example, if you are learning French and you want to learn that the word “bonjour” means “hello”, you may want to create one card that shows you the word “bonjour” and asks you to remember its English translation (“hello”), and another card that shows you the word “hello” and asks you to remember the French translation “bonjour”. One card tests your ability to recognize the foreign word, and the other card tests your ability to produce the word.

Anki allows you to divide the content of your cards into separate pieces of information. You can tell Anki which pieces of information you want on each card, and Anki will take care of creating the cards for you, plus it will update them all if you make any future edits.

### Card Types :memo:

In order for Anki to create cards based on our notes, we need to give it a blueprint that says which fields should be displayed on the front or back of each card. This blueprint is called a 'card type'. Each type of note can have one or more card types; when you add a note, Anki will create one card for each card type.

Each card type has two 'templates', one for the question and one for the answer. In the above French example, we wanted the recognition card to look like this:

`Q: Bonjour` <br>
`A: Hello`<br>
   `Page #12`<br>
To do this, we can set the question and answer templates to:

`Q: {{French}}` <br>
`A: {{English}} <br>` <br>
   `Page #{{Page}}`

By surrounding a field name in double curly brackets, we tell Anki to replace that section with the actual information in the field. Anything not surrounded by curly brackets remains the same on each card. (For instance, we don’t have to type “Page #” into the Page field when adding material – it’s added automatically to every card.)

### Note Types :black_nib:
Anki allows you to create different types of notes for different material. Each type of note has its own set of fields and card types. It’s a good idea to create a separate note type for each broad topic you’re studying. In the above French example, we might create a note type called “French” for that. If we wanted to learn capital cities, we could create a separate note type for that as well, with fields such as “Country” and “Capital City”.

When Anki checks for duplicates, it only compares other notes of the same type. Thus if you add a capital city called “Orange” using the capital city note type, you won’t see a duplicate message when it comes time to learn how to say “orange” in French.

When you create a new collection, Anki automatically adds some standard note types to it. These note types are provided to make Anki easier for new users, but in the long run it’s recommended you define your own note types for the content you are learning. The standard note types are as follows:

- Basic: Has Front and Back fields, and will create one card. Text you enter in Front will appear on the front of the card, and text you enter in Back will appear on the back of the card.

    - Basic (and reversed card): Creates two cards for the text you enter: one from front→back and one from back→front.

    - Basic (optional reversed card): This is a front→back card, and optionally a back→front card. To do this, it has a third field called “Add Reverse.” If you enter any text into that field, a reverse card will be created.

    - Basic (type in the answer): This is essentially Basic, with an extra text box on the front where you can type your answer in, after flipping to the back your input would be checked and compared with the answer.

    - Cloze: A note type which makes it easy to select text and turn it into a cloze deletion (e.g., “Man landed on the moon in […​]” → “Man landed on the moon in 1969”).

    - Image Occlusion: Like the cloze notetype, but it works with images instead of text, which is especially useful when studying material that heavily relies on images, such as anatomy, geography, and more.

### Collection :notebook_with_decorative_cover:
Your 'collection' is all the material stored in Anki – your cards, notes, decks, note types, deck options, and so on.



## Revenue Model

## Downloads



## 2. Repository description
**Repository link:** https://github.com/ankidroid/Anki-Android

### Languages used

### Commits

### Lines of code
## 3. Business Questions
### Type 2 Business Questions

#### Question 1: At what time of day do users most frequently engage in study sessions?
- **Data Source:** User activity logs, including timestamps of study session starts.
- **Display:** A heatmap in the app's statistics section showing peak study times, with a suggestion for the user's optimal study time based on their past behavior.

#### Question 2: Which card types (text, image, audio) have the highest retention rates across all users?
- **Data Source:** Card review history, including card type and retention success.
- **Display:** A breakdown of retention rates by card type in the deck creation interface, encouraging users to incorporate high-retention card types.

### Type 5/* Business Question

#### Question: How does the adoption rate of new features correlate with both user satisfaction and app store ratings?
- **Data Source:** Feature usage logs, in-app satisfaction surveys, and app store rating data.
- **Benefit:** Helps prioritize feature development and allocate resources to areas that most impact user satisfaction and public perception, potentially improving user retention and acquisition.
