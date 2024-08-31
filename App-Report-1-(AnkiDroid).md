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

### Note Types :black_nib:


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
