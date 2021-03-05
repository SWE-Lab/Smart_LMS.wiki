Welcome to the Smart_LMS wiki!

<center style="font-size:60px;font-family:Righteous;">'''<big>SMART LIBRARY MANAGEMENT</big>'''</center>
[[File:Lib2.png|frameless|center]]
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''GROUP INFO'''</h2>==
{| class="wikitable" style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;"
|- style="font-weight:bold; text-align:center; text-decoration:underline; background-color:#1f242a; color:#009901;"
! '''Member Names''' !! '''Roll No.'''
|-
| '''Debanjan Dhar''' || '''123'''
|-
| '''Budhaditya Sarkar''' || '''125'''
|-
| '''Aniket Das''' || '''159'''
|-
| '''Angshuman Sengupta''' || '''160'''
|-
|}
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''PROBLEM STATEMENT'''</h2>==
<em>Borrower needs to wait for long in queue to get a book issued, even the librarian has to work continuously and efficiently to manage these long queues and therefore human error and probabilistic issues arise and sometimes creating a chaos.</em>

==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''SOLUTION STATEMENT'''</h2>==
<em>Implementation of parallel issuing of books using book id and scanners to implement the same procedure in a self help fashion reducing the functionality of the librarian (ending the human error).</em>
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''USE CASE DIAGRAM'''</h2>==
[[File:UML diagram.jpg|center|850px|<center><b><big>Use Case Diagram</big></b></center>]]
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''USE CASE DESCRIPTION'''</h2>==
{| class="wikitable" style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;"
|- style="font-weight:bold; text-align:center; text-decoration:underline; background-color:#1f242a; color:#009901;"
! Details !! Author
|-
| [https://softwareengteam.page.link/6BG2 '''Register New User'''] || '''Debanjan Dhar'''
|-
| [https://softwareengteam.page.link/Zi7X '''Login User''']|| '''Aniket Das'''
|-
| [https://softwareengteam.page.link/BookManager '''Book Manager''']|| '''Budhaditya Sarkar'''
|-
| [https://softwareengteam.page.link/MemberManager_mem '''Member Manager(Member)''']|| '''Angshuman Sengupta'''
|-
| [https://softwareengteam.page.link/MemberManager_Lib '''Member Manager(Librarian)''']|| '''Angshuman Sengupta'''
|-
| [https://softwareengteam.page.link/1srt '''Logout''']|| '''Aniket Das'''
|}
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''DOMAIN DICTIONARY'''</h2>==
{| class="wikitable" style="padding:3px;background-color:#1f242a;color:#a9e031;"
|- style="font-weight:bold; text-align:center; text-decoration:underline; background-color:#1f242a; color:#009901;"
! Terms !! Description
|-
| <center>'''Actor'''</center> || In the Library Management System users/actors are: Library Members and Librarian.
|-
| <center>'''Register'''</center>|| This use case allows a User to register as a member of the Library Management System
|-
| <center>'''Login''' </center>|| This use case describes how a user logs into the System. The actors involved in this use case are Library Member/Librarian.
|-
| <center>'''Librarian''' </center>|| A librarian is a person who works professionally in a library, providing access to information and sometimes social or technical programming to users. In addition, librarians provide instruction on information literacy to users.
|-
| <center>'''Issue Books'''</center>|| This system allows the library members to issue books according to their requirements provided that the book is available in the library.
|-
| <center>'''Return Books''' </center>|| This system allows the members to return back the book they had issued previously.
|-
| <center>'''Fine''' </center>|| Extra amount received for the late return of the book.
|}
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''UI DESIGN'''</h2>==
<gallery mode=packed-hover caption="UI Designs" mode=slideshow height=100px perrow=14>
LoadingScreen.png|===== Loading Screen =====
Register⁄Login.png|===== Login / Register Screen =====
Login12.png|===== Login Screen =====
Create New Account.png|===== Create New Account =====
Profile.png|===== Members Profile =====
Profile Librarian.png|===== Librarian Profile =====
Borrow Book.png|===== Borrow Books =====
Payment Details.png|===== Member Payment Detalis =====
Payment Details1.png|===== Librarian Payment Detalis =====
Member Details.png|===== Member Details =====
Book Details.png|===== Book Details =====
Add New Book.png|===== Add New Book =====
</gallery>
<!-- <gallery>
[[File:Login12.png|thumb]]
[[File:LoadingScreen.png|thumb]]
[[File:Create New Account.png|thumb]]
[[File:Register⁄Login.png|thumb]]
[[File:Payment Details.png|thumb]]
[[File:Profile.png|thumb]]
[[File:Borrow Book.png|thumb]]
[[File:Profile Librarian.png|thumb]]
[[File:Payment Details1.png|thumb]]
[[File:Member Details.png|thumb]]
[[File:Book Details.png|thumb]]
[[File:Add New Book.png|thumb]]
</gallery> -->
<!-- [[File:Frame 1.png||<center><b><big>New/Existing</big></b></center>|frameless]]
[[File:Frame 2.png||<center><b><big>New Account Creation</big></b></center>|frameless]]
[[File:Frame 3.png||<center><b><big>Member Issue Details</big></b></center>|frameless]]
[[File:Frame 4.png||<center><b><big>User View Database</big></b></center>|frameless]]
[[File:Frame 5.png||<center><b><big>Member Renew Page</big></b></center>|frameless]]
[[File:Frame 6.png||<center><b><big>Database</big></b></center>|frameless]] -->
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''SOFTWARE REQUIRMENTS SPECIFICATION (SRS)'''</h2>==
# [https://softwareengteam.page.link/srs SRS v1]
# [https://softwareengteam.page.link/functionalreq Functional Requirements]
==<h2 style="padding:0px;background-color:#1f242a;color:#a9e031;text-align:center;">'''DATA FLOW DIAGRAM (DFD)'''</h2>==
<gallery mode ="slideshow" caption="Data Flow Diagrams" perrow=14>
0 Level Diagram.png|===== Level 0 =====
Level 1 upd2.png|===== Level 1 =====
Lev 2 DFD.png|===== Level 2 =====
</gallery>
<!-- ===<b>Level 0 </b><br>[[File:0 Level Diagram.png|1050px|<center><b><big>Data Flow Diagram Level 0</big></b></center>|frameless|center]]===
===<b>Level 1 </b><br>[[File:Level 1 upd2.png|1200px|<center><b><big>Data Flow Diagram Level 1</big></b></center>|frameless|center]]===
===<b>Level 2 </b><br>[[File:Lev 2 DFD.png|950px|<center><b><big>Data Flow Diagram Level 2</big></b></center>|frameless|center]]=== -->
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''CLASS DIAGRAM'''</h2>==
<b>Class Diagram </b><br>
[[File:ClassDiagram3.png|900px|<center><b>Class Diagram</center></b>|frameless|center]]
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''SEQUENCE DIAGRAM'''</h2>==
<gallery mode="slideshow" perrow=20 caption="Sequence Diagrams" redirects=Has redirect>
Sequence Diagram Register.png|===== Sequence Diagram of Register =====
Login11.png|===== Sequence Diagram of Login =====
Sequence Diagram Member.png|===== Sequence Diagram of Member Manager =====
AddNewBook.png|===== Sequence Diagram of Adding New Book =====
Loan Manager.png|===== Sequence Diagram of Loan Manager =====
Logout.png|===== Sequence Diagram of Logout =====
</gallery>
<!-- ===<b>REGISTER</b>===
[[File:Sequence Diagram Register.png|1000px|<center><b>Sequence Diagram of Register</center></b>|frameless|center]]
===<b>LOGIN</b>===
[[File:Login11.png|1000px|<center><b>Sequence Diagram of Login</center></b>|frameless|center]]
===<b>MEMBER MANAGER</b>===
[[File:Sequence Diagram Member.png|1000px|<center><b>Sequence Diagram of Member Manager</center></b>|frameless|center]]
===<b>ADD NEW BOOK</b>===
[[File:AddNewBook.png|1000px|<center><b>Sequence Diagram of Adding New Book</center></b>|frameless|center]]
===<b>LOAN MANAGER</b>===
[[File:Loan Manager.png|1000px|<center><b>Sequence Diagram of Loan Manager</center></b>|frameless|center]]
===<b>LOGOUT</b>===
[[File:Logout.png|1000px|<center><b>Sequence Diagram of Logout</center></b>|frameless|center]] -->
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''WORK BREAKDOWN STRUCTURE(WBS)'''</h2>==
<b>Work Breakdown Structure</b>
[[File:Work Break Down.png|1000px|<center><b>Work Break Down Structure</center></b>|frameless|center]]
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''GANTT CHART'''</h2>==
[https://softwareengteam.page.link/GanttChart '''Gantt Chart''']<br>
==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''RELEASES'''</h2>==
{| class="wikitable" style="text-align:center;"
|- style="font-weight:bold; text-align:center; text-decoration:underline; background-color:#1f242a; color:#009901;"
! RELEASE VERSION !! CODE !! ISSUES
|-
| [https://github.com/SWE-Lab/Smart_LMS/releases/tag/v1.0 '''v0.1'''] || [https://github.com/SWE-Lab/Smart_LMS '''SOURCE CODE'''] || [https://github.com/SWE-Lab/Smart_LMS/issues?q=is%3Aclosed%2Copen '''ISSUES''']
|-
| [https://github.com/SWE-Lab/Smart_LMS/releases/tag/v1.1 '''v1.1'''] || [https://github.com/SWE-Lab/Smart_LMS '''SOURCE CODE'''] || [https://github.com/SWE-Lab/Smart_LMS/issues?q=is%3Aclosed%2Copen '''ISSUES''']
|-
| [https://github.com/SWE-Lab/Smart_LMS/releases/tag/v1.5 '''v1.5'''] || [https://github.com/SWE-Lab/Smart_LMS '''SOURCE CODE'''] || [https://github.com/SWE-Lab/Smart_LMS/issues?q=is%3Aclosed%2Copen '''ISSUES''']
|}

==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''TEST PLAN'''</h2>==
# [https://softwareengteam.page.link/TestPlanReport '''Test Plan Report''']
# [https://softwareengteam.page.link/TestPlanTemplate '''Test Plan Template''']

==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''CONTRIBUTION MATRIX'''</h2>==
{| class="wikitable" 
|- style="font-weight:bold; text-align:center; text-decoration:underline; background-color:#1f242a; color:#009901;"
! SDLC Phase<br />Work Products
! Aniket Das
! Angshuman Sengupta
! Budhaditya Sarkar
! Debanjan Dhar
|- style="font-weight:bold; text-align:center;"
| Project Planning
| Project Plan
| style="text-align:left;" | 
| Project Plan
| style="font-weight:normal; text-align:left;" | 
|-
| style="font-weight:bold;" | Requirements<br />Use Case Diagram<br />Use Case Description<br />SRS<br />Functional Requirements
| <br /><br />Use Case Diagram<br />
| <br /><br />Use Case Description
| <br /><br />Functional Requirements
| <br /><br />SRS
|-
| style="font-weight:bold;" | Design<br />Data Flow Diagram<br />Class Diagram<br />Sequence Diagram
| <br />Level 1 DFD<br /><br />
| <br />Level 2 DFD
| <br />Level 0 DFD<br />Class Diagram
| <br />Class Diagram<br />Sequence:<ul><li>Login</li><li>Register</li></ul>
|- style="text-align:center;"
| style="font-weight:bold; text-align:left;" | Implementation<br />Source Code<br />Unit Tests
| Entity Class:<br />Book<br />Control Class:<br />Book Manager<br />All unit Tests
| Control Class:<ul><li>Book Manage</li><li>Member Manager</li></ul>All unit Tests
| Entity Class:Member<br />Control Class:<br />Member Manager
| Entity Class:<br />Loan<br />Control Class:<br />Loan Manager
|-
| style="font-weight:bold;" | Testing<br />Test Plan/Test Cases<br />Fix Issues
| <br />Fix Issues
| <br />Fix Issues
| <br />Test Plan
| <br />Test Plan
|- style="font-weight:bold;"
| Release
| Releases<ul><li>v0.1</li><li>v1.5</li></ul>
| Releases<ul><li>v1.1</li></ul>
| style="font-weight:normal;" | 
| style="font-weight:normal;" | 
|}

==<h2 style="padding:3px;background-color:#1f242a;color:#a9e031;text-align:center;">'''MINUITES OF MEETING (MOM)'''</h2>==
# [https://softwareengteam.page.link/mom MOM]
