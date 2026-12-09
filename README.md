# Ex07 Smiley Drawing using HTML5 Canvas
## Date:07.12.26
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
<html>
<head>
<title>Smiley</title>
<style>
  body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: aquamarine;
  }
  canvas { background: white; border: 1px solid black; border-radius: 6px; }
</style>
</head>
<body>
<h1>TANISHKA U.M (26018790)</h1>
<canvas id="Canvas" width="400" height="400"></canvas>

<script>
  var ctx = document.getElementById("Canvas").getContext("2d");

  
  ctx.beginPath();
  ctx.arc(200, 200, 150, 0, Math.PI * 2);
  ctx.fillStyle = "lime";
  ctx.fill();
  ctx.lineWidth = 6;
  ctx.strokeStyle = "black";
  ctx.stroke();

  
  ctx.beginPath();
  ctx.arc(150, 160, 14, 0, Math.PI * 2);
  ctx.fillStyle = "black";
  ctx.fill();


  ctx.beginPath();
  ctx.arc(250, 160, 14, 0, Math.PI * 2);
  ctx.fillStyle = "black";
  ctx.fill();

 
  ctx.beginPath();
  ctx.arc(200, 230, 70, 0, Math.PI);
  ctx.closePath();
  ctx.fillStyle = "red";
  ctx.fill();
  ctx.lineWidth = 6;
  ctx.lineJoin = "round";
  ctx.stroke();
</script>
</body>
</html>
```
## OUTPUT
![alt text](image-1.png)
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
