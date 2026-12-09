# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
~~~

<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>

    <style>
        body {
            font-family: Arial;
            background: #f2f2f2;
            text-align: center;
        }

        .container {
            width: 80%;
            margin: 30px auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }

        input {
            padding: 10px;
            margin: 8px;
        }

        button {
            padding: 10px;
            background: green;
            color: white;
            border: none;
            cursor: pointer;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        th, td {
            border: 1px solid black;
            padding: 10px;
        }

        th {
            background: #333;
            color: white;
        }

        .update {
            background: blue;
        }

        .delete {
            background: red;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>Student Management System</h1>

    <h2>Add Student</h2>

    <form method="POST" action="{% url 'add' %}">
        {% csrf_token %}

        <input type="text" name="name"
               placeholder="Enter Name" required>

        <input type="email" name="email"
               placeholder="Enter Email" required>

        <button type="submit">Add Student</button>
    </form>

    <h2>Student Records</h2>

    <table>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Update</th>
            <th>Delete</th>
        </tr>

        {% for student in students %}

        <tr>
            <td>{{ student.id }}</td>

            <form method="POST"
                  action="{% url 'update' student.id %}">
                {% csrf_token %}

                <td>
                    <input type="text" name="name"
                           value="{{ student.name }}" required>
                </td>

                <td>
                    <input type="email" name="email"
                           value="{{ student.email }}" required>
                </td>

                <td>
                    <button class="update" type="submit">
                        Update
                    </button>
                </td>
            </form>

            <td>
                <form method="POST"
                      action="{% url 'delete' student.id %}">
                    {% csrf_token %}

                    <button class="delete" type="submit">
                        Delete
                    </button>
                </form>
            </td>
        </tr>

        {% empty %}

        <tr>
            <td colspan="5">No Student Records Found</td>
        </tr>

        {% endfor %}

    </table>

</div>

</body>
</html>
~~~


## OUTPUT
<img width="1037" height="630" alt="Screenshot 2026-12-09 175456" src="https://github.com/user-attachments/assets/092d565d-2429-4d25-880e-d232cd1e90ac" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


