# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 08-12-2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
smiley.html
```
<html>
<head>
    <title>Smiley Face</title>
</head>
<body bgcolor="lightblue">

<center>
    <canvas id="myCanvas" width="800" height="500" style="border:1px solid black;"></canvas>
</center>

<script>
    var c = document.getElementById("myCanvas");
    var ctx = c.getContext("2d");
    ctx.beginPath();
    ctx.font = "30px Arial";
    ctx.fillText("KASTHURIRAM ROSHAN G B - 26018672", 100, 50);
    ctx.beginPath();
    ctx.arc(400, 300, 150, 0, 2 * Math.PI);
    ctx.fillStyle = "yellow";
    ctx.fill();
    ctx.beginPath();
    ctx.arc(325, 250, 20, 0, 2 * Math.PI);
    ctx.fillStyle = "black";
    ctx.fill();
    ctx.beginPath();
    ctx.arc(325, 250, 25, Math.PI, 2 * Math.PI);
    ctx.strokeStyle = "black";
    ctx.lineWidth = 2;
    ctx.stroke();
    ctx.beginPath();
    ctx.arc(475, 250, 20, 0, 2 * Math.PI);
    ctx.fillStyle = "black";
    ctx.fill();
    ctx.beginPath();
    ctx.arc(475, 250, 25, Math.PI, 2 * Math.PI);
    ctx.strokeStyle = "black";
    ctx.lineWidth = 2;
    ctx.stroke();
    ctx.beginPath();
    ctx.arc(400, 300, 100, 0,Math.PI);
    ctx.strokeStyle = "black";
    ctx.lineWidth = 5;
    ctx.stroke();
</script>
</body>
</html>
```

## OUTPUT
![alt text](<Screenshot (80).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
