# Ex07 Smiley Drawing using HTML5 Canvas
## Date:7-12-2026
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
```
html

<html>
<head>
    <title>HTML5 Canvas</title>
    <script src="face.js"></script>
</head>
<h1>Asnin Linin W A (26004114)</h1>
<body style="background-color: white">
    <canvas id="MyCanvas" width="800" height="600" style="border: 2px solid black;">
    </canvas>
    <script src="face.js"></script>
</body>
</html>

javascript

var c = document.getElementById("MyCanvas");
var ctx = c.getContext("2d");
ctx.beginPath();
ctx.arc(430, 247, 196, 0, 2 * Math.PI);
ctx.fillStyle = "lime";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();
ctx.beginPath();
ctx.arc(360, 205, 27, 0, 2 * Math.PI);
ctx.fillStyle = "blue";
 ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();
ctx.beginPath();
ctx.arc(500, 205, 27, 0, 2 * Math.PI);
ctx.fillStyle = "blue";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();
 ctx.beginPath();
ctx.arc(360, 205, 12, 0, 2 * Math.PI);
ctx.fillStyle = "black";
ctx.fill();
ctx.beginPath();
  ctx.arc(500, 205, 12, 0, 2 * Math.PI);
ctx.fillStyle = "black";
ctx.fill();
ctx.beginPath();
ctx.moveTo(322, 313);
ctx.lineTo(540, 313);
ctx.arc(431, 313, 109, 0, Math.PI);
ctx.lineTo(302, 303);
 ctx.fillStyle = "yellow";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();
ctx.fillStyle = "blue";
ctx.fillText("", 250, 530);
ctx.fillStyle = "blue";
ctx.fillText("", 250, 530);
ctx.fillStyle = "red";
ctx.fillText("ASNIN LIBIN (26004114)", 250, 530);


```


## OUTPUT
![alt text](<Screenshot (66).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.