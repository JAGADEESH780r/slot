# Ex03 Time Table
## Date:26/11/2026
## Name:JAGADEESH C
## REF NO:26019137
## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #f0f4ff;
        }

        table {
            border-collapse: collapse;
            width: 90%;
            margin: auto;
        }

        th, td {
            border: 1px solid black;
            padding: 15px;
            text-align: center;
        }

        th {
            background: navy;
            color: white;
        }

        td {
            background: white;
        }

        .lunch {
            background: lightyellow;
        }
    </style>
</head>

<body>

<h1>SAVEETHA ENGINEERING COLLEGE</h1>
<h2>Slot Time Table - AIML</h2>

<table>
    <tr>
        <th>Day</th>
        <th>8 - 10 AM</th>
        <th>10 - 12 PM</th>
        <th>12 - 1 PM</th>
        <th>1 - 3 PM</th>
    </tr>

    <tr>
        <th>Monday</th>
        <td>Python</td>
        <td>Mathematics</td>
        <td rowspan="5" class="lunch">LUNCH</td>
        <td>Web Development</td>
    </tr>

    <tr>
        <th>Tuesday</th>
        <td>Digital Electronics</td>
        <td>Python</td>
        <td>EMPD</td>
    </tr>

    <tr>
        <th>Wednesday</th>
        <td>Mathematics</td>
        <td>Web Development</td>
        <td>Python</td>
    </tr>

    <tr>
        <th>Thursday</th>
        <td>EMPD</td>
        <td>Digital Electronics</td>
        <td>Mathematics</td>
    </tr>

    <tr>
        <th>Friday</th>
        <td>Web Development</td>
        <td>Python</td>
        <td>Digital Electronics</td>
    </tr>

</table>

</body>
</html>

## OUTPUT
        <img width="1920" height="1020" alt="Screenshot 2026-12-09 154831" src="https://github.com/user-attachments/assets/8fe253b8-8169-4e2b-a45f-d92bf4918ea0"/>
<img width="1920" height="1020" alt="Screenshot 2026-12-09 155421" src="https://github.com/user-attachments/assets/ac0c65a6-4688-4843-badd-f5a27b3dfb4d" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
