 <!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>High Frequency Streetwear</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <!-- Top Bar -->
  <header class="header" id="top">
    <div class="container header__inner">
      <a class="brand" href="#top">
        <span class="brand__mark">HF</span>
        <span class="brand__text">High Frequency Streetwear</span>
      </a>

      <nav class="nav" aria-label="Main navigation">
        <button class="nav__toggle" id="navToggle" aria-label="Toggle menu" aria-expanded="false">
          ☰
        </button>
        <ul class="nav__list" id="navList">
          <li><a href="#shop" class="nav__link">Shop</a></li>
          <li><a href="#about" class="nav__link">About</a></li>
          <li><a href="#contact" class="nav__link">Contact</a></li>
          <li class="nav__cart">
            <button class="cartBtn" id="cartBtn" aria-label="Cart">
              Cart <span class="badge" id="cartCount">0</span>
            </button>
          </li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- Hero -->
  <main>
    <section class="hero">
      <div class="container hero__inner">
        <div class="hero__copy">
          <p class="kicker">Banksy-inspired streetwear</p>
          <h1>Wear the message. Move with the frequency.</h1>
          <p class="sub">
            Limited drops. Bold art. Clean fits. Built for the city.
          </p>
          <div class="hero__actions">
            <a class="btn btn--primary" href="#shop">Shop Drop</a>
            <a class="btn btn--ghost" href="#contact">Order via Instagram</a>
          </div>
          <p class="note">Orders handled manually via Instagram: <strong>@highfrequency.streetwear</strong></p>
        </div>

        <div class="hero__card">
          <div class="stat">
            <span class="stat__label">Current Drop</span>
            <span class="stat__value" id="dropName">Urban Stencil Vol. 1</span>
          </div>
          <div class="stat">
            <span class="stat__label">Next Drop</span>
            <span class="stat__value" id="nextDrop">Coming Soon</span>
          </div>
          <div class="divider"></div>
          <p class="small">
            Tip: Replace product images later. This template is ready for GitHub Pages.
          </p>
        </div>
      </div>
    </section>

    <!-- Shop -->
    <section class="section" id="shop">
      <div class="container">
        <div class="section__head">
          <h2>Featured Pieces</h2>
          <p class="muted">Tap “Add” to save items you want. Then contact us on Instagram with your list.</p>
        </div>

        <div class="grid" id="productGrid">
          <!-- Product Card 1 -->
          <article class="card">
            <div class="card__img" aria-hidden="true">HF TEE</div>
            <div class="card__body">
              <h3>Stencil Logo Tee</h3>
              <p class="muted">Heavyweight cotton • Black/White</p>
              <div class="row">
                <span class="price">$35</span>
                <button class="btn btn--small addBtn" data-name="Stencil Logo Tee" data-price="35">Add</button>
              </div>
            </div>
          </article>

          <!-- Product Card 2 -->
          <article class="card">
            <div class="card__img" aria-hidden="true">HF HOODIE</div>
            <div class="card__body">
              <h3>Frequency Hoodie</h3>
              <p class="muted">Fleece • Oversized fit</p>
              <div class="row">
                <span class="price">$75</span>
                <button class="btn btn--small addBtn" data-name="Frequency Hoodie" data-price="75">Add</button>
              </div>
            </div>
          </article>

          <!-- Product Card 3 -->
          <article class="card">
            <div class="card__img" aria-hidden="true">HF CAP</div>
            <div class="card__body">
              <h3>Tagline Cap</h3>
              <p class="muted">Embroidered • Adjustable</p>
              <div class="row">
                <span class="price">$25</span>
                <button class="btn btn--small addBtn" data-name="Tagline Cap" data-price="25">Add</button>
              </div>
            </div>
          </article>

          <!-- Product Card 4 -->
          <article class="card">
            <div class="card__img" aria-hidden="true">HF POSTER</div>
            <div class="card__body">
              <h3>Wall Art Poster</h3>
              <p class="muted">Matte print • 18x24</p>
              <div class="row">
                <span class="price">$20</span>
                <button class="btn btn--small addBtn" data-name="Wall Art Poster" data-price="20">Add</button>
              </div>
            </div>
          </article>
        </div>

        <div class="panel" id="cartPanel" hidden>
          <div class="panel__head">
            <h3>Your List</h3>
            <button class="link" id="clearCart">Clear</button>
          </div>
          <ul class="cartList" id="cartList"></ul>
          <div class="panel__foot">
            <div class="total">
              <span>Total</span>
              <strong id="cartTotal">$0</strong>
            </div>
            <button class="btn btn--primary" id="copyOrder">Copy order text</button>
          </div>
          <p class="small muted">Paste the copied text into an Instagram DM to <strong>@highfrequency.streetwear</strong>.</p>
        </div>
      </div>
    </section>

    <!-- About -->
    <section class="section section--alt" id="about">
      <div class="container twoCol">
        <div>
          <h2>About High Frequency</h2>
          <p>
            High Frequency Streetwear blends clean silhouettes with bold, message-driven street art energy.
            Limited drops and statement graphics—made to stand out without trying too hard.
          </p>
          <ul class="bullets">
            <li>Limited releases</li>
            <li>Banksy-inspired visuals</li>
            <li>Built for everyday wear</li>
          </ul>
        </div>
        <div class="aboutCard">
          <h3>Brand Notes</h3>
          <p class="muted">Use this section for your story, mission, and drop schedule.</p>
          <div class="divider"></div>
          <p class="small">
            Want this connected to a real store later? You can add Stripe or Shopify links next.
          </p>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section class="section" id="contact">
      <div class="container">
        <div class="section__head">
          <h2>Contact</h2>
          <p class="muted">Orders handled manually through Instagram.</p>
        </div>

        <div class="contact">
          <div class="contact__card">
            <h3>Instagram</h3>
            <p class="muted">Fastest way to order.</p>
            <a class="btn btn--primary" href="https://instagram.com/highfrequency.streetwear" target="_blank" rel="noreferrer">
              Message @highfrequency.streetwear
            </a>
          </div>

          <form class="form" id="contactForm">
            <h3>Quick Message (demo)</h3>
            <label>
              Name
              <input type="text" id="name" placeholder="Your name" required />
            </label>
            <label>
              Message
              <textarea id="message" placeholder="What are you looking for?" required></textarea>
            </label>
            <button class="btn btn--ghost" type="submit">Send (demo)</button>
            <p class="small muted" id="formStatus" aria-live="polite"></p>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer__inner">
      <p>© <span id="year"></span> High Frequency Streetwear</p>
      <a class="link" href="#top">Back to top ↑</a>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>
