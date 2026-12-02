# Ex.07 Restaurant Website
## Date: 02-12-2026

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
Publish the website in the given URL.

## PROGRAM:

### index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Saffron &amp; Ember | Contemporary Bistro &amp; Grill</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container nav-wrapper">
      <a href="index.html" class="brand">
        <span class="brand-mark">S</span>
        <span>
          <span class="brand-name">Saffron &amp; Ember</span>
          <span class="brand-sub">Bistro &amp; Wood-Fired Grill</span>
        </span>
      </a>
      <nav aria-label="Main Navigation">
        <ul class="nav-links">
          <li><a href="index.html" class="active">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li><a href="admin.html">Administration</a></li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <img src="images/hero.jpg" alt="Warm candlelit interior of Saffron and Ember restaurant" class="hero-bg">
      <div class="hero-overlay"></div>
      <div class="container hero-content">
        <span class="eyebrow">Wood-Fired Craft &bull; Seasonal Ingredients</span>
        <h1>Where Warm Hospitality Meets Fire-Kissed Flavor</h1>
        <p>
          Discover thoughtfully plated contemporary dishes inspired by coastal herbs, slow-roasted spices, and locally sourced produce in an intimate dining room.
        </p>
        <div class="hero-actions">
          <a href="menu.html" class="btn btn-primary">Explore Our Menu</a>
          <a href="contact.html" class="btn btn-outline-light">Reserve a Table</a>
        </div>
        <div class="hero-meta">
          <div class="hero-meta-item">
            <strong>11:30 AM â€“ 11:00 PM</strong>
            <span>Open Daily</span>
          </div>
          <div class="hero-meta-item">
            <strong>35+ Dishes</strong>
            <span>Crafted Fresh to Order</span>
          </div>
          <div class="hero-meta-item">
            <strong>4.9 / 5</strong>
            <span>Guest Dining Rating</span>
          </div>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="section-header">
          <span class="eyebrow">Our Services</span>
          <h2>Dining Experiences Tailored to Every Occasion</h2>
          <p>From relaxed weekday lunches to milestone celebrations, our kitchen and hospitality team deliver seamless service.</p>
        </div>
        <div class="services-grid">
          <article class="service-card">
            <div class="service-icon" aria-hidden="true">&#127869;</div>
            <h3>Fine Casual Dine-In</h3>
            <p>Relax in our warm timber-and-brass dining room with open-kitchen views and attentive table service.</p>
          </article>
          <article class="service-card">
            <div class="service-icon" aria-hidden="true">&#128293;</div>
            <h3>Chef's Tasting Menu</h3>
            <p>A curated five-course seasonal journey showcasing signature wood-fired mains and house-crafted desserts.</p>
          </article>
          <article class="service-card">
            <div class="service-icon" aria-hidden="true">&#127881;</div>
            <h3>Private Events &amp; Catering</h3>
            <p>Bespoke menus and dedicated event coordinators for corporate dinners, anniversaries, and family gatherings.</p>
          </article>
          <article class="service-card">
            <div class="service-icon" aria-hidden="true">&#128717;</div>
            <h3>Express Takeaway</h3>
            <p>Eco-friendly insulated packaging ensures your favorite starters, grills, and desserts arrive piping hot.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section section-alt">
      <div class="container">
        <div class="section-header">
          <span class="eyebrow">Chef's Highlights</span>
          <h2>Signature Dishes Guests Love</h2>
          <p>A glimpse into the most requested plates coming off our hearth every evening.</p>
        </div>
        <div class="dish-grid">
          <article class="dish-card">
            <div class="dish-image-wrap">
              <img src="images/dish-chicken.jpg" alt="Saffron Herb-Roasted Chicken with creamy polenta">
              <span class="dish-badge special">Chef's Special</span>
            </div>
            <div class="dish-body">
              <div class="dish-top">
                <h3>Saffron Herb-Roasted Chicken</h3>
                <span class="dish-price">&#8377;540</span>
              </div>
              <p>Free-range chicken breast glazed with Kashmiri saffron jus, served over creamy parmesan polenta and roasted baby carrots.</p>
            </div>
          </article>

          <article class="dish-card">
            <div class="dish-image-wrap">
              <img src="images/dish-paneer.jpg" alt="Smoked Charcoal Paneer Tikka Platter with garlic naan">
              <span class="dish-badge veg">Vegetarian</span>
            </div>
            <div class="dish-body">
              <div class="dish-top">
                <h3>Smoked Paneer Tikka Platter</h3>
                <span class="dish-price">&#8377;420</span>
              </div>
              <p>Artisanal cottage cheese marinated in roasted cumin yogurt, charred over oak embers, paired with mint chutney and warm garlic naan.</p>
            </div>
          </article>

          <article class="dish-card">
            <div class="dish-image-wrap">
              <img src="images/dish-dessert.jpg" alt="Molten Dark Chocolate Lava Cake with vanilla gelato">
              <span class="dish-badge veg">House Favorite</span>
            </div>
            <div class="dish-body">
              <div class="dish-top">
                <h3>Molten Chocolate Lava Cake</h3>
                <span class="dish-price">&#8377;310</span>
              </div>
              <p>Warm 70% dark chocolate cake with a cardamom-infused molten center, crowned with vanilla bean gelato and fresh raspberries.</p>
            </div>
          </article>
        </div>
        <div style="text-align: center; margin-top: 2.5rem;">
          <a href="menu.html" class="btn btn-outline-dark">View Full Menu</a>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="cta-strip">
          <div>
            <h2>Planning Dinner Tonight?</h2>
            <p>Book your table in advance for weekend evenings or reach out to our team for private dining inquiries.</p>
          </div>
          <a href="contact.html" class="btn btn-primary">Book a Table</a>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <p>&copy; 2026 Saffron &amp; Ember Restaurant. Designed &amp; Developed for Ex.07 Web Application Development.</p>
      <div class="footer-links">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### menu.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Menu | Saffron &amp; Ember</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container nav-wrapper">
      <a href="index.html" class="brand">
        <span class="brand-mark">S</span>
        <span>
          <span class="brand-name">Saffron &amp; Ember</span>
          <span class="brand-sub">Bistro &amp; Wood-Fired Grill</span>
        </span>
      </a>
      <nav aria-label="Main Navigation">
        <ul class="nav-links">
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html" class="active">Menu</a></li>
          <li><a href="admin.html">Administration</a></li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="page-banner">
      <div class="container">
        <span class="eyebrow">Seasonal Kitchen</span>
        <h1>Our Culinary Menu</h1>
        <p>Every plate is prepared to order using fresh regional produce, house-ground spices, and open-hearth cooking.</p>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="menu-category">
          <div class="category-title">
            <h2>Signature Plates</h2>
            <span class="category-line"></span>
          </div>
          <div class="dish-grid">
            <article class="dish-card">
              <div class="dish-image-wrap">
                <img src="images/dish-starter.jpg" alt="Truffle Mushroom Bruschetta on toasted sourdough">
                <span class="dish-badge veg">Starter &bull; Veg</span>
              </div>
              <div class="dish-body">
                <div class="dish-top">
                  <h3>Truffle Mushroom Bruschetta</h3>
                  <span class="dish-price">&#8377;340</span>
                </div>
                <p>Wild forest mushrooms sautÃ©ed with thyme and white truffle oil over charred sourdough, finished with aged parmesan.</p>
              </div>
            </article>

            <article class="dish-card">
              <div class="dish-image-wrap">
                <img src="images/dish-paneer.jpg" alt="Smoked Charcoal Paneer Tikka Platter">
                <span class="dish-badge veg">Grill &bull; Veg</span>
              </div>
              <div class="dish-body">
                <div class="dish-top">
                  <h3>Smoked Paneer Tikka Platter</h3>
                  <span class="dish-price">&#8377;420</span>
                </div>
                <p>Char-grilled cottage cheese skewers with roasted bell peppers, pickled onions, mint chutney, and garlic naan.</p>
              </div>
            </article>

            <article class="dish-card">
              <div class="dish-image-wrap">
                <img src="images/dish-chicken.jpg" alt="Saffron Herb-Roasted Chicken">
                <span class="dish-badge special">Chef's Special</span>
              </div>
              <div class="dish-body">
                <div class="dish-top">
                  <h3>Saffron Herb-Roasted Chicken</h3>
                  <span class="dish-price">&#8377;540</span>
                </div>
                <p>Tender roasted chicken breast with saffron pan jus, charred lemon, honey-glazed carrots, and creamy polenta.</p>
              </div>
            </article>

            <article class="dish-card">
              <div class="dish-image-wrap">
                <img src="images/dish-salmon.jpg" alt="Pan-Seared Lemon Butter Salmon">
                <span class="dish-badge special">Seafood</span>
              </div>
              <div class="dish-body">
                <div class="dish-top">
                  <h3>Pan-Seared Lemon Salmon</h3>
                  <span class="dish-price">&#8377;690</span>
                </div>
                <p>Crispy-skin Atlantic salmon fillet with lemon-dill butter emulsion, grilled asparagus spears, and herb oil.</p>
              </div>
            </article>

            <article class="dish-card">
              <div class="dish-image-wrap">
                <img src="images/dish-dessert.jpg" alt="Molten Dark Chocolate Lava Cake">
                <span class="dish-badge veg">Dessert &bull; Veg</span>
              </div>
              <div class="dish-body">
                <div class="dish-top">
                  <h3>Molten Chocolate Lava Cake</h3>
                  <span class="dish-price">&#8377;310</span>
                </div>
                <p>Rich dark chocolate cake with a warm molten center, served alongside vanilla bean gelato and fresh berries.</p>
              </div>
            </article>
          </div>
        </div>

        <div class="menu-category">
          <div class="category-title">
            <h2>Starters &amp; Small Plates</h2>
            <span class="category-line"></span>
          </div>
          <div class="menu-list-grid">
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Roasted Tomato &amp; Basil Bisque</h3>
                <span class="dish-price">&#8377;240</span>
              </div>
              <p>Slow-roasted heirloom tomatoes blended with sweet basil, cream swirl, and garlic herb croutons.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Crispy Lotus Stem Honey Chili</h3>
                <span class="dish-price">&#8377;320</span>
              </div>
              <p>Thinly sliced lotus root tossed in toasted sesame, smoked chili glaze, and scallion curls.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Pepper-Crusted Calamari</h3>
                <span class="dish-price">&#8377;390</span>
              </div>
              <p>Lightly dusted tender squid rings flash-fried with curry leaves and served with roasted garlic aioli.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Mediterranean Mezze Board</h3>
                <span class="dish-price">&#8377;380</span>
              </div>
              <p>Whipped hummus, smoky baba ghanoush, marinated olives, falafel bites, and warm pita bread.</p>
            </div>
          </div>
        </div>

        <div class="menu-category">
          <div class="category-title">
            <h2>Mains &amp; Wood-Fired Specialties</h2>
            <span class="category-line"></span>
          </div>
          <div class="menu-list-grid">
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Awadhi Saffron Dum Biryani</h3>
                <span class="dish-price">&#8377;480</span>
              </div>
              <p>Fragrant aged basmati rice slow-cooked under a pastry seal with spiced tender meat or vegetables and burani raita.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Burrata &amp; Heirloom Flatbread</h3>
                <span class="dish-price">&#8377;450</span>
              </div>
              <p>Wood-fired sourdough crust topped with San Marzano sauce, creamy burrata, basil pesto, and balsamic glaze.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Slow-Braised Lamb Shank</h3>
                <span class="dish-price">&#8377;720</span>
              </div>
              <p>Six-hour rosemary and red-spice braised lamb shank served over velvety garlic mashed potatoes.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Wild Mushroom &amp; Sage Risotto</h3>
                <span class="dish-price">&#8377;460</span>
              </div>
              <p>Creamy Arborio rice simmered in vegetable stock with porcini mushrooms, crispy sage, and parmesan.</p>
            </div>
          </div>
        </div>

        <div class="menu-category">
          <div class="category-title">
            <h2>Artisanal Beverages &amp; Desserts</h2>
            <span class="category-line"></span>
          </div>
          <div class="menu-list-grid">
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Saffron Pistachio Tiramisu</h3>
                <span class="dish-price">&#8377;330</span>
              </div>
              <p>Espresso-soaked ladyfingers layered with saffron mascarpone cream and crushed roasted pistachios.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Smoked Cinnamon Cold Brew</h3>
                <span class="dish-price">&#8377;210</span>
              </div>
              <p>18-hour single-origin cold brew infused with toasted Ceylon cinnamon and orange peel.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Hibiscus &amp; Ginger Cooler</h3>
                <span class="dish-price">&#8377;190</span>
              </div>
              <p>House-brewed hibiscus tea shaken with fresh ginger syrup, lime juice, and sparkling water.</p>
            </div>
            <div class="menu-list-item">
              <div class="menu-list-head">
                <h3>Classic CrÃ¨me BrÃ»lÃ©e</h3>
                <span class="dish-price">&#8377;290</span>
              </div>
              <p>Silky Madagascar vanilla bean custard finished with a crisp caramelized raw sugar crust.</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <p>&copy; 2026 Saffron &amp; Ember Restaurant. Designed &amp; Developed for Ex.07 Web Application Development.</p>
      <div class="footer-links">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### admin.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Administration | Saffron &amp; Ember</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container nav-wrapper">
      <a href="index.html" class="brand">
        <span class="brand-mark">S</span>
        <span>
          <span class="brand-name">Saffron &amp; Ember</span>
          <span class="brand-sub">Bistro &amp; Wood-Fired Grill</span>
        </span>
      </a>
      <nav aria-label="Main Navigation">
        <ul class="nav-links">
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li><a href="admin.html" class="active">Administration</a></li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="page-banner">
      <div class="container">
        <span class="eyebrow">Leadership &amp; Culinary Team</span>
        <h1>Meet the People Behind the Hearth</h1>
        <p>Our chefs, managers, and hospitality specialists bring decades of culinary passion and warmth to every guest table.</p>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="team-grid">
          <article class="team-card">
            <div class="team-avatar gold" aria-hidden="true">AR</div>
            <span class="team-role">Founder &amp; Managing Director</span>
            <h3>Arjun Raghavan</h3>
            <p>Hospitality entrepreneur with 15+ years building contemporary dining concepts rooted in sustainable farm-to-table partnerships.</p>
          </article>

          <article class="team-card">
            <div class="team-avatar" aria-hidden="true">MN</div>
            <span class="team-role">Executive Chef</span>
            <h3>Meera Nair</h3>
            <p>Trained in Mumbai and Lyon, Chef Meera leads menu innovation, blending traditional Indian aromatics with wood-fired bistro craft.</p>
          </article>

          <article class="team-card">
            <div class="team-avatar" aria-hidden="true">DK</div>
            <span class="team-role">Head of Grill &amp; Hearth</span>
            <h3>Devansh Kulkarni</h3>
            <p>Specialist in live-fire cooking and slow-braising techniques who oversees our oak-fired hearth and signature grill selections.</p>
          </article>

          <article class="team-card">
            <div class="team-avatar gold" aria-hidden="true">PS</div>
            <span class="team-role">Head Pastry Chef</span>
            <h3>Priya Subramanian</h3>
            <p>Artisanal chocolatier and patissier crafting our house desserts, sourdough breads, and seasonal gelatos from scratch daily.</p>
          </article>

          <article class="team-card">
            <div class="team-avatar" aria-hidden="true">RV</div>
            <span class="team-role">Operations Manager</span>
            <h3>Rohan Verma</h3>
            <p>Ensures seamless dining room flow, quality assurance, and guest satisfaction across daily service and private events.</p>
          </article>

          <article class="team-card">
            <div class="team-avatar" aria-hidden="true">SA</div>
            <span class="team-role">Guest Relations &amp; Events Lead</span>
            <h3>Sneha Abraham</h3>
            <p>Coordinates bespoke celebrations, corporate dining packages, and personalized hospitality experiences for our guests.</p>
          </article>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <p>&copy; 2026 Saffron &amp; Ember Restaurant. Designed &amp; Developed for Ex.07 Web Application Development.</p>
      <div class="footer-links">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### contact.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact Us | Saffron &amp; Ember</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container nav-wrapper">
      <a href="index.html" class="brand">
        <span class="brand-mark">S</span>
        <span>
          <span class="brand-name">Saffron &amp; Ember</span>
          <span class="brand-sub">Bistro &amp; Wood-Fired Grill</span>
        </span>
      </a>
      <nav aria-label="Main Navigation">
        <ul class="nav-links">
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li><a href="admin.html">Administration</a></li>
          <li><a href="contact.html" class="active">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="page-banner">
      <div class="container">
        <span class="eyebrow">Reservations &amp; Inquiries</span>
        <h1>Visit Us or Book a Table</h1>
        <p>We would love to host you. Reserve a table online or get in touch with our team for private events and catering.</p>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="contact-grid">
          <div class="info-panel">
            <h2>Restaurant Information</h2>
            <p class="info-lead">Located in the heart of Anna Nagar, with complimentary valet parking available every evening.</p>
            <ul class="info-list">
              <li class="info-item">
                <span class="info-icon" aria-hidden="true">&#128205;</span>
                <div>
                  <strong>Address</strong>
                  <span>42 Heritage Avenue, 2nd Main Road, Anna Nagar, Chennai â€“ 600040</span>
                </div>
              </li>
              <li class="info-item">
                <span class="info-icon" aria-hidden="true">&#128222;</span>
                <div>
                  <strong>Phone</strong>
                  <span>+91 44 2628 4910 &bull; +91 98402 71543</span>
                </div>
              </li>
              <li class="info-item">
                <span class="info-icon" aria-hidden="true">&#9993;</span>
                <div>
                  <strong>Email</strong>
                  <span>reservations@saffronandember.in</span>
                </div>
              </li>
              <li class="info-item">
                <span class="info-icon" aria-hidden="true">&#128339;</span>
                <div>
                  <strong>Opening Hours</strong>
                  <span>Monday â€“ Friday: 11:30 AM â€“ 10:30 PM</span>
                  <span>Saturday â€“ Sunday: 11:30 AM â€“ 11:30 PM</span>
                </div>
              </li>
            </ul>
          </div>

          <div class="form-panel">
            <h2>Reserve a Table</h2>
            <p class="info-lead">Fill out the details below and our hospitality desk will confirm your reservation shortly.</p>
            <form action="#" method="post" class="form-grid">
              <div class="form-row">
                <div class="field">
                  <label for="guest-name">Full Name</label>
                  <input type="text" id="guest-name" name="name" placeholder="e.g. Karthik Sundaram" required>
                </div>
                <div class="field">
                  <label for="guest-phone">Phone Number</label>
                  <input type="tel" id="guest-phone" name="phone" placeholder="+91 98765 43210" required>
                </div>
              </div>

              <div class="field">
                <label for="guest-email">Email Address</label>
                <input type="email" id="guest-email" name="email" placeholder="you@example.com" required>
              </div>

              <div class="form-row">
                <div class="field">
                  <label for="visit-date">Preferred Date</label>
                  <input type="date" id="visit-date" name="date" required>
                </div>
                <div class="field">
                  <label for="guest-count">Number of Guests</label>
                  <select id="guest-count" name="guests">
                    <option value="2">2 Guests</option>
                    <option value="4">4 Guests</option>
                    <option value="6">6 Guests</option>
                    <option value="8+">8+ Guests (Private Dining)</option>
                  </select>
                </div>
              </div>

              <div class="field">
                <label for="notes">Special Requests</label>
                <textarea id="notes" name="notes" placeholder="Dietary preferences, birthday celebration, window seating..."></textarea>
              </div>

              <button type="submit" class="btn btn-primary">Confirm Reservation Request</button>
            </form>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <p>&copy; 2026 Saffron &amp; Ember Restaurant. Designed &amp; Developed for Ex.07 Web Application Development.</p>
      <div class="footer-links">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### styles.css
