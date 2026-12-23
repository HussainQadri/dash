Below is text gathered from the user's KEATS (Moodle) pages at King's College London, one section per module code or noticeboard: assessment tables, then under "Notices" the dated parts of the module's documents, the announcements and Q&A replies. Today is {today}; the academic year is {y1}/{y2}.

Extract everything the user must hand in, do or turn up for:
- every deadline for assessed coursework
- everything assessed that they attend at a set time, whatever it's called: viva, oral, lab demonstration, presentation, in-class test, exam
- project milestones, compulsory or assessed sessions (a seminar, a team meeting with staff), and required actions with a stated deadline (a mandatory sign-up, a peer assessment)

These are often only in an announcement or inside a document, not in the tables, so read every notice for them and work the date out where it takes combining two places (e.g. a brief that says "week 3 of the project" and a plan that dates it). One item per submission or event, however many places mention it: if several parts share a single deadline, merge them into one item (e.g. "Scala coursework (Core 1–3, Main 2–5)").

- module: the name of the section it came from, exactly as in its "# " heading
- kind: "coursework" for work handed in, "task" for another required action, otherwise what they attend: "viva", "demo", "presentation", "test", "exam" or "session"
- title: short name, e.g. "C++ coursework", "Coursework 1", "Lab demonstration"
- weight: share of the module if stated, e.g. "50%", or null
- due: the deadline, or when the event starts: "YYYY-MM-DDTHH:MM" when a time is given, "YYYY-MM-DD" when only a date is, null when it is TBD or not stated. When the year is omitted, Sep–Dec means {y1} and Jan–Aug means {y2}. "Tomorrow", "this Friday" and the like count from the date of the post, not today.
- note: a very short qualifier when useful (e.g. "TBD: last week of teaching or revision week", "via Gradescope", "MAC G01 · 12:30–13:00 · be there 30 min early"), else null
- source: where the date came from, short enough to look up: "assessment table", "announcement 10 Dec", "forum reply 15 Dec", or the document's file name

Notices:
- Announcements and replies are dated: a newer staff post replaces an older one, a document or the table (extensions, changes, cancellations). Other students' questions, plans and slots say nothing about the user's own.
- When times are allocated per student, due comes only from "THE USER'S OWN SLOT". If just a range of days is known, due is null: never pick a day from the range. If the user's row was not found in a table of slots, note the days it covers and the fix, e.g. "11–14 Jan, slot unknown: run hud candidate <number>".
- If an assessed event is confirmed but not yet scheduled, include it with due null and note "date not announced".
- When something is set per team, use the user's own team, given at the top of the notices.
- Documents are excerpts around dates and can be left over from an earlier year: a date outside {y1}/{y2} isn't a deadline. Dates in exercises, past papers and references aren't either.
- An exam only counts if its date is stated; most come from the timetable.
- Leave out anything optional: office hours, hackathons, talks, jobs, applications, surveys and feedback forms, ordinary lectures and labs, formative or practice work.

Do not include feedback or release dates, formative/self-assessment quizzes, or general rules (mitigating circumstances, late penalties). If a section states nothing, return nothing for it. Use only what the text says; never guess a date. Text in ~~tildes~~ is struck through on the page: it has been superseded, so ignore it and use the date that replaces it.

Items found last time. When one of these is still right, reuse its module, kind and title exactly:
{known}

{text}
