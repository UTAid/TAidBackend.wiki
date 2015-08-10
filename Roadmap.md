
## August 2015 ##

### On the back+web-end ###

* A solid DB design and implementation, Paco- and Anya-approved.

* Create a course instance.  
A course instance includes the session (e.g., CSCA08 Fall 2015). It is up to the user whether she wants to create a single instance for several lecture sections, or an instance per section (e.g., CSCA08 Fall 2015 LEC01).

* Integrate the calendar with the course set-up ("events"). This includes: - wip (by edouard)
  * lectures (repeated) - wip (in branch django-schedular)
  * tutorials (repeated) - wip (in branch django-schedular)
  * practicals (repeated) - wip (in branch django-schedular)
  * one-time events: office hours, review sessions, etc. -- the nature of event should be specified by the user. - wip (in branch django-schedular)

* Upload student list.  
The format of the student list is  
`student_id,last_name,first_names,student_number,email,id1,id2,id3`

* View student list.  
User chooses which columns to view.

* Download student list.  
User chooses which columns to download.

* Add one student manually.  

* Edit one student manually.  

* Delete selected student(s) manually.  

* Upload enrollment list.  
The format of the enrollment list is:
`student_id,lecture_section,tutorial_section,practical_section`

* View enrollment list.  
User chooses which columns to view.

* Download enrollment list.  
User chooses which columns to download.

* Update enrollment info for selected student(s) manually.  

* Upload TA list.  
The format of the TA list is:  
`utorid,last_name,first_names,email`  
We are not, at this point, interested in access rights (e.g., TA1 only sees A2).

* View TA list.

* Delete selected TA(s).

* Upload a grades file in MarkUs format, for an assignment that is created through the web form (form needs assignment name only).  
The MarkUs format is  
`"",mark_name_1,mark_name_2,...`  
 `"",out_of_1,out_of_2,...`  
`student_id,mark_1,mark_2,...`  

* Download a grades file in MarkUs format, for a selected assignment.

* View assignment grades, so that user can choose which columns to see.

### On the Android end ###

 * A solid Android SQLite DB design and implementation, Paco- and Anya-approved.
 
 * Implement synchronization with server MySQL DB. We will do this "the right way", the way Android recommends it. This will involve some learning. There are tutorials online. I strongly suggest this is done in the Pair Programming fashion. 
