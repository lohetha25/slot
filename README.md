# Ex03 Time Table
## Date:02-12-2026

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
'''
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Weekly Timetable</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background: linear-gradient(135deg, #fdf2f8, #eef2ff, #effaf5);
            margin: 0;
            padding: 40px 15px;
            color: #4b4657;
        }

        .container {
            max-width: 950px;
            margin: auto;
            background: #ffffff;
            padding: 30px;
            border-radius: 22px;
            box-shadow: 0 8px 30px rgba(100, 90, 120, 0.10);
        }

        h2 {
            text-align: center;
            color: #74658f;
            font-size: 28px;
            margin-bottom: 25px;
            letter-spacing: 1px;
        }

        .logo {
            text-align: center;
            margin-bottom: 25px;
        }

        .logo img {
            max-width: 100%;
            height: 100px;
            object-fit: contain;
        }

        .table-wrapper {
            overflow-x: auto;
            border-radius: 14px;
        }

        table {
            width: 100%;
            border-collapse: separate;
            border-spacing: 5px;
            min-width: 550px;
        }

        th, td {
            padding: 18px 12px;
            text-align: center;
            font-size: 14px;
            border-radius: 10px;
        }

        th {
            background-color: #e9e3f5;
            color: #65577f;
            font-weight: 600;
        }

        .day {
            background-color: #fce4ec;
            color: #875d70;
            font-weight: 600;
        }

        .python {
            background-color: #eadcf8;
            color: #765b91;
        }

        .calculus {
            background-color: #d9effb;
            color: #527c94;
        }

        .web {
            background-color: #d6f0f4;
            color: #4c7d85;
        }

        .edm {
            background-color: #e4ddf5;
            color: #72618e;
        }

        .beee {
            background-color: #e4f5d5;
            color: #65834d;
        }

        .english {
            background-color: #ffe5d6;
            color: #a66d50;
        }

        .ca {
            background-color: #fff1c9;
            color: #967b3f;
        }

        .career {
            background-color: #fbdde2;
            color: #9b6370;
        }

        .empty {
            background-color: #faf9fc;
        }

        td {
            transition: transform 0.2s ease;
        }

        td:not(.empty):hover {
            transform: scale(1.04);
            cursor: pointer;
        }

        @media (max-width: 600px) {
            body {
                padding: 20px 8px;
            }

            .container {
                padding: 15px 8px;
            }

            h2 {
                font-size: 22px;
            }

            th, td {
                padding: 14px 8px;
                font-size: 12px;
            }
        }
    </style>
</head>

<body>

    <div class="container">

        <h2>My Weekly Timetable</h2>

        <div class="logo">
            <img src="/static/logo.png"
                 alt="College Logo">
        </div>

        <div class="table-wrapper">
            <table>
                <tr>
                    <th>DAY</th>
                    <th>8-10 AM</th>
                    <th>10 AM-12 PM</th>
                    <th>1-3 PM</th>
                    <th>3-5 PM</th>
                </tr>

                <tr>
                    <td class="day">Monday</td>
                    <td class="python">PYTHON</td>
                    <td class="calculus">CALCULUS</td>
                    <td class="empty"></td>
                    <td class="web">WEB</td>
                </tr>

                <tr>
                    <td class="day">Tuesday</td>
                    <td class="python">PYTHON</td>
                    <td class="edm">EDM</td>
                    <td class="calculus">CALCULUS</td>
                    <td class="empty"></td>
                </tr>

                <tr>
                    <td class="day">Wednesday</td>
                    <td class="empty"></td>
                    <td class="empty"></td>
                    <td class="python">PYTHON</td>
                    <td class="beee">BEEE</td>
                </tr>

                <tr>
                    <td class="day">Thursday</td>
                    <td class="english">ENGLISH</td>
                    <td class="ca">CA</td>
                    <td class="web">WEB</td>
                    <td class="edm">EDM</td>
                </tr>

                <tr>
                    <td class="day">Friday</td>
                    <td class="english">ENGLISH</td>
                    <td class="empty"></td>
                    <td class="empty"></td>
                    <td class="empty"></td>
                </tr>

                <tr>
                    <td class="day">Saturday</td>
                    <td class="ca">CA</td>
                    <td class="career">CAREER</td>
                    <td class="web">WEB</td>
                    <td class="empty"></td>
                </tr>

            </table>
        </div>

    </div>

</body>
</html>
'''

## OUTPUT
![alt text](<Screenshot 2026-12-02 153324.png>)
<img width="1920" height="1020" alt="Screenshot 2026-12-02 215902" src="https://github.com/user-attachments/assets/1b85a143-9a64-4311-9d7c-1dcc1eb99162" />

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