```css
/* ==========================================================================
   Saffron & Ember â€” Contemporary Bistro & Grill
   Ex.07 Restaurant Website Stylesheet
   ========================================================================== */

:root {
  --bg-cream: #faf6f0;
  --bg-warm: #f2ebe1;
  --bg-dark: #1a1412;
  --bg-dark-elevated: #261e1b;
  --surface: #ffffff;
  --text-primary: #1f1916;
  --text-secondary: #5c5048;
  --text-light: #f6efe6;
  --text-muted-dark: #b9aba0;
  --accent: #c87928;
  --accent-hover: #a8621a;
  --accent-soft: #f5e6d3;
  --terracotta: #b24525;
  --veg-green: #2d6a4f;
  --border: #e5dbd0;
  --border-dark: rgba(255, 255, 255, 0.12);
  --shadow-sm: 0 2px 10px rgba(26, 20, 18, 0.06);
  --shadow-md: 0 12px 30px rgba(26, 20, 18, 0.09);
  --radius-sm: 8px;
  --radius-md: 14px;
  --radius-lg: 20px;
  --max-width: 1160px;
}

*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: "DM Sans", "Segoe UI", system-ui, -apple-system, sans-serif;
  background-color: var(--bg-cream);
  color: var(--text-primary);
  line-height: 1.65;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

h1, h2, h3, h4, .brand-name {
  font-family: "Playfair Display", Georgia, "Times New Roman", serif;
  line-height: 1.2;
  letter-spacing: -0.01em;
}

img {
  max-width: 100%;
  display: block;
}

a {
  color: inherit;
  text-decoration: none;
}

.container {
  width: min(92%, var(--max-width));
  margin-inline: auto;
}

/* ---------- Header & Navigation ---------- */
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(26, 20, 18, 0.94);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-dark);
}

.nav-wrapper {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 0;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: var(--text-light);
}

.brand-mark {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--terracotta));
  display: grid;
  place-items: center;
  font-family: "Playfair Display", Georgia, serif;
  font-weight: 700;
  font-size: 1.15rem;
  color: #fff;
  box-shadow: 0 4px 12px rgba(200, 121, 40, 0.35);
}

.brand-name {
  font-size: 1.35rem;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.brand-sub {
  display: block;
  font-family: "DM Sans", sans-serif;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  color: var(--accent);
}

.nav-links {
  list-style: none;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.nav-links a {
  display: inline-block;
  padding: 0.5rem 1rem;
  border-radius: 999px;
  font-size: 0.92rem;
  font-weight: 500;
  color: var(--text-muted-dark);
  transition: color 0.2s ease, background-color 0.2s ease;
}

.nav-links a:hover {
  color: var(--text-light);
  background: rgba(255, 255, 255, 0.08);
}

.nav-links a.active {
  color: #fff;
  background: var(--accent);
}

/* ---------- Buttons ---------- */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.8rem 1.6rem;
  border-radius: 999px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  border: 2px solid transparent;
  transition: transform 0.2s ease, background-color 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.btn:hover {
  transform: translateY(-2px);
}

.btn-primary {
  background: var(--accent);
  color: #fff;
}

.btn-primary:hover {
  background: var(--accent-hover);
}

.btn-outline-light {
  border-color: rgba(246, 239, 230, 0.55);
  color: var(--text-light);
  background: rgba(26, 20, 18, 0.35);
}

.btn-outline-light:hover {
  border-color: #fff;
  background: rgba(255, 255, 255, 0.12);
}

.btn-outline-dark {
  border-color: var(--text-primary);
  color: var(--text-primary);
  background: transparent;
}

.btn-outline-dark:hover {
  background: var(--text-primary);
  color: #fff;
}

/* ---------- Hero Section ---------- */
.hero {
  position: relative;
  min-height: 76vh;
  display: flex;
  align-items: center;
  background: var(--bg-dark);
  color: var(--text-light);
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.48;
  transform: scale(1.02);
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    rgba(26, 20, 18, 0.92) 0%,
    rgba(26, 20, 18, 0.72) 55%,
    rgba(26, 20, 18, 0.42) 100%
  );
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 650px;
  padding: 5rem 0;
}

.eyebrow {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: var(--accent);
  margin-bottom: 1rem;
}

.hero h1 {
  font-size: clamp(2.4rem, 5vw, 4rem);
  font-weight: 700;
  margin-bottom: 1.2rem;
  color: #fff;
}

.hero p {
  font-size: 1.1rem;
  color: #e4d8cc;
  margin-bottom: 2rem;
  max-width: 560px;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.hero-meta {
  display: flex;
  gap: 2.25rem;
  flex-wrap: wrap;
  margin-top: 3rem;
  padding-top: 1.75rem;
  border-top: 1px solid var(--border-dark);
}

.hero-meta-item strong {
  display: block;
  font-family: "Playfair Display", Georgia, serif;
  font-size: 1.35rem;
  color: #fff;
}

.hero-meta-item span {
  font-size: 0.84rem;
  color: var(--text-muted-dark);
}

/* ---------- Page Banner (Inner Pages) ---------- */
.page-banner {
  background: var(--bg-dark);
  color: var(--text-light);
  padding: 4rem 0 3.5rem;
  border-bottom: 3px solid var(--accent);
  text-align: center;
}

.page-banner h1 {
  font-size: clamp(2rem, 4vw, 3rem);
  color: #fff;
  margin-bottom: 0.75rem;
}

.page-banner p {
  color: var(--text-muted-dark);
  max-width: 620px;
  margin-inline: auto;
  font-size: 1.04rem;
}

/* ---------- Generic Sections ---------- */
.section {
  padding: 4.5rem 0;
}

.section-alt {
  background: var(--bg-warm);
}

.section-header {
  text-align: center;
  max-width: 640px;
  margin: 0 auto 3rem;
}

.section-header h2 {
  font-size: clamp(1.85rem, 3.2vw, 2.5rem);
  margin-bottom: 0.75rem;
}

.section-header p {
  color: var(--text-secondary);
}

/* ---------- Feature / Service Cards ---------- */
.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.service-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 2rem 1.65rem;
  box-shadow: var(--shadow-sm);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.service-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
}

.service-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  background: var(--accent-soft);
  color: var(--accent-hover);
  display: grid;
  place-items: center;
  font-size: 1.4rem;
  margin-bottom: 1.2rem;
}

.service-card h3 {
  font-size: 1.25rem;
  margin-bottom: 0.55rem;
}

.service-card p {
  font-size: 0.94rem;
  color: var(--text-secondary);
}

/* ---------- Dish Cards (Home Preview & Menu) ---------- */
.dish-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
  gap: 1.75rem;
}

.dish-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: var(--shadow-sm);
  display: flex;
  flex-direction: column;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.dish-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
}

.dish-image-wrap {
  position: relative;
  height: 215px;
  overflow: hidden;
  background: var(--bg-dark-elevated);
}

.dish-image-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.dish-card:hover .dish-image-wrap img {
  transform: scale(1.05);
}

.dish-badge {
  position: absolute;
  top: 0.85rem;
  left: 0.85rem;
  padding: 0.28rem 0.7rem;
  border-radius: 999px;
  font-size: 0.74rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  background: rgba(26, 20, 18, 0.82);
  color: #fff;
}

.dish-badge.veg {
  background: var(--veg-green);
}

.dish-badge.special {
  background: var(--accent);
}

.dish-body {
  padding: 1.35rem 1.45rem 1.5rem;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.dish-top {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
}

.dish-top h3 {
  font-size: 1.2rem;
}

.dish-price {
  font-weight: 700;
  font-size: 1.05rem;
  color: var(--accent-hover);
  white-space: nowrap;
}

.dish-body p {
  font-size: 0.92rem;
  color: var(--text-secondary);
}

/* ---------- Menu Text List (Additional Items) ---------- */
.menu-category {
  margin-bottom: 3.5rem;
}

.menu-category:last-child {
  margin-bottom: 0;
}

.category-title {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.75rem;
}

.category-title h2 {
  font-size: 1.75rem;
  white-space: nowrap;
}

.category-line {
  height: 1px;
  background: var(--border);
  flex: 1;
}

.menu-list-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.25rem;
}

.menu-list-item {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 1.2rem 1.35rem;
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.menu-list-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 1rem;
}

.menu-list-head h3 {
  font-size: 1.08rem;
}

.menu-list-item p {
  font-size: 0.9rem;
  color: var(--text-secondary);
}

/* ---------- Hours & CTA Strip ---------- */
.cta-strip {
  background: var(--bg-dark);
  color: var(--text-light);
  border-radius: var(--radius-lg);
  padding: 3rem 2.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  flex-wrap: wrap;
}

.cta-strip h2 {
  font-size: clamp(1.6rem, 3vw, 2.2rem);
  color: #fff;
  margin-bottom: 0.5rem;
}

.cta-strip p {
  color: var(--text-muted-dark);
  max-width: 540px;
}

/* ---------- Administration / Team Cards ---------- */
.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
  gap: 1.75rem;
}

.team-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 2rem 1.75rem;
  text-align: center;
  box-shadow: var(--shadow-sm);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.team-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
}

.team-avatar {
  width: 88px;
  height: 88px;
  border-radius: 50%;
  margin: 0 auto 1.25rem;
  display: grid;
  place-items: center;
  font-family: "Playfair Display", Georgia, serif;
  font-size: 1.7rem;
  font-weight: 700;
  color: #fff;
  background: linear-gradient(135deg, #2c211d, #5a3c2e);
  border: 3px solid var(--accent-soft);
  box-shadow: 0 6px 16px rgba(26, 20, 18, 0.14);
}

.team-avatar.gold {
  background: linear-gradient(135deg, var(--accent), var(--terracotta));
}

.team-role {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--accent-hover);
  margin-bottom: 0.35rem;
}

.team-card h3 {
  font-size: 1.35rem;
  margin-bottom: 0.65rem;
}

.team-card p {
  font-size: 0.92rem;
  color: var(--text-secondary);
}

/* ---------- Contact Layout ---------- */
.contact-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
  gap: 2.25rem;
  align-items: start;
}

.info-panel,
.form-panel {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 2.25rem;
  box-shadow: var(--shadow-sm);
}

.info-panel h2,
.form-panel h2 {
  font-size: 1.65rem;
  margin-bottom: 0.65rem;
}

.info-lead {
  color: var(--text-secondary);
  margin-bottom: 1.75rem;
  font-size: 0.95rem;
}

.info-list {
  list-style: none;
  display: grid;
  gap: 1.25rem;
}

.info-item {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
  padding-bottom: 1.15rem;
  border-bottom: 1px solid var(--border);
}

.info-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.info-icon {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: var(--accent-soft);
  color: var(--accent-hover);
  display: grid;
  place-items: center;
  flex-shrink: 0;
  font-size: 1.1rem;
}

.info-item strong {
  display: block;
  font-size: 0.92rem;
  margin-bottom: 0.2rem;
}

.info-item span {
  display: block;
  font-size: 0.92rem;
  color: var(--text-secondary);
}

.form-grid {
  display: grid;
  gap: 1.15rem;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 1rem;
}

.field label {
  display: block;
  font-size: 0.86rem;
  font-weight: 600;
  margin-bottom: 0.4rem;
  color: var(--text-primary);
}

.field input,
.field select,
.field textarea {
  width: 100%;
  padding: 0.75rem 0.95rem;
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  font: inherit;
  font-size: 0.94rem;
  background: var(--bg-cream);
  color: var(--text-primary);
  transition: border-color 0.2s ease, background-color 0.2s ease;
}

.field input:focus,
.field select:focus,
.field textarea:focus {
  outline: none;
  border-color: var(--accent);
  background: #fff;
}

.field textarea {
  min-height: 110px;
  resize: vertical;
}

/* ---------- Footer ---------- */
.site-footer {
  margin-top: auto;
  background: var(--bg-dark);
  color: var(--text-muted-dark);
  padding: 2.5rem 0;
  border-top: 1px solid var(--border-dark);
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1.25rem;
  flex-wrap: wrap;
  font-size: 0.9rem;
}

.footer-links {
  display: flex;
  gap: 1.25rem;
  flex-wrap: wrap;
}

.footer-links a:hover {
  color: var(--accent);
}

/* ---------- Responsive Tweaks ---------- */
@media (max-width: 680px) {
  .hero {
    min-height: 64vh;
  }

  .hero-content {
    padding: 3.5rem 0;
  }

  .cta-strip {
    padding: 2rem 1.5rem;
  }

  .info-panel,
  .form-panel {
    padding: 1.5rem;
  }
}
```

## OUTPUT:

### Home Page
![Home Page](screenshots/home.png)

### Menu Page
![Menu Page](screenshots/menu.png)

### Administration Page
![Administration Page](screenshots/admin.png)

### Contact Us Page
![Contact Us Page](screenshots/contact.png)

## RESULT:
The program for designing a restaurant website using HTML and CSS is completed successfully.