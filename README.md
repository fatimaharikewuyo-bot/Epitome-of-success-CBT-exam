# Epitome-of-success-CBT-exam
Primary 5 common entrance examination questions created by Mrs Fatimah 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Epitome of Success School – Grade 5 English CBT Exam</title>
<style>
body{
    font-family: Arial, sans-serif;
    background:#f0f2f5;
    margin:0;
}
header{
    background:#fff;
    padding:15px;
    display:flex;
    align-items:center;
    border-bottom:4px solid #003366;
}
header img{
    width:70px;
    margin-right:15px;
}
header h1{
    margin:0;
    font-size:22px;
}
header p{
    margin:0;
    font-size:14px;
    color:#555;
}
.container{
    max-width:900px;
    margin:20px auto;
    background:#fff;
    padding:20px;
    border-radius:8px;
}
#timer{
    text-align:right;
    font-weight:bold;
    color:red;
}
.question{
    margin-bottom:20px;
}
.options label{
    display:block;
    padding:6px;
    border-radius:4px;
}
.correct{
    background:#c8f7c5;
}
.wrong{
    background:#f7c5c5;
}
button{
    padding:10px 20px;
    font-size:16px;
    cursor:pointer;
}
.hidden{
    display:none;
}
#result{
    margin-top:20px;
    font-size:18px;
}
</style>
</head>
<body>
<header>
    <img src="logo.png" alt="School Logo">
    <div>
        <h1>Epitome of Success School</h1>
        <p>Knowledge with Moral</p>
    </div>
</header>

<div class="container">
<p><strong>Class:</strong> Grade 5 <br><strong>Subject:</strong> English Language <br><strong>Time:</strong> 1 Hour</p>

<div id="timer">Time: 60:00</div>
<button id="startBtn" onclick="startExam()">Start Exam</button>

<form id="exam" class="hidden">

<!-- 50 QUESTIONS START -->

<!-- Question 1 -->
<div class="question" data-answer="B">
  <p>1. She ___ to school every day.</p>
  <div class="options">
    <label><input type="radio" name="q1" value="A"> go</label>
    <label><input type="radio" name="q1" value="B"> goes</label>
    <label><input type="radio" name="q1" value="C"> going</label>
    <label><input type="radio" name="q1" value="D"> gone</label>
  </div>
</div>

<!-- Question 2 -->
<div class="question" data-answer="C">
  <p>2. The plural of child is ____.</p>
  <div class="options">
    <label><input type="radio" name="q2" value="A"> childs</label>
    <label><input type="radio" name="q2" value="B"> childrens</label>
    <label><input type="radio" name="q2" value="C"> children</label>
    <label><input type="radio" name="q2" value="D"> childes</label>
  </div>
</div>

<!-- Question 3 -->
<div class="question" data-answer="B">
  <p>3. Choose the opposite of tall.</p>
  <div class="options">
    <label><input type="radio" name="q3" value="A"> long</label>
    <label><input type="radio" name="q3" value="B"> short</label>
    <label><input type="radio" name="q3" value="C"> big</label>
    <label><input type="radio" name="q3" value="D"> wide</label>
  </div>
</div>

<!-- Question 4 -->
<div class="question" data-answer="A">
  <p>4. I ___ my homework yesterday.</p>
  <div class="options">
    <label><input type="radio" name="q4" value="A"> did</label>
    <label><input type="radio" name="q4" value="B"> do</label>
    <label><input type="radio" name="q4" value="C"> done</label>
    <label><input type="radio" name="q4" value="D"> doing</label>
  </div>
</div>

<!-- Question 5 -->
<div class="question" data-answer="C">
  <p>5. Select the correct spelling.</p>
  <div class="options">
    <label><input type="radio" name="q5" value="A"> beleive</label>
    <label><input type="radio" name="q5" value="B"> belive</label>
    <label><input type="radio" name="q5" value="C"> believe</label>
    <label><input type="radio" name="q5" value="D"> believ</label>
  </div>
</div>

<!-- Question 6 -->
<div class="question" data-answer="D">
  <p>6. My mother ___ cooking every day.</p>
  <div class="options">
    <label><input type="radio" name="q6" value="A"> cook</label>
    <label><input type="radio" name="q6" value="B"> cooked</label>
    <label><input type="radio" name="q6" value="C"> cooking</label>
    <label><input type="radio" name="q6" value="D"> cooks</label>
  </div>
</div>

<!-- Question 7 -->
<div class="question" data-answer="B">
  <p>7. Which is the correct punctuation?</p>
  <div class="options">
    <label><input type="radio" name="q7" value="A"> Whats your name</label>
    <label><input type="radio" name="q7" value="B"> What's your name?</label>
    <label><input type="radio" name="q7" value="C"> Whats your name?</label>
    <label><input type="radio" name="q7" value="D"> What is your name</label>
  </div>
</div>

<!-- Question 8 -->
<div class="question" data-answer="A">
  <p>8. He ___ to the market tomorrow.</p>
  <div class="options">
    <label><input type="radio" name="q8" value="A"> will go</label>
    <label><input type="radio" name="q8" value="B"> goes</label>
    <label><input type="radio" name="q8" value="C"> went</label>
    <label><input type="radio" name="q8" value="D"> going</label>
  </div>
</div>

<!-- Question 9 -->
<div class="question" data-answer="C">
  <p>9. Choose the synonym of happy.</p>
  <div class="options">
    <label><input type="radio" name="q9" value="A"> sad</label>
    <label><input type="radio" name="q9" value="B"> angry</label>
    <label><input type="radio" name="q9" value="C"> joyful</label>
    <label><input type="radio" name="q9" value="D"> tired</label>
  </div>
</div>

<!-- Question 10 -->
<div class="question" data-answer="B">
  <p>10. I ___ breakfast at 7 am every day.</p>
  <div class="options">
    <label><input type="radio" name="q10" value="A"> ate</label>
    <label><input type="radio" name="q10" value="B"> eat</label>
    <label><input type="radio" name="q10" value="C"> will eat</label>
    <label><input type="radio" name="q10" value="D"> eating</label>
  </div>
</div>

<!-- Questions 11–50 (remaining) will follow exactly the same format -->
