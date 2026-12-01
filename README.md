# Ex.06 Complex Problem: Restaurant Website
## Date:1-12-2026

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
home.html
<html>
<head>
    <title>Home - Spice Garden</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>

    <header>
        <div class="logo">SPICE GARDEN</div>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administrative</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Welcome to Spice Garden</h1>
        <p>Fresh ingredients, traditional recipes, and unforgettable taste.</p>
        <a href="menu.html" class="btn">Explore Our Menu</a>
    </section>

    <section class="features">
        <div class="box">
            <h3>Fresh Food</h3>
            <p>Prepared daily with hand-picked spices and organic vegetables.</p>
        </div>
        <div class="box">
            <h3>Cozy Ambience</h3>
            <p>A peaceful dining space perfect for families and friends.</p>
        </div>
        <div class="box">
            <h3>Fast Service</h3>
            <p>Quick service from our trained staff.</p>
        </div>
    </section>

    <footer>
        <p>vijayan.m26018999 &copy;</p>
    </footer>

</body>
</html>

home.css
body {
    margin: 0; 
    color: white;
    background-image:url('bg.jpg');
    background-size: cover;
    background-position: center; 
    background-attachment: fixed;
    display: flex;
    min-height: 100vh ;
    flex-direction: column;
}

header {
    position: sticky;
    top: 0;
    background-color: black;
    padding: 18px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: orange;
    letter-spacing: 2px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 30px;
    font-size: 16px;
}

nav a:hover {
    color: orange;
}

.hero {
    text-align: center;
    padding: 80px 20px 50px 20px;
}

.hero h1 {
    font-size: 48px;
    color: orange;
    margin-bottom: 15px;
    text-shadow: 3px 2px 4px black;
}

.hero p {
    font-size: 18px;
    margin-bottom: 30px;
    color: white;
    text-shadow: 1px 1px 4px black;
}

.btn {
    background-color: orange;
    color: white;
    padding: 12px 28px;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;   
}

.btn:hover {
    background-color: chocolate;
}

.features {
    display: flex;
    justify-content: center;
    gap: 25px;
    padding: 30px 40px 50px 40px;
    flex-wrap: wrap;
}

.box {
    background-color:black;
    padding: 25px;
    width: 300px;
    text-align: center;
    border-radius: 10px;
}

.box h3 {
    color: darkorange;
    margin-bottom:10px;
}
footer p
      {
        font-size: 20px ;
        font-weight : bold ;
      }

footer {
    background-color: black;
    color: white;
    text-align: center;
    padding: 1px;
    margin-top: auto;
}
menu.html
<html>
<head>
    <title>Menu - Spice Garden</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>

    <header>
        <div class="logo">SPICE GARDEN</div>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administrative</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <main>
        <h1>Our Special Menu</h1>

        <div class="menu-grid">
            <div class="item">
                <img src="biryani.jpg" alt="Chicken Biryani">
                <div class="info">
                    <h3>Chicken Biryani</h3>
                    <p>Aromatic basmati rice cooked with traditional spices.</p>
                    <span>Rs. 220</span>
                </div>
            </div>

            <div class="item">
                <img src="paneer.jpg" alt="Paneer Butter Masala">
                <div class="info">
                    <h3>Paneer Butter Masala</h3>
                    <p>Soft paneer cubes in rich tomato gravy.</p>
                    <span>Rs. 190</span>
                </div>
            </div>

            <div class="item">
                <img src="dosa.jpg" alt="Ghee Roast Dosa">
                <div class="info">
                    <h3>Ghee Roast Dosa</h3>
                    <p>Crispy golden dosa served with chutney and sambar.</p>
                    <span>Rs. 110</span>
                </div>
            </div>

            <div class="item">
                <img src="noodles.jpg" alt="Veg Hakka Noodles">
                <div class="info">
                    <h3>Veg Hakka Noodles</h3>
                    <p>Classic street-style noodles stir-fried with garlic, soy, and veggies.</p>
                    <span>Rs. 160</span>
                </div>
            </div>

            <div class="item">
                <img src="parotta.jpg" alt="Malabar Parotta">
                <div class="info">
                    <h3>Malabar Parotta</h3>
                    <p>Flaky layered flatbread served with spicy salna.</p>
                    <span>Rs. 90</span>
                </div>
            </div>

            <div class="item">
                <img src="gulab.jpg" alt="Gulab Jamun">
                <div class="info">
                    <h3>Gulab Jamun</h3>
                    <p>Warm sweet milk dumplings soaked in rose syrup.</p>
                    <span>Rs. 80</span>
                </div>
            </div>
        </div>
    </main>

    <footer>
        <p>vijayan.m26018999 &copy;</p>
    </footer>

</body>
</html>

