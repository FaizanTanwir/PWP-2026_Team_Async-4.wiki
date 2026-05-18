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

- There are no *soft deletes* on critical tables. When we delet a Unit it cascades and permanently removes all Sentences, Words,
and pivot records under it. Implementing Laravel's SoftDeletes on Units and
Sentences would allow accidental deletions to be recovered, and would preserve
historical Submission records that reference deleted content.

- Test coverage should be brought to 98%+. I don't accept the current testing setup as important classes like Word, Sentence, Unit, Course, Language etc do not have their own unit tests. I would prefer if we have a separate folder in unit test for `Models` to make sure that these critical classes are instantiated properly.

- Showing the progress of a student in a specific course would have been a great feature. Overall accuracy per unit, accuracy trend over time, and a comparison of the student's accuracy against the class average would have made the API client more resourceful.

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


- The sentence_word relationship taught me the difference between knowing a concept and applying it. Many-to-many with a pivot table is a standard database pattern. But in D2, we implemented it with a SentenceWord model class, which was unnecessary and introduced complexity. Laravel's belongsToMany() with a plain pivot table is both simpler and more correct. The lesson learned was: "know your framework's conventions."

- As we had to pivot from Nestjs to Laravel half-way through the course, I would like to spend more time in researching and prototyping before fully committing to a technology. If we had prototyped the main functionality in nestjs before committing to it, we would have not lost so much time and energy on building something which we had to abandon after D4.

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

- The feedback was the most valuable aspect of the project. I am not from Computer Science background so all I knew was what I learned on my own from Youtube and blogs. In the feedback sessions, I understood how a milestone is evaluated, what important questions need to be asked after we are done with a milestone and also we should look for other alternatives and see if they are efficient.

- For me the most difficult part was the confusion between "endpoints" and
"resources." It took until D3 feedback to fully understand that `/languages` is a resource (a noun you manipulate), not an endpoint that triggers a function.

- I for the first time saw how documentation happens within the code. Previously I used to read Swagger API docs and thought it might be some manual work. But Scramble in Laravel showed how API docs are generated dynamically.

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

- For me the course bridged a lot of gaps in my understanding of how the APIs are created and used. Going from discussions to finally deploying the api and then being able to access it over the internet was a happy moment for me as it showed we learned and achieved something.

- I would suggest that there should be additional reading material and additional exercise tasks especially around the topics of D3 and D4. It would improve understanding of students like myself who are self taught.

---

# Use of AI

**AI is forbidden in this section**
