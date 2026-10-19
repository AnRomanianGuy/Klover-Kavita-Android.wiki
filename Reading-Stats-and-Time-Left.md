# Reading stats and time left

<img src="https://raw.githubusercontent.com/AnRomanianGuy/Klover-Kavita-Android/main/docs/media/time-left.gif" alt="The time left pill and the streak chip in the reader" width="260">

## Time left
In the reader's bottom bar a pill says how long is left in the chapter (comics, PDF) or in the whole book (EPUB).

How it works, in plain words:
- Klover keeps **your pace for each kind of content** (manga, comics, webtoons, PDF, text, novels), then adjusts it for the series
  you are in and for how this sitting is going.
- A page flicked past, a long pause, or leaving the app mid-page is not counted as reading speed.
- For books, it starts from the server's word count and corrects it as it sees how long the sections really are. A downloaded book
  is known in full, so its estimate is exact from the first page.
- It **checks its own guesses** against how long chapters really took. Until it has earned your trust it shows a **range** such as
  "3-8 min" instead of pretending to be exact; the "~" appears when it has been right often enough.
- The number counts down steadily as you read instead of jumping around.

*About* screen, *Reading estimate* card: how accurate it has been, overall and per kind of content.

## Streak
A day counts after **one minute of reading**. The chip in the reader shows your streak, and counts down the seconds left if today is
still open. It celebrates when you earn the day.

## Stats and goal
The stats screen (from Home) shows time per day, pages, chapters, best streak and more. You can set a **weekly goal**: off, 60,
120 or 300 minutes.

## The clover garden
<img src="https://raw.githubusercontent.com/AnRomanianGuy/Klover-Kavita-Android/main/docs/media/garden.gif" alt="The clover garden" width="260">

Every chapter you finish grows a clover. Three leaves are common, four are lucky, five are rare and glow gold. Luck is chance, with
a pity counter so a four always turns up after 15 chapters without one, and a five after 55. A chapter you only flick through to
the last page is listed as *Skimmed* and grows nothing. There are twelve badges to earn.

The garden, badges and weekly goal can be switched off together (Settings, Account).

## Incognito
In incognito nothing is recorded: no progress, no stats, no streak, and the estimate learns nothing, including from books you
download while it is on. See [[Profiles and Privacy]].
