![](https://raw.githubusercontent.com/SWE-Lab/Smart_LMS/main/screenshot/Loading.png)
<center style="font-size:60px;font-family:Righteous;">
**<big>SMART LIBRARY MANAGEMENT</big>**
</center>
<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">
**GROUP INFO**
</h2>

\==

| **Member Names**       | **Roll No.** |
| ---------------------- | ------------ |
| **Debanjan Dhar**      | **123**      |
| **Budhaditya Sarkar**  | **125**      |
| **Aniket Das**         | **159**      |
| **Angshuman Sengupta** | **160**      |
|                        |              |

\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">
**PROBLEM STATEMENT**
</h2>

\== <em>Borrower needs to wait for long in queue to get a book issued,
even the librarian has to work continuously and efficiently to manage
these long queues and therefore human error and probabilistic issues
arise and sometimes creating a chaos.</em>
\==
<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">
**SOLUTION STATEMENT**
</h2>
\== <em>Implementation of parallel issuing of books using book id and
scanners to implement the same procedure in a self help fashion reducing
the functionality of the librarian (ending the human error).</em> ==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**USE CASE DIAGRAM**

</h2>

\== \[\[<File:UML> diagram.jpg|center|850px|

<center>

<b><big>Use Case Diagram</big></b>

</center>

\]\] ==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**USE CASE DESCRIPTION**

</h2>

\==

| Details                                                                              | Author                 |
| ------------------------------------------------------------------------------------ | ---------------------- |
| [**Register New User**](https://softwareengteam.page.link/6BG2)                      | **Debanjan Dhar**      |
| [**Login User**](https://softwareengteam.page.link/Zi7X)                             | **Aniket Das**         |
| [**Book Manager**](https://softwareengteam.page.link/BookManager)                    | **Budhaditya Sarkar**  |
| [**Member Manager(Member)**](https://softwareengteam.page.link/MemberManager_mem)    | **Angshuman Sengupta** |
| [**Member Manager(Librarian)**](https://softwareengteam.page.link/MemberManager_Lib) | **Angshuman Sengupta** |
| [**Logout**](https://softwareengteam.page.link/1srt)                                 | **Aniket Das**         |

\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**DOMAIN DICTIONARY**

</h2>

\==

<table>
<thead>
<tr class="header">
<th><p>Terms</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><center>
<p><strong>Actor</strong></p>
</center></td>
<td><p>In the Library Management System users/actors are: Library Members and Librarian.</p></td>
</tr>
<tr class="even">
<td><center>
<p><strong>Register</strong></p>
</center></td>
<td><p>This use case allows a User to register as a member of the Library Management System</p></td>
</tr>
<tr class="odd">
<td><center>
<p><strong>Login</strong></p>
</center></td>
<td><p>This use case describes how a user logs into the System. The actors involved in this use case are Library Member/Librarian.</p></td>
</tr>
<tr class="even">
<td><center>
<p><strong>Librarian</strong></p>
</center></td>
<td><p>A librarian is a person who works professionally in a library, providing access to information and sometimes social or technical programming to users. In addition, librarians provide instruction on information literacy to users.</p></td>
</tr>
<tr class="odd">
<td><center>
<p><strong>Issue Books</strong></p>
</center></td>
<td><p>This system allows the library members to issue books according to their requirements provided that the book is available in the library.</p></td>
</tr>
<tr class="even">
<td><center>
<p><strong>Return Books</strong></p>
</center></td>
<td><p>This system allows the members to return back the book they had issued previously.</p></td>
</tr>
<tr class="odd">
<td><center>
<p><strong>Fine</strong></p>
</center></td>
<td><p>Extra amount received for the late return of the book.</p></td>
</tr>
</tbody>
</table>

\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**UI DESIGN**

</h2>

\==

LoadingScreen.png|===== Loading Screen ===== Register⁄Login.png|=====
Login / Register Screen ===== Login12.png|===== Login Screen =====
Create New Account.png|===== Create New Account ===== Profile.png|=====
Members Profile ===== Profile Librarian.png|===== Librarian Profile
===== Borrow Book.png|===== Borrow Books ===== Payment Details.png|=====
Member Payment Detalis ===== Payment Details1.png|===== Librarian
Payment Detalis ===== Member Details.png|===== Member Details ===== Book
Details.png|===== Book Details ===== Add New Book.png|===== Add New Book
=====

\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**SOFTWARE REQUIRMENTS SPECIFICATION (SRS)**

</h2>

\==

1.  [SRS v1](https://softwareengteam.page.link/srs)
2.  [Functional
    Requirements](https://softwareengteam.page.link/functionalreq)

\==

<h2 style="padding:0px;background-color:#1f242a;color:#a9e031;text-align:center;">

**DATA FLOW DIAGRAM (DFD)**

</h2>

\==

0 Level Diagram.png|===== Level 0 ===== Level 1 upd2.png|===== Level 1
===== Lev 2 DFD.png|===== Level 2 =====

\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**CLASS DIAGRAM**

</h2>

\== <b>Class Diagram </b>  
\[\[[File:ClassDiagram3.png|900px](File:ClassDiagram3.png%7C900px)|

<center>

<b>Class Diagram

</center>

</b>|frameless|center\]\] ==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**SEQUENCE DIAGRAM**

</h2>

\==

Sequence Diagram Register.png|===== Sequence Diagram of Register =====
Login11.png|===== Sequence Diagram of Login ===== Sequence Diagram
Member.png|===== Sequence Diagram of Member Manager =====
AddNewBook.png|===== Sequence Diagram of Adding New Book ===== Loan
Manager.png|===== Sequence Diagram of Loan Manager =====
Logout.png|===== Sequence Diagram of Logout =====

\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**WORK BREAKDOWN STRUCTURE(WBS)**

</h2>

\== <b>Work Breakdown Structure</b> \[\[<File:Work> Break
Down.png|1000px|

<center>

<b>Work Break Down Structure

</center>

</b>|frameless|center\]\] ==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**GANTT CHART**

</h2>

\== [**Gantt Chart**](https://softwareengteam.page.link/GanttChart)  
\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**RELEASES**

</h2>

\==

| RELEASE VERSION                                                    | CODE                                                    | ISSUES                                                                         |
| ------------------------------------------------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [**v0.1**](https://github.com/SWE-Lab/Smart_LMS/releases/tag/v1.0) | [**SOURCE CODE**](https://github.com/SWE-Lab/Smart_LMS) | [**ISSUES**](https://github.com/SWE-Lab/Smart_LMS/issues?q=is%3Aclosed%2Copen) |
| [**v1.1**](https://github.com/SWE-Lab/Smart_LMS/releases/tag/v1.1) | [**SOURCE CODE**](https://github.com/SWE-Lab/Smart_LMS) | [**ISSUES**](https://github.com/SWE-Lab/Smart_LMS/issues?q=is%3Aclosed%2Copen) |
| [**v1.5**](https://github.com/SWE-Lab/Smart_LMS/releases/tag/v1.5) | [**SOURCE CODE**](https://github.com/SWE-Lab/Smart_LMS) | [**ISSUES**](https://github.com/SWE-Lab/Smart_LMS/issues?q=is%3Aclosed%2Copen) |

\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**TEST PLAN**

</h2>

\==

1.  [**Test Plan
    Report**](https://softwareengteam.page.link/TestPlanReport)
2.  [**Test Plan
    Template**](https://softwareengteam.page.link/TestPlanTemplate)

\==

<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">

**CONTRIBUTION MATRIX**

</h2>

\==

<table>
<thead>
<tr class="header">
<th><p>SDLC Phase<br />
Work Products</p></th>
<th><p>Aniket Das</p></th>
<th><p>Angshuman Sengupta</p></th>
<th><p>Budhaditya Sarkar</p></th>
<th><p>Debanjan Dhar</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Project Planning</p></td>
<td><p>Project Plan</p></td>
<td></td>
<td><p>Project Plan</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Requirements<br />
Use Case Diagram<br />
Use Case Description<br />
SRS<br />
Functional Requirements</p></td>
<td><p><br />
<br />
Use Case Diagram<br />
</p></td>
<td><p><br />
<br />
Use Case Description</p></td>
<td><p><br />
<br />
Functional Requirements</p></td>
<td><p><br />
<br />
SRS</p></td>
</tr>
<tr class="odd">
<td><p>Design<br />
Data Flow Diagram<br />
Class Diagram<br />
Sequence Diagram</p></td>
<td><p><br />
Level 1 DFD<br />
<br />
</p></td>
<td><p><br />
Level 2 DFD</p></td>
<td><p><br />
Level 0 DFD<br />
Class Diagram</p></td>
<td><p><br />
Class Diagram<br />
Sequence:</p>
<ul>
<li>Login</li>
<li>Register</li>
</ul></td>
</tr>
<tr class="even">
<td><p>Implementation<br />
Source Code<br />
Unit Tests</p></td>
<td><p>Entity Class:<br />
Book<br />
Control Class:<br />
Book Manager<br />
All unit Tests</p></td>
<td><p>Control Class:</p>
<ul>
<li>Book Manage</li>
<li>Member Manager</li>
</ul>
<p>All unit Tests</p></td>
<td><p>Entity Class:Member<br />
Control Class:<br />
Member Manager</p></td>
<td><p>Entity Class:<br />
Loan<br />
Control Class:<br />
Loan Manager</p></td>
</tr>
<tr class="odd">
<td><p>Testing<br />
Test Plan/Test Cases<br />
Fix Issues</p></td>
<td><p><br />
Fix Issues</p></td>
<td><p><br />
Fix Issues</p></td>
<td><p><br />
Test Plan</p></td>
<td><p><br />
Test Plan</p></td>
</tr>
<tr class="even">
<td><p>Release</p></td>
<td><p>Releases</p>
<ul>
<li>v0.1</li>
<li>v1.5</li>
</ul></td>
<td><p>Releases</p>
<ul>
<li>v1.1</li>
</ul></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
\==
<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">
**MINUITES OF MEETING (MOM)**
</h2>
\==
1.  [MOM](https://softwareengteam.page.link/mom)
