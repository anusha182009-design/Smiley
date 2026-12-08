# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08-12-2026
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
~~~


<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing</title>
</head>
<body>

<canvas id="myCanvas" width="300" height="300"
style="border:1px solid black;">
</canvas>

<script>
var c = document.getElementById("myCanvas");
var ctx = c.getContext("2d");

// Face
ctx.beginPath();
ctx.arc(150, 150, 80, 0, 2 * Math.PI);
ctx.fillStyle = "yellow";
ctx.fill();
ctx.stroke();

// Left eye
ctx.beginPath();
ctx.arc(120, 125, 8, 0, 2 * Math.PI);
ctx.fillStyle = "black";
ctx.fill();

// Right eye
ctx.beginPath();
ctx.arc(180, 125, 8, 0, 2 * Math.PI);
ctx.fill();

// Smile
ctx.beginPath();
ctx.arc(150, 150, 40, 0, Math.PI);
ctx.stroke();

</script>

</body>
</html>
~~~

## OUTPUT

![alt text](<Screenshot 2026-12-08 201539.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
