Once the user accesses the application the page is split into two sections:

- At the top there are two data fields allowing to select the desired student.
- At the botton the details of the selected student are shown.  

![image.png](/.attachments/image-793c5b51-51d3-425b-9123-8888a364ceb0.png =740x480)

If we click on the student dropdown menu, we can see the complete list of students.

![menu_lista_estudiantes.png](/.attachments/menu_lista_estudiantes-b2367393-99e2-46ac-99ff-05d526a73d79.png =740x480)

There's an RESTful API available. Either of the two following requests can be sent to the web application server to retrieve the desired list of students:

- GET /api/students/name
- GET /api/students/name/{filter}

The first field allows users to retrieve all the students matching the provided first or last name.

- Filtering by first name:

![menu_lista_estudiantes_nombre.png](/.attachments/menu_lista_estudiantes_nombre-b362880d-8b2c-43cc-a401-7a2b0eb2ca73.png =740x480)

- Filtering by last name:

![menu_lista_estudiantes_apellido.png](/.attachments/menu_lista_estudiantes_apellido-32ec9bd1-3202-426c-bbb7-940dcdb9fa9a.png =740x480)

- A combination by first name and last name:

![image.png](/.attachments/image-011fbfd4-18e4-4ee8-bbc4-9f9d7dbde742.png =740x480)








