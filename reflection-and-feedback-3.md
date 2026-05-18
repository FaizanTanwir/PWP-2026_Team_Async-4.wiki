# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name: MUHAMMAD BILAL
---



:pencil2: *Write the name of the student that wrote this section*

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

The database has good normalization but lacks *soft deletes* on critical tables.
Currently, deleting a Unit cascades and permanently removes all Sentences, Words,
and pivot records under it. Implementing Laravel's SoftDeletes on Units and
Sentences would allow accidental deletions to be recovered, and would preserve
historical Submission records that reference deleted content.

Test coverage should be brought to 98%+ before the final evaluation. Specifically,
the Words endpoints currently lack dedicated feature tests. Tests should cover:
correct 422 responses for each validation rule failure, 403 responses when a student
attempts teacher operations, and cascade behavior on deletion.

A student-facing *progress dashboard* would be the most valuable frontend addition:
aggregate accuracy per unit, accuracy trend over time (Day.js for formatting, recharts
or D3 for visualization), and a comparison of the student's accuracy against the
class average — all derivable from existing Submission data.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


The sentence_word relationship taught me the difference between knowing a concept and
applying it. Many-to-many with a pivot table is a standard database pattern; I knew
it abstractly. But in D2, we implemented it with a SentenceWord model class, which
was unnecessary and introduced complexity. Laravel's belongsToMany() with a plain
pivot table is both simpler and more correct. The lesson was: "know your framework's
conventions."

I would also invest earlier in database factories and seeders. Realistic test data
(multiple courses, units, sentences with words and submissions across multiple users)
makes testing much more meaningful. Seeding an empty database with one of each resource
type reveals far fewer bugs than seeding realistic volumes.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

The feedback cycle across deliverables was the most valuable aspect of the project
format. Each meeting gave specific, actionable points. The second meeting's feedback
on the sentence_word relationship was technically correct and pushed us to understand
Eloquent pivot behavior properly, which later made implementing the quiz logic simpler.

The most difficult part was the early conceptual confusion between "endpoints" and
"resources." It took until D3 feedback to fully internalize that `/languages` is a
resource (a noun you manipulate), not an endpoint that triggers a function. Once that
shift happened, the rest of the API design followed naturally.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

The course has excellent alignment between theory (REST constraints) and practice
(building an actual API across four deliverables with a real frontend and deployed
service). Few courses bridge the theory-practice gap this well.

A suggestion: add a brief session on common API anti-patterns (verb-based URLs,
server-side session state, fat controllers) before D3. Understanding what not to
do is often more actionable than understanding what to do, especially for developers
who have only built MVC web apps before this course.

---

# Use of AI

**AI is forbidden in this section**
