# Reading books and PDFs

<img src="https://raw.githubusercontent.com/AnRomanianGuy/Klover-Kavita-Android/main/docs/media/reader-epub.gif" alt="Reading an EPUB in Klover" width="260">

## EPUB
Klover draws EPUB text itself (it does not use a web view), in pages, with columns: one on a phone, two on a foldable or a wide
screen.

- **Turn pages** by swiping or tapping the edges, like the comic reader. Tap the middle for the controls.
- **Contents:** the list icon opens the table of contents; links inside the book and to other sections work.
- **Text options** (Settings, Reader, Books): typeface (serif, sans, mono), size, line spacing, margins, justified text,
  hyphenation, paragraph spacing, first-line indent, and the page colour (*App*, *Paper*, *Sepia*, *Dark*, *Black*).
- **Long-press a word** to start reading aloud from there.
- The bar at the bottom shows where you are ("Section 2 of 6 - 1 / 3") and the **time left in the book**, see
  [[Reading Stats and Time Left]].

What the reader does not do (yet): tables are shown as plain paragraphs, SVG pictures are not drawn, and a book's own stylesheet
only changes the basics (italics, bold, small print, centring, hidden bits).

## Read aloud
Uses your phone's own text-to-speech voice. The current sentence is highlighted, the page follows the voice, and you can change
the speed and set a sleep timer. The time-left pill then shows how long the voice has left.

## PDF
PDFs use Android's own renderer. Page turning, zoom and the controls work as in the comic reader. Zooming a lot on a PDF looks
soft, because pages are drawn at a fixed resolution (it is on the roadmap).

See also [[Downloads and Offline]] for reading books without a connection.
