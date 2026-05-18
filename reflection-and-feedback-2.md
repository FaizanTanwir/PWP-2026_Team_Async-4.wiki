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

## Student name: ATIF BASHIR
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

- Currently there is no token refreshing mechanism. Laravel Sanctum tokens do not automatically expire in our current setup. Adding some expiry and token refreshing mechanism would enhance the security.

- We should have a proper CI/CD pipeline. Currently we are doing it manually. CI/CD pipeline would make sure no untested code goes to deployment.

- Pagination should have been added when displaying sentences within a unit. Currently all the sentences within a unit are returned which is not efficient.

- We should have version controlled the architecture diagram in a format like draw.io xml so that it was in sync with the docker compose configuration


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


- Authentication should have been implemented right before working on any resource. As a result of this, we had to redo a lot of already done work to make sure authentication is implemented. Had to update test cases as well.

- Inline code documentation should have been done. I was always under the impression that the tests are substitute for the documentation. When the code changes, I only have to change the tests and code and save time and hassle of changing the comments. Our D3 evaluation lost the full documentation point because inline documentation was absent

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

- I loved the part related to Dockerization. How easy it was to set everything up on all the team memeber's machines without installing anything extra. This helped a seamless contribution among the group members. Our group was using a variety of OS ranging from Windows 10,11 to Kali Linux.

- I really liked setting up LibreTranslate efficiently. Initially we didn't read the whole documentation and we tried loading all the language models. It caused my laptop to crash as it was taking more than 10GB of RAM. I am using linux so I didn't remember that I had enabled the docker daemons to start on boot AND the libretranslate service's restart policy was `unless-stopped`. So I got into a pickle as my linux machine would start normally but the display drivers wouldn't load as all the RAM was taken by libretranslate. I learned some new things when I ran into this issue. Had to open the terminal and undo what I just did.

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

- The course was great. Covered the whole journey of api creation from the idealization to the deployment. The deliverables were nicely designed as each one was achieving a considerable milestone in the process.

- One improvement I would suggest is to have some sort of a tutorial, readme or intro guide for the users who are using CSC platform for the very first time. I would really like to see some blogs which are directed towards the first time users of CSC. I tried my best to get hold of it, but it was very confusing for me.

---

# Use of AI

**AI is forbidden in this section**
