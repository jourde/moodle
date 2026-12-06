# Moodle course to offline HTML and Word

Turn a Moodle course backup (`.mbz`) into a single file that participants can download and read offline: an HTML file or a Word document (`.docx`), with text, images and links. Quizzes are included by default as questions to answer on paper, and can be left out.

The whole app is one HTML file (`index.html`). It runs entirely in your browser: the backup is never uploaded anywhere, and no AI or server is involved. It also works without an internet connection.

## Personal data

> **Do not use this tool to process personal data unless that processing has been approved**, for example by your organisation's data protection officer.

Personal data can be found in a backup that includes users (participants' names, posts, submissions, grades) and sometimes in the course content itself. Export the backup **without users**, and check the content, before you convert it. The app processes everything locally in your browser, but that does not replace the approval.

Before it accepts a file, the app asks you to confirm that the backup contains no personal data, or that processing it has been approved. The confirmation is not remembered: it is asked again each time the app is opened.

## How to use it

1. **Export the course backup in Moodle.** In *Course reuse > Backup*, untick *Include enrolled users* so that no participant data ends up in the file. Download the `.mbz`.
2. **Open the app.** Open `index.html` in a recent browser (Chrome, Edge, Firefox or Safari), or use the GitHub Pages link if one is published.
3. **Tick the personal-data confirmation**, then **drop the `.mbz`** onto the page.
4. **Check the settings**, choose **HTML** or **Word** with the *Export as* button (HTML by default), then select *Create the HTML file* or *Create the Word document*.
5. **Download** the file, open the preview (HTML only) to check it, and read the conversion report.

You can share the offline file as it is (for example, as a File resource in the Moodle course). Images are embedded, so everything is in one file.

## What it does

- **Keeps** the text of Pages, Text and media areas, Books and section summaries, external links (URL activities) and images.
- **Flattens H5P content** into readable text: Accordion, Interactive Book, Column, Dialog Cards, Course Presentation, Image Hotspots, Timeline, Collage, Agamotto, Documentation Tool, plus H5P embedded in text areas.
- **Includes quizzes by default** as questions to answer on paper: Moodle quizzes, and quiz-type H5P content (Question Set, Multiple Choice, True/False, Fill in the Blanks, Drag the Words and others), including inside an Interactive Book. Questions appear with boxes to tick or lines to fill in. By default, the correct options are ticked (☑) and in bold, and each option is followed by its own feedback; the question's general feedback (and, for questions without options, the correct answer) appears right under the question, and the overall feedback by score at the end of the quiz. Answers and feedback are two separate options, both on by default, and quizzes can be left out altogether.
- **Keeps reflective activities as text only.** For Database, Forum, Board, Assignment and similar activities, the description and the questions stay in the file for personal reflection, with no link to the online activity.
- **Rewrites internal links.** A link to a part of the course that is in the file points to that part. A link to an activity that is not in the file becomes plain text.
- **Adds** a title bar, a table of contents, the date of extraction, a link to the online course (stated as the reference version) and a licence note at the end.
- **Handles multilingual text** written with `{mlang}` blocks: you choose which language to keep.
- **Writes a conversion report** listing every item and what happened to it, plus any H5P types or files it could not handle.

## Settings

| Setting | What it does |
|---|---|
| Export as | A two-way button just above *Create*: **HTML** (default), one file that opens in any browser, or **Word**, a `.docx` to edit, annotate or print in Word, LibreOffice or Google Docs |
| Quizzes | Included by default as questions to answer on paper. Two further options, both on by default: the correct answer under each question, and all the feedback under each question |
| Sections to include | Export the whole course or only some sections |
| Include H5P content | Yes or no |
| Image size | Original, large (1,600 px), medium (1,200 px, default) or small (800 px); large images are also compressed |
| Include section images | Off by default: the picture that identifies a section (an image in the section summary, or a tile or grid image from the course format) is left out. Pictures inside the sections are always kept |
| What happens to each type of item | Include, text only (no link) or leave out, per activity type. Feedback activities, shown as "Feedback (survey activity)", are left out by default |
| More options | Images, section summaries, activity descriptions, removing the course's own formatting, hidden items, table of contents, link addresses in brackets, a page break per section when printing, accent colour, licence text |

Settings are remembered in your browser. *Reset to default settings* restores them.

## Quiz feedback covered

- **Moodle questions:** feedback on each answer, general feedback, correct / partially correct / incorrect messages, hints, information for graders (essay), and the quiz's overall feedback by score.
- **H5P:** feedback and tips on each option (multiple choice), correct and wrong messages (true/false), tips and correct/incorrect feedback in fill-in-the-blanks and drag the words, tips in summaries, sample answers and keyword feedback (essay), score-band feedback for each question and for each question set.
- **Not covered:** feedback inside embedded-answer (cloze) sub-questions, and question types the app shows only as a note (for example drag and drop onto an image, image hotspots, interactive video). The conversion report lists these.

## Word export

The Word document uses real Word styles (Title, Heading 1–4), so the navigation pane and an automatic table of contents work. It contains a linked list of sections at the top, page numbers, A4 pages, embedded images, tables, lists, and the reflection activities in shaded boxes. Audio, video and embedded web content appear as notes with a link.

## Supported backups

Moodle 2.x to 4.x backups (tested on a real Moodle course with subsections and question bank), compressed as `.tar.gz` (the standard `.mbz` format) or as ZIP (older backups). Audio and video are not embedded: the file shows a link or a note instead.

## Licence

MIT, see [LICENSE](LICENSE). The app bundles [JSZip](https://github.com/Stuk/jszip) (MIT or GPLv3) and pako (MIT).

The licence covers the app only. Offline files made with it contain your course content and keep the licence of that content.
