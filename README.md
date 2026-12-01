# Ex.06 Complex Problem: Restaurant Website
## Date:30.11.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
rstaurant.html
<html>
    <head>
        <title> Restaurant Website </title>
        <link href="restaurant.css" rel="stylesheet">
         <div class="dead">
          <a href="home.html">Home</a>
          <a href="Admin.html">Admin</a>
          <a href="Menu.html">Menu</a>
          <a href="contact.html">Contact</a>
         </div>
      
    </head>
    <body>
        <h1>SILVEN MOON</h1>
        <h2> All time German Wonder</h2>
        <h3 id="id1"> Big German Flavour,Bold Berlin </h3>
        <h3 id="id2"> Restaurant where Heaven Gets Jealous </h3>
        <img src="img1.jpeg" alt="My image" align="right" width="600" height="400">
        <img src="img2.jpeg" alt="My image" align="left" width="600" height="400">
     <footer>
        <p>TRILOKESH JEYANTH V(26007595)</p>
     </footer>
    </body>
</html>
restaurant.css
body
{
    background-image:url('bard.jpeg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
h1
{
    font-size: 100px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
h2
{
    font-size: 28px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
#id1
{
    font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: center;
    line-height: 2;
    color:white;
}
#id2
{
    font-size: 28px;
    font-weight: bold;
    font-style: oblique;
    text-align: center;
    line-height: 2;
    color:white;
}
.dead
{
    position: absolute;
    right: 100px;
    justify-content: space-around;
    font-size: 40px;
}
p
{
    font-size: 20px;
    font-weight: bold;
    font-style: oblique;
    text-align: center;
    line-height: 2;
    color:white;
}
menu.html
<html>
    <head> 
         <div class="dead3">
          <a href="restaurant.css">Home</a>
          <a href="Admin.html">Admin</a>
          <a href="menu.html">Menu</a>
          <a href="contact.html">Contact</a>
         </div>
         <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <h1> Menu </h1>
    <div class="menu">
         <div class="card">
             <img src="piz.jpg.jpeg">
             <h3> Pizza Margherita </h3>
             <p>Rs.190</p>
         </div>
             <div class="card">
              <img src="spag.jpeg">
              <h3> Spaghetti Carbonara </h3>
              <p> Rs.180</p>
             </div>
             <div class="card">
              <img src="lasagna.jpeg">
              <h3> Lasagna al Forno </h3>
              <p> Rs.220</p>
             </div>
             <div class="card">
              <img src="risotto.jpeg">
              <h3>  Risotto </h3>
              <p> Rs.200 </p>
             </div>
             
         
    </div>
     <footer>
        <p> TRILOKESH JEYANTH V (26007595)</p>
     </footer>
    </body>
    </body>
</html>

menu.css

body
{
    background-image:url('bard.jpeg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
h1
{
    font-size: 100px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
.card
{
    flex: 1;
    min-width: 140px;
    background: rgba(255255,255,0.85);
    border-radius: 12px;
    padding: 12px;
    text-align: center;
}
.card img{
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 12px;
}
.card h3
{
    margin: 10px 0 4px;
    color: white;
}
.card p
{
    margin: 0;
    font-size: 14px;
    color: white;
}
.menu
{
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 15px;
    justify-content: center;
    padding: 40px 20px;
}
.dead3
{
    position: absolute;
    right: 100px;
    justify-content: space-around;
    font-size: 22px;
}

admin.html

<html>
    <head>
         <link href="admin.css" rel="stylesheet">
         <div class="dead3">
          <a href="home.html">Home</a>
          <a href="Admin.html">Admin</a>
          <a href="Menu.html">Menu</a>
          <a href="contact.html">Contact</a>
         </div>
    </head>
    <body>
        <h1>Administration Team</h1>
        <div class="persons">
         <div class="p1">
             <img src="lokesh1.jpeg">
             <h3> TRILOKESH JEYANTH V</h3>
             <p>CEO</p>
         </div>
             <div class="p1">
             <img src="speed.webp">
             <h3> SPEED</h3>
             <p> Marketing Manager</p>
             </div>
             <div class="p1">
             <img src="logan.jpg">
             <h3> Logan Paul</h3>
             <p> Operation manager</p>
             </div>
             <div class="p1">
             <img src="rock.jpg">
             <h3> Rock </h3>
             <p> HR Manager</p>
             </div>
             
            
         
    </div>
     <footer>
        <p>TRILOKESH JEYANTH V (26007595)</p>
     </footer>
    </body>
    </body>
</html>

admin.css

body
{
    background-image:url('bard.jpeg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
.dead3
{
    position: absolute;
    right: 100px;
    justify-content: space-around;
    font-size: 30px;
}
h1
{
    font-size: 160px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
.p1
{
    flex: 1;
    min-width: 140px;
    background: rgba(255255,255,0.85);
    border-radius: 12px;
    padding: 12px;
    text-align: center;
}
.p1 img{
    width: 100%;
    height: 500px;
    object-fit: cover;
    border-radius: 12px;
}
.p1 h3
{
    margin: 10px 0 4px;
    color: white;
}
.p1 p
{
    margin: 0;
    font-size: 14px;
    color: white;
}
.persons
{
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 15px;
    justify-content: center;
    padding: 40px 20px;
}

contact.html

<html>
    <head>
        <link href="contact.css" rel="stylesheet">
      <div class="dead2">
          <a href="rstaurant.html">Home</a>
          <a href="Admin.html">Admin</a>
          <a href="Menu.html">Menu</a>
          <a href="contact.html">Contact</a>
        </div>
    </head>
    <body>
        <h1> Contact </h1>
        <h2 id="de1"> Visit us at: </h2>
        <h3 id="de2">
            24,James,<br></br>
            Alstadt,<br></br>
            80331 Talian,
            Bavaria,
            Italy.
        </h3>
        <h2 id="de3"> Phone:</h2>
        <h3 id="de4">+91 98765 43210</h3>
        <h2 id="de5">Email ID:</h2>
        <h3 id="de6">silvenmoon@gmail.com</h3>
      <footer>
        <p>TRILOKESH JEYANTH V(26007595)</p>
     </footer>
    </body>
    </body>
</html>

contact.css

body
{
    background-image:url('bard.jpeg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
.dead2
{
    position: absolute;
    right: 100px;
    justify-content: space-around;
    font-size: 40px;
}
h1
{
    font-size: 160px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
#de1
{
    font-size: 60px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:white;
}
#de2
{
    font-size: 40px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:bisque;
}
#de3
{
     font-size: 60px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:white;
}
#de4
{
     font-size: 40px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:white
}
#de5
{
     font-size: 60px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:white;
}
#de6
{
    font-size: 40px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:white;
}
```


## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