menu.css
body {
    margin: 0;
    color: white;
    background-image: url('bg.jpg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

header {
    position: sticky;
    top: 0;
    background-color: black;
    padding: 18px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: orange;
    letter-spacing: 2px;
}

nav a {
    color: whitesmoke;
    text-decoration: none;
    margin-left: 25px;
    font-size: 16px;
}

nav a:hover {
    color: orange;
}

main {
    padding: 40px;
    max-width: 1100px;
    margin: auto;
    width: 100%;
    box-sizing: border-box;
}

h1 {
    text-align: center;
    color: orange;
    margin-bottom: 35px;
    text-shadow: 2px 2px 6px black;
}

.menu-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 25px;
}

.item {
    display: flex;
    background-color: black;
    border-radius: 8px;
    overflow: hidden;
}

.item img {
    width: 130px;
    height: 130px;
    object-fit: cover;
}

.info {
    padding: 15px;
}

.info h3 {
    margin: 0 0 8px 0;
    color: orange;
}

.info p {
    margin: 0 0 10px 0;
    font-size: 13px;
    color: white;
}

.info span {
    font-weight: bold;
    color: white;
    font-size: 15px;
}

footer p
      {
        font-size: 20px ;
        font-weight : bold ;
      }

footer {
    background-color: black;
    color: white;
    text-align: center;
    padding: 1px;
    margin-top: auto;
}
admin.html
<html>
<head>
    <title>Administrative - Spice Garden</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

    <header>
        <div class="logo">SPICE GARDEN</div>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administrative</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <main>
        <h1>Administrative Team</h1>

        <div class="team-grid">
            <div class="member">
                <img src="vijayan.m.jpeg" alt="Founder">
                <h3>Vijayan M</h3>
                <p>Founder & CEO</p>
            </div>

            <div class="member">
                <img src="person2.jpeg" alt="Head Chef">
                <h3>RAMAN GUY</h3>
                <p>Head Chef</p>
            </div>

            <div class="member">
                <img src="person3.jpg" alt="Manager">
                <h3>schin chan</h3>
                <p>Restaurant Manager</p>
            </div>

            <div class="member">
                <img src="person4.jpg" alt="Operations">
                <h3>shang shuvuang</h3>
                <p>Operations Head</p>
            </div>
        </div>
    </main>

    <footer>
        <p>vijayan.m26018999 &copy;</p>
    </footer>

</body>
</html>
admin.css
body {
    margin: 0;
    color: white;
    background-image: url('bg.jpg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

header {
    position: sticky;
    top: 0; 
    background-color: black; 
    padding: 18px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: orange;
    letter-spacing: 2px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 16px;
}

nav a:hover {
    color: orange;
}

main {
    padding: 40px;
    text-align: center;
}

h1 {
    color: orange;
    margin-bottom: 35px;
    text-shadow: 2px 2px 6px black;
}

.team-grid {
    display: flex;
    justify-content: center;
    gap: 30px;
    flex-wrap: wrap;
}

.member {
    background-color: black; 
    width: 230px;
    padding: 20px;
    border-radius: 8px;
}

.member img {
    width: 180px;
    height: 180px;
    object-fit: cover;
    border-radius: 8px;
    margin-bottom: 12px;
}

.member h3 {
    margin: 5px 0;
    color: white;
}

.member p {
    margin: 0;
    color: orange;
    font-size: 14px;
}

footer p
      {
        font-size: 20px ;
        font-weight : bold ;
      }

footer {
    background-color: black;
    color: white;
    text-align: center;
    padding: 1px;
    margin-top: auto;
}
contact.html
<html>
<head>
    <title>Contact - Spice Garden</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <header>
        <div class="logo">SPICE GARDEN</div>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Administrative</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <main>
        <h1>Contact Us</h1>

        <div class="contact-container">
            <div class="details">
                <h3>Our Location</h3>
                <p>50, 2nd street balaji avenue, chennai 600122</p>

                <h3>Phone</h3>
                <p>+91 8072419240</p>

                <h3>Email</h3>
                <p>spicegarden@gmail.com</p>

                <h3>Opening Hours</h3>
                <p>Mon - Sun: 10:00 AM to 11:00 PM</p>
            </div>
        </div>
    </main>

    <footer>
        <p>vijayan.m26018999 &copy;</p>
    </footer>

</body>
</html>
contact.css
body {
    margin: 0;
    color: white;
    background-image: url('bg.jpg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

header {
    position: sticky;
    top: 0; 
    background-color: black; 
    padding: 18px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: orange;
    letter-spacing: 2px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 16px;
}

nav a:hover {
    color: orange;
}

main {
    padding: 40px;
    text-align: center;
}

h1 {
    color: orange;
    margin-bottom: 35px;
    text-shadow: 2px 2px 6px black;
}

.team-grid {
    display: flex;
    justify-content: center;
    gap: 30px;
    flex-wrap: wrap;
}

.member {
    background-color: black; 
    width: 230px;
    padding: 20px;
    border-radius: 8px;
}

.member img {
    width: 180px;
    height: 180px;
    object-fit: cover;
    border-radius: 8px;
    margin-bottom: 12px;
}

.member h3 {
    margin: 5px 0;
    color: white;
}

.member p {
    margin: 0;
    color: orange;
    font-size: 14px;
}
.contact-container
         {
            display: flex;
            background-color : black ;  
            color : white ;
            justify-content :center;
            max-width : 500px;  
            border-radius : 5px ;
            margin: auto;      
         }

footer p
      {
        font-size: 20px ;
        font-weight : bold ;
      }

footer {
    background-color: black;
    color: white;
    text-align: center;
    padding: 1px;
    margin-top: auto;
}
```

## OUTPUT:
![alt text](<Screenshot (50).png>)
![alt text](<Screenshot (51).png>)
![alt text](<Screenshot (52).png>)
![alt text](<Screenshot (53).png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
