# **Azure Tables**
This guide describes the process to add new storage account and create the student table. 

Please follow the below steps to register a new storage account named lasersausage in Azure:


![image.png](/.attachments/image-22260ff5-6d8d-4e08-8e51-a536c39fe36f.png)

1. Click on the storage account option we will obtain general information and the possibility of creating a new table.


![image.png](/.attachments/image-5c76484a-b78f-45b1-92dc-0859dd2fa28a.png)

2. Create the student table.

![image.png](/.attachments/image-566c5360-2158-402f-98a8-db0862d52807.png)

3. Enter the student’s properties using Storage browser:
- 	PartitionKey (String) : Stores the university code, e.g., UGR.
- 	RowKey (String):  Unique id  for a student.
- 	FirstName (String): student’s first name.
- 	SurName (String): student’s last name.
- 	BirthDate (DateTime): Birth date.
- 	Course (String): enrolled course.
- 	FinishDate (DateTime): Course end date. 

Find below an example:

![image.png](/.attachments/image-93206724-9b91-4ae3-bdcb-e650db48b8c0.png)