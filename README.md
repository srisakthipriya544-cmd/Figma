# Ex08 Event Registration Web Application
## Date:18-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:

<!DOCTYPE html>
<html>
<head>
    <title>Turning Curiosity to Code</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">

    <!-- FIRST DESIGN -->
    <div class="design">
        <p class="label">iPhone 14 Plus - 1</p>

        <section class="page first">

            <div class="logo">
                <span class="symbol">🌐</span>
                <div class="college">
                    <h3>SAVEETHA</h3>
                    <h3>ENGINEERING COLLEGE</h3>
                    <small>AFFILIATED TO ANNA UNIVERSITY</small>
                </div>
                <div class="tnea">
                    <b>AUTONOMOUS</b>
                    <h2>1216</h2>
                    <small>TNEA CODE</small>
                </div>
            </div>

            <h1 class="turning">TURNING</h1>
            <h1 class="curiosity">CURIOSITY TO</h1>
            <h1 class="code">CODE</h1>

            <div class="book">BOOK NOW!!</div>

            <div class="date">DEC 15,16,17</div>

            <h2 class="secure">SECURE UR SEATS</h2>

        </section>
    </div>


    <!-- SECOND DESIGN -->
    <div class="design">
        <p class="label">iPhone 14 Plus - 2</p>

        <section class="page second">

            <h2 class="about">ABOUT THE EVENT</h2>

            <h2 class="event">
                TURNING CURIOSITY TO CODE
            </h2>

            <div class="description">
                "Join us for an exciting technical<br>
                event where students can<br>
                explore coding,<br>
                technology and creativity.<br>
                Participate in fun activities and<br>
                showcase your skills"
            </div>

            <ul class="details">
                <li>Date: December 15, 16, 17</li>
                <li>Time: 9:00 AM - 4:00 PM</li>
                <li>Venue: Saveetha Engineering<br>
                    College</li>
                <li>Participants: College Students</li>
            </ul>

            <div class="register">
                REGISTER NOW!!!
            </div>

        </section>
    </div>


    <!-- THIRD DESIGN -->
    <div class="design">
        <p class="label">iPhone 14 Plus - 3</p>

        <section class="page third">

            <h2 class="heading">EVENT REGISTRATION</h2>

            <p class="instruction">
                fill in your details to register<br>
                event.
            </p>

            <div class="yellow-box">
                <ul>
                    <li>Full Name</li>
                    <li>Email Address</li>
                    <li>Mobile Number</li>
                    <li>College Name</li>
                    <li>Department</li>
                </ul>
            </div>

            <div class="select-title">
                SELECT EVENT BELOW
            </div>

            <div class="event-box">
                CODING COMPETITION<br>
                TREASURE HUNT<br>
                TECHNICAL QUIZ
            </div>

            <div class="submit">
                SUBMIT
            </div>

        </section>
    </div>

</div>

</body>
</html>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #e9e9e9;
    font-family: Arial, sans-serif;
}

.container {
    display: flex;
    gap: 22px;
    padding: 0 10px;
    width: max-content;
}

.design {
    width: 343px;
}

.label {
    color: #999;
    font-size: 14px;
    margin: 20px 0 10px;
}

.page {
    width: 343px;
    height: 740px;
    background-color: #a36184;
    overflow: hidden;
    position: relative;
}


/* FIRST PAGE */

.logo {
    display: flex;
    align-items: center;
    padding: 12px;
    color: #174b9e;
    gap: 5px;
}

.symbol {
    font-size: 25px;
}

.college h3 {
    font-size: 16px;
    line-height: 16px;
}

.college small {
    display: block;
    background: yellow;
    color: black;
    font-size: 8px;
    font-weight: bold;
    text-align: center;
}

.tnea {
    text-align: center;
    margin-left: auto;
}

.tnea b {
    background: red;
    color: white;
    font-size: 8px;
    padding: 3px;
}

.tnea h2 {
    font-size: 28px;
}

.tnea small {
    font-size: 9px;
    font-weight: bold;
}

.turning {
    color: #0860a5;
    font-size: 30px;
    margin: 35px 0 0 25px;
}

.curiosity {
    color: #249e5c;
    font-size: 30px;
    text-align: right;
    margin: 14px 25px 0 0;
}

.code {
    color: #53115e;
    font-size: 32px;
    text-align: right;
    margin: 18px 65px 0 0;
}

.book {
    background: #c6383c;
    color: white;
    border-radius: 50px;
    width: 279px;
    padding: 20px 5px;
    text-align: center;
    font-family: Georgia, serif;
    font-size: 32px;
    font-weight: bold;
    margin: 65px auto 0;
}

.date {
    background: #c6383c;
    color: white;
    border-radius: 50px;
    width: 279px;
    padding: 25px 5px;
    text-align: center;
    font-family: Georgia, serif;
    font-size: 30px;
    font-weight: bold;
    margin: 38px auto 0;
}

.secure {
    color: #32101b;
    font-family: Georgia, serif;
    font-size: 28px;
    text-align: center;
    margin-top: 67px;
}


/* SECOND PAGE */

.about {
    color: #f18b8c;
    font-size: 27px;
    margin: 33px 29px 0;
}

.event {
    color: #40e4d2;
    font-size: 21px;
    text-align: center;
    margin-top: 29px;
}

.description {
    color: white;
    font-size: 22px;
    font-weight: bold;
    line-height: 1.95;
    text-align: center;
    margin-top: 35px;
}

.details {
    color: #1755ca;
    font-size: 16px;
    font-weight: bold;
    font-style: italic;
    line-height: 1.65;
    margin: 25px 0 0 35px;
}

.register {
    background: #c6383c;
    color: white;
    font-size: 16px;
    font-weight: bold;
    font-style: italic;
    text-align: center;
    border-radius: 50px;
    padding: 22px 10px;
    width: 248px;
    margin: 30px auto;
}


/* THIRD PAGE */

.heading {
    color: #0756a3;
    font-family: monospace;
    font-size: 23px;
    font-weight: normal;
    letter-spacing: 1px;
    margin: 40px 0 0 21px;
}

.instruction {
    color: white;
    font-family: monospace;
    font-size: 15px;
    line-height: 2.6;
    margin: 17px 20px 0;
}

.yellow-box {
    background: #b9ae2b;
    width: 267px;
    height: 269px;
    margin: 12px auto 0;
    padding: 51px 10px;
}

.yellow-box ul {
    color: black;
    font-family: monospace;
    font-size: 23px;
    line-height: 1.42;
    padding-left: 20px;
}

.select-title {
    background: #dddddd;
    color: black;
    font-family: monospace;
    font-size: 14px;
    letter-spacing: 1px;
    padding: 13px 19px;
    width: 265px;
    margin: 28px auto 0;
}

.event-box {
    background: #b6b4c7;
    color: black;
    border-radius: 60px;
    width: 275px;
    height: 95px;
    padding: 15px 24px;
    font-family: monospace;
    font-size: 14px;
    line-height: 1.6;
    margin: 40px auto 0;
}

.submit {
    background: #c6383c;
    color: white;
    border-radius: 50px;
    width: 188px;
    height: 44px;
    text-align: center;
    font-size: 32px;
    margin: 30px auto 0;
}

## OUTPUT:
<img width="1227" height="892" alt="image" src="https://github.com/user-attachments/assets/85992c80-90eb-4410-8eb2-040cc3d67ab4" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
