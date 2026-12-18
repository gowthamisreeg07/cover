# Ex.06 Book Front Cover Page Design
## Date:18-12-2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
<!DOCTYPE html>
<html>
<head>
    <title>Book Cover Design</title>

    <style>
        body {
            background-color: #eee6f5;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .book {
            width: 330px;
            height: 490px;
            background: linear-gradient(160deg, #9b59b6, #512e5f);
            color: white;
            text-align: center;
            padding: 25px;
            box-sizing: border-box;
            border-radius: 12px;
            box-shadow: 10px 10px 25px #999;
        }

        .book h1 {
            font-size: 32px;
            margin-top: 45px;
            color: #ffe6fa;
            line-height: 1.3;
        }

        .book h3 {
            font-size: 16px;
            font-weight: normal;
            margin-top: 15px;
            color: #f8dff4;
        }

        .book img {
            width: 230px;
            height: 170px;
            object-fit: cover;
            border-radius: 10px;
            margin-top: 25px;
            border: 3px solid white;
        }

        .book h2 {
            margin-top: 35px;
            font-size: 20px;
            letter-spacing: 3px;
            color: #ffe6fa;
        }

        .book p {
            font-size: 12px;
            letter-spacing: 2px;
        }
    </style>
</head>

<body>

    <div class="book">

        <h1>THE ART OF<br>BEING HAPPY</h1>

        <h3>Discover the Beauty of Every Moment</h3>

        <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=500"
             alt="Beautiful nature">

        <h2>GOWTHAMI</h2>

        <p>AUTHOR</p>

    </div>

</body>
</html>


## OUTPUT:
<img width="418" height="633" alt="image" src="https://github.com/user-attachments/assets/c4f94063-8be0-4e06-bf22-7ed9cd142e02" />


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
