# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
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

<html>
    <head>
        <title>Emoji</title>
        <style>
            canvas
            {
                border: 4px solid black;
            }
        </style>
    </head>
    <body>
        <h1>Monish (212225220066)</h1>

        <canvas id="graph" width="600" height="600"></canvas>

        <script>
            var c=document.getElementById('graph');
            var ctx=c.getContext('2d');

            ctx.beginPath();
            ctx.arc(300,300,150,0,2*Math.PI);
            ctx.fillStyle= 'yellow';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(250,250,20,0,2*Math.PI);
            ctx.fillStyle= 'white';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(250,255,15,0,2*Math.PI);
            ctx.fillStyle= 'black';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(350,250,20,0,2*Math.PI);
            ctx.fillStyle= 'white';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(350,255,15,0,2*Math.PI);
            ctx.fillStyle= 'black';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(300,300,100,0,Math.PI);
            ctx.fillStyle= 'red';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(260,247,5,0,2*Math.PI);
            ctx.fillStyle= 'white';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(360,247,5,0,2*Math.PI);
            ctx.fillStyle= 'white';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(250,260,8,0,2*Math.PI);
            ctx.fillStyle= 'white';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(350,260,8,0,2*Math.PI);
            ctx.fillStyle= 'white';
            ctx.fill();
        </script>
    </body>
</html>

~~~



## OUTPUT
![alt text](image.png)



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
