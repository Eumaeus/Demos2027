I have created a GitHub repository at <https://github.com/Eumaeus/Demos2027>.

This is the product of work I did in 2015.

The project was to write about Classical Athenian Democracy, with (ideally) every positive assertion matched with a citation to ancient evidence.

It relied on the texts provided by the Perseus Project (<https://www.perseus.tufts.edu/hopper/>).

It was based on XML files, managed using Apache Cocoon and a variety of XSLT scripts. 

At some point I used some process (I forget what) to convert some of those XML files into human-readable PDFs via Adobe Acrobat.

I am coming back to this project now, since I am about to teach a course on Athenian Democracy to a class of general education students. Some have studied Greek, but most have not. I am, quite frankly, uncertain as to how to organize this course. I do *not* intend to rely solely on my own writing of 12 years ago. 

I plan to use this existing Dēmos data, and also some of Plutarch's *Lives*, Aristotle's *Constitution of the Athenians*, and *Athenian Democracy: A Sourcebook (Bloomsbury Sources in Ancient History)* (ISBN 978-1441147769).

## Pedagogical Goals

- I would like my students to have an understanding of how the Athenians arrived at "democracy" as their ruling principal.
- I would like my students to understand in some detail how "democracy" worked in practice.
	- They should have some specific details and fun stories that might serve as anecdotes or examples for them, as they pursue various careers in the future.
- I would like my students to understand, in detail, ways in which Athenian Democracy failed to serve well the people of Athens.
- I *do not* want to tie this class to current American politics. I want *assiduously to avoid* doing this. 
	- If the course is successful, they will understand current American politics better.
	- But it is not my job to be political.
- Toward the above end, I think that the Council, Assembly, Court of the Areopagus, Archons, and Lawcourts *could* be extremely enlightening and thought-provoking for young Americans. (But I am not sure how to do this.)
- I am working with this schedule:
	- ???
- I need to grade them based on something. I like to assign grades based on, "Did you do what I asked you to do?"
	- Generally, this is in the form of reading-quizzes, via Moodle, with fill-in-the-blank questions directly and literally based on assigned readings. The idea is to give them credit, easily, for having done the reading. A secondary function can be to direct their attention to important points in the reading.
	- For a final exam, I intend to give a take-home, open-book, essay exam that will invite them to speak from their personal background and personal professional intentions. They can use AI as well as I can, so I am interested in forcing them to *reflect*, rather than to *remember*.

## Technical Request:

- Take the existing XML data for Dēmos and make an attractive HTML website, self-contained HTML/CSS/JS, in which each citation to an ancient source can be resolved, in Greek and English, upon demand.
	- This need not reproduce the entirety of each ancient source cited, only the relevant, cited, passages, in English.
	- The Greek (or Latin) is optional, but would be cool. Some UI option to see English, or Greek, or both, would be terrific.
- Based on the existing XML data, create a pipeline for modern XeLaTeX transformations of articles into PDFs. 
	- Perhaps the article, like the existing PDFs, but with an appendix of the cited passages, in Greek and English.
	- This is a low priority.

This is the big picture. Can you help with this? And how should we proceed?