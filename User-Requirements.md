##Introduction
This page describes the requirements that have to be met by the system.

##Table of Content
* [Student Registration] (#student-registration)
	* [Inquiry] (#inquiry)
	* [Registration] (#registration)
* [Student Registration] (#student-registration)
* [Student Timeline] (#student-timeline)
* [Attendance System] (#attendance-system)
* [Academic Session] (#academic-session)
* [Batch/Class-System] (batchclass-system)
* [Course System] (#course-system)
* [Student Academic Records] (#student-academic-records)
* [Financials] (#financials)
* [Human Resource] (#human-resource)
* [Access Control] (#access-control)
* [Timetable] (#timetable)
* [Announcement] (#announcement)
* [Archive] (#archive)
* [Repository Features] (#repository-features)
* [Messaging] (#messaging)

##Student Registration

This covers the registration of current and potential students (inquiry).

###Inquiry

Data present on the current **Inquiry Form** are:
* Name (collected in parts, like Surname, First Name, ...)
* Location *(I guess this should be Address)*
* Phone number
* E-mail
* Remarks *(this should be filled by the staff not visitor)*

Data present on the **Pre-Application Form** are:
* Date of birth
* Gender
* What brought me to NIIT
	* Advertisement
		* Newspaper
		* Internet
		* TV
		* Radio
		* Poster/Banner
		* Newspaper Insert
	* NIIT Staff
	* Others (please specify)

There are other pieces of information on the **Pre-Application Form** that are now *deprecated*. Such data have been ignored here.

Information lacking on both forms that are needed are:
* Purpose
* Interest
* Time in
* Time out

Other specific user requests include:
* The ability to query how many people inquired on a particular subject

###Registration

Please consult the **Application for Admission** form.

Needed pieces of information include:
* {{Student Bio, same as those collected under [Inquiry](#inquiry)}}
* Credentials (like Birth certificate)
* Parent/Guardian Name
* Parent/Guardian Number

Other specific user requests include:
* The ability to see all previous inquiries (if any) of the student to be registered
* The ability to query how many people who inquired on a particular program actually registered for it
* Students may have accounts linked to their institutions, probably of the format {student-name}@{school-name}.com

##Student Timeline

Specific user requests include:
* The ability to view the history of a student, from inquiry to graduation.
* With the click of a button it should be easy to generate a transcript for a student

##Attendance System

Specific user requests include:
* The use of biometrics to mark attendance.
* The ability to know what students were present for a particular program.
* The ability to know the percentage of time for which a student was present or absent for a particular program.

##Academic Session

##Batch/Class-System

Specific user requests include:
* Every student must belong to a batch
* It should be possible to move a student from batch to batch
* It should be possible to run a query against a batch, like find out how many students in a batch have paid their fees completely

##Course System

##Student Academic Records

Specific user requests include:
* It should include feedbacks/remarks from appropriate faculty members

##Financials

Specific user requests include:
* It should be possible to see how much each student has paid
* It should be possible to run queries to total amount paid in a month, amount to be paid, ...
* it should be possible to view relevant info about a particular payment, like date, amount paid, payment status (like complete, pending, ...), payment mode (cash, cheque...), ...
* It should support online payment
* It should be possible to generate a receipt for a payment
* It should be possible to run basic analytics and generate graph reports for various payment info
* The system must cater for the fact that each program has a fee attached to it, and allows for scholarships

##Human Resource

##Access Control

##Timetable

##Announcement

##Forum

Specific user requests include:
* This will enable parents and teachers to communicate on relevant matters.
* There will be a moderator who would review every post before making it public on the forum.

##Archive

##Boarding School Management System

This will be useful to institutions that have boarding facilities.

##Repository Features

Materials like handbooks can be held here.

##Messaging

##Library

Specific user requests include:
* Students should be able to borrow books. A similar system may allow them buy recommended books.

[Page Top] (#introduction)