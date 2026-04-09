<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Cosmetic Review Bot 💄</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=DM+Sans:wght@400;500&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --pink: #e8447a;
      --pink-light: #fce8f0;
      --pink-mid: #f4b8cf;
      --green: #2d9e6b;
      --green-light: #eaf7f1;
      --red: #d63c3c;
      --red-light: #fdf0f0;
      --gold: #c9963a;
      --text: #2a1a24;
      --text-muted: #7a6070;
      --bg: #fdf5f8;
      --white: #ffffff;
      --shadow: 0 8px 40px rgba(232,68,122,0.10);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background: var(--bg);
      min-height: 100vh;
      font-family: 'DM Sans', sans-serif;
      color: var(--text);
      padding: 40px 16px 60px;
    }

    /* ===== HEADER ===== */
    .header {
      text-align: center;
      margin-bottom: 36px;
    }

    .header .badge {
      display: inline-block;
      background: var(--pink-light);
      color: var(--pink);
      font-size: 12px;
      font-weight: 500;
      letter-spacing: 2px;
      text-transform: uppercase;
      padding: 6px 16px;
      border-radius: 50px;
      margin-bottom: 14px;
    }

    .header h1 {
      font-family: 'Playfair Display', serif;
      font-size: 2.6rem;
      color: var(--text);
      line-height: 1.2;
      margin-bottom: 10px;
    }

    .header h1 span { color: var(--pink); }

    .header p {
      color: var(--text-muted);
      font-size: 1rem;
    }

    /* ===== CONTAINER ===== */
    .container {
      max-width: 740px;
      margin: 0 auto;
    }

    /* ===== SEARCH BOX ===== */
    .search-box {
      background: var(--white);
      border-radius: 20px;
      padding: 28px;
      box-shadow: var(--shadow);
      margin-bottom: 28px;
    }

    .search-row {
      display: flex;
      gap: 12px;
    }

    .search-row input {
      flex: 1;
      padding: 15px 20px;
      border: 2px solid var(--pink-mid);
      border-radius: 14px;
      font-size: 1rem;
      font-family: 'DM Sans', sans-serif;
      color: var(--text);
      outline: none;
      transition: border-color 0.2s;
      background: var(--bg);
    }

    .search-row input:focus { border-color: var(--pink); }
    .search-row input::placeholder { color: var(--text-muted); }

    .search-row button {
      padding: 15px 26px;
      background: var(--pink);
      color: white;
      border: none;
      border-radius: 14px;
      font-size: 1rem;
      font-family: 'DM Sans', sans-serif;
      font-weight: 500;
      cursor: pointer;
      transition: background 0.2s, transform 0.15s;
      white-space: nowrap;
    }

    .search-row button:hover { background: #c73068; transform: translateY(-1px); }
    .search-row button:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

    /* ===== SUGGESTIONS ===== */
    .suggestions {
      margin-top: 14px;
    }

    .suggestions p {
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 8px;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .tag {
      background: var(--pink-light);
      color: var(--pink);
      border: 1px solid var(--pink-mid);
      border-radius: 50px;
      padding: 5px 14px;
      font-size: 12px;
      cursor: pointer;
      transition: background 0.2s;
    }

    .tag:hover { background: var(--pink-mid); }

    /* ===== LOADING ===== */
    .loading {
      text-align: center;
      padding: 30px;
      display: none;
    }

    .loading .dots span {
      display: inline-block;
      width: 10px; height: 10px;
      background: var(--pink);
      border-radius: 50%;
      margin: 0 4px;
      animation: bounce 1.2s infinite;
    }

    .loading .dots span:nth-child(2) { animation-delay: 0.2s; }
    .loading .dots span:nth-child(3) { animation-delay: 0.4s; }

    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }

    .loading p { color: var(--text-muted); margin-top: 14px; font-size: 14px; }

    /* ===== NOT FOUND ===== */
    .not-found {
      background: var(--white);
      border-radius: 16px;
      padding: 28px;
      text-align: center;
      box-shadow: var(--shadow);
      display: none;
    }

    .not-found p { color: var(--text-muted); }
    .not-found strong { color: var(--text); display: block; margin-bottom: 8px; font-size: 1.1rem; }

    /* ===== RESULT ===== */
    .result {
      display: none;
      animation: fadeUp 0.4s ease;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .product-header {
      background: var(--white);
      border-radius: 20px;
      padding: 28px;
      box-shadow: var(--shadow);
      margin-bottom: 18px;
      display: flex;
      align-items: center;
      gap: 20px;
    }

    .product-icon {
      width: 64px; height: 64px;
      background: var(--pink-light);
      border-radius: 16px;
      display: flex; align-items: center; justify-content: center;
      font-size: 28px;
      flex-shrink: 0;
    }

    .product-info h2 {
      font-family: 'Playfair Display', serif;
      font-size: 1.5rem;
      color: var(--text);
      margin-bottom: 4px;
    }

    .product-info .brand {
      color: var(--text-muted);
      font-size: 14px;
      margin-bottom: 8px;
    }

    .rating {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .stars { color: var(--gold); font-size: 16px; }

    .rating-num {
      font-weight: 500;
      font-size: 14px;
      color: var(--gold);
    }

    .category-badge {
      display: inline-block;
      background: var(--pink-light);
      color: var(--pink);
      font-size: 11px;
      font-weight: 500;
      padding: 3px 10px;
      border-radius: 50px;
      margin-left: 8px;
    }

    /* ===== CARDS ===== */
    .cards-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
      margin-bottom: 18px;
    }

    .card {
      background: var(--white);
      border-radius: 18px;
      padding: 22px;
      box-shadow: var(--shadow);
    }

    .card h3 {
      font-size: 15px;
      font-weight: 500;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .pros-card h3 { color: var(--green); }
    .cons-card h3 { color: var(--red); }

    .card ul { list-style: none; padding: 0; }

    .card ul li {
      font-size: 14px;
      color: var(--text);
      padding: 7px 0;
      border-bottom: 1px solid #f3eaf0;
      line-height: 1.5;
      display: flex;
      gap: 8px;
    }

    .card ul li:last-child { border-bottom: none; }

    .pros-card ul li::before { content: "✓"; color: var(--green); font-weight: 700; flex-shrink: 0; }
    .cons-card ul li::before { content: "✗"; color: var(--red); font-weight: 700; flex-shrink: 0; }

    .review-card {
      margin-bottom: 18px;
    }

    .review-card h3 {
      font-size: 15px;
      font-weight: 500;
      color: var(--pink);
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .review-card p {
      font-size: 15px;
      color: var(--text);
      line-height: 1.8;
    }

    .skin-card h3 {
      font-size: 15px;
      font-weight: 500;
      color: var(--gold);
      margin-bottom: 12px;
    }

    .skin-tags { display: flex; flex-wrap: wrap; gap: 8px; }

    .skin-tag {
      background: #fef8ee;
      color: var(--gold);
      border: 1px solid #f0ddb0;
      border-radius: 50px;
      padding: 5px 14px;
      font-size: 12px;
    }

    .price-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--white);
      border-radius: 18px;
      padding: 20px 24px;
      box-shadow: var(--shadow);
    }

    .price-row .price {
      font-family: 'Playfair Display', serif;
      font-size: 1.6rem;
      color: var(--pink);
    }

    .price-row .price-label {
      font-size: 12px;
      color: var(--text-muted);
    }

    .verdict {
      display: inline-block;
      padding: 8px 20px;
      border-radius: 50px;
      font-size: 14px;
      font-weight: 500;
    }

    .verdict.yes { background: var(--green-light); color: var(--green); }
    .verdict.no  { background: var(--red-light); color: var(--red); }
    .verdict.maybe { background: #fef8ee; color: var(--gold); }

    @media (max-width: 560px) {
      .cards-grid { grid-template-columns: 1fr; }
      .header h1 { font-size: 2rem; }
      .search-row { flex-direction: column; }
    }
  </style>
</head>
<body>

<div class="container">

  <div class="header">
    <div class="badge">✦ Beauty Intelligence</div>
    <h1>Cosmetic <span>Review</span> Bot</h1>
    <p>Honest pros, cons & reviews for your favourite products</p>
  </div>

  <div class="search-box">
    <div class="search-row">
      <input type="text" id="productInput" placeholder="Search a cosmetic product... e.g. Lakme foundation"/>
      <button id="reviewBtn">Get Review ✨</button>
    </div>
    <div class="suggestions">
      <p>Try these popular products:</p>
      <div class="tags" id="suggestionTags"></div>
    </div>
  </div>

  <div class="loading" id="loading">
    <div class="dots"><span></span><span></span><span></span></div>
    <p>Fetching honest review...</p>
  </div>

  <div class="not-found" id="notFound">
    <strong>Product not found 😕</strong>
    <p>Try searching with a different name or brand. We have 40+ products in our database!</p>
  </div>

  <div class="result" id="result">
    <div class="product-header">
      <div class="product-icon" id="productIcon">💄</div>
      <div class="product-info">
        <h2 id="productName"></h2>
        <div class="brand" id="productBrand"></div>
        <div class="rating">
          <span class="stars" id="productStars"></span>
          <span class="rating-num" id="productRating"></span>
          <span class="category-badge" id="productCategory"></span>
        </div>
      </div>
    </div>

    <div class="cards-grid">
      <div class="card pros-card">
        <h3>✅ Pros</h3>
        <ul id="prosList"></ul>
      </div>
      <div class="card cons-card">
        <h3>❌ Cons</h3>
        <ul id="consList"></ul>
      </div>
    </div>

    <div class="card review-card">
      <h3>💬 Honest Review</h3>
      <p id="reviewText"></p>
    </div>

    <div class="cards-grid">
      <div class="card skin-card">
        <h3>✦ Best For Skin Type</h3>
        <div class="skin-tags" id="skinTypes"></div>
      </div>
      <div class="card skin-card">
        <h3>🏷️ Key Ingredients</h3>
        <div class="skin-tags" id="ingredients"></div>
      </div>
    </div>

    <div class="price-row">
      <div>
        <div class="price-label">Average Price</div>
        <div class="price" id="productPrice"></div>
      </div>
      <div style="text-align:right">
        <div class="price-label" style="margin-bottom:6px">Worth Buying?</div>
        <span class="verdict" id="verdict"></span>
      </div>
    </div>
  </div>

</div>

<script>
  const dataset = [
    {
      name: "Maybelline Fit Me Foundation",
      brand: "Maybelline",
      category: "Foundation",
      icon: "🏆",
      rating: 4.3,
      price: "₹299 – ₹499",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Normal Skin", "Combination"],
      ingredients: ["Niacinamide", "SPF 18", "Aqua", "Talc"],
      pros: [
        "Lightweight & breathable formula",
        "30+ shade range for Indian skin tones",
        "Natural matte finish all day",
        "Affordable & widely available",
        "Buildable coverage"
      ],
      cons: [
        "Can look cakey if over-applied",
        "Not ideal for very dry skin",
        "May oxidize on deeper skin tones"
      ],
      review: "Maybelline Fit Me is one of the best drugstore foundations available in India. It delivers a natural matte finish that suits oily and combination skin beautifully. The wide shade range makes it inclusive for most Indian skin tones. While it may not be the best for dry skin, its lightweight formula and affordable price point make it a staple in most makeup bags. Highly recommended for beginners and everyday use."
    },
    {
      name: "Lakme 9 to 5 Foundation",
      brand: "Lakme",
      category: "Foundation",
      icon: "💼",
      rating: 4.1,
      price: "₹375 – ₹550",
      worthBuying: "yes",
      skinTypes: ["All Skin Types", "Sensitive Skin"],
      ingredients: ["SPF 20", "Vitamin E", "Aqua", "Glycerin"],
      pros: [
        "Long-lasting up to 16 hours",
        "SPF 20 sun protection",
        "Skin-friendly for sensitive skin",
        "Smooth satin finish",
        "Good colour match for Indian skin"
      ],
      cons: [
        "Limited shade range",
        "Slightly heavy texture",
        "Pricier than competitors"
      ],
      review: "Lakme 9 to 5 Foundation is a reliable workhorse for office and daily wear. Its long-lasting formula with SPF 20 is a great advantage for the Indian climate. The satin finish looks polished without appearing overly made up. However, the limited shade range can be a dealbreaker for deeper skin tones. Overall, it's a solid choice for those who prefer a trusted Indian brand."
    },
    {
      name: "L'Oreal Paris True Match Foundation",
      brand: "L'Oreal Paris",
      category: "Foundation",
      icon: "✨",
      rating: 4.4,
      price: "₹699 – ₹899",
      worthBuying: "yes",
      skinTypes: ["Dry Skin", "Normal Skin", "Combination"],
      ingredients: ["Hyaluronic Acid", "SPF 17", "Vitamin C", "Glycerin"],
      pros: [
        "Skin-caring formula with hyaluronic acid",
        "Natural skin-like finish",
        "Excellent shade matching system",
        "Lightweight feel",
        "Hydrating for dry skin"
      ],
      cons: [
        "Expensive for daily use",
        "Not fully matte — may not suit oily skin",
        "Availability issues in smaller cities"
      ],
      review: "L'Oreal True Match is a premium drugstore foundation that delivers a natural, skin-like finish. The hyaluronic acid formula keeps skin hydrated throughout the day, making it perfect for dry skin types. The shade matching system is one of the most accurate in its price range. Though slightly expensive, the quality justifies the cost for special occasions and regular use."
    },
    {
      name: "Nykaa SKINgenius Foundation",
      brand: "Nykaa",
      category: "Foundation",
      icon: "🌸",
      rating: 4.0,
      price: "₹799 – ₹999",
      worthBuying: "maybe",
      skinTypes: ["Oily Skin", "Combination Skin"],
      ingredients: ["Niacinamide", "Salicylic Acid", "Kaolin Clay"],
      pros: [
        "Developed specifically for Indian skin",
        "Controls excess oil effectively",
        "Good coverage",
        "Cruelty-free brand"
      ],
      cons: [
        "Can feel drying after a few hours",
        "Slightly expensive",
        "Limited availability offline"
      ],
      review: "Nykaa SKINgenius is a promising homegrown foundation formulated with Indian skin tones and climate in mind. The niacinamide and salicylic acid make it beneficial for acne-prone and oily skin. Coverage is good and the finish is matte. However, it can feel drying after extended wear. A decent option if you prefer cruelty-free, India-specific brands."
    },
    {
      name: "MAC Studio Fix Foundation",
      brand: "MAC",
      category: "Foundation",
      icon: "👑",
      rating: 4.6,
      price: "₹3,200 – ₹3,800",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Combination Skin", "Normal Skin"],
      ingredients: ["SPF 15", "Dimethicone", "Titanium Dioxide"],
      pros: [
        "Professional-grade coverage",
        "Extremely long-lasting formula",
        "Over 60 shades available",
        "Ideal for photography and events",
        "Controls oil superbly"
      ],
      cons: [
        "Very expensive",
        "Heavy feel — not for everyday use",
        "Can look cakey on dry skin"
      ],
      review: "MAC Studio Fix is the gold standard for full-coverage foundations. Loved by makeup artists and beauty enthusiasts alike, it offers flawless, long-lasting coverage that photographs beautifully. The extensive shade range ensures a match for everyone. However, the high price and heavy texture make it better suited for special occasions rather than daily wear. Worth every penny for events."
    },
    {
      name: "Maybelline Fit Me Concealer",
      brand: "Maybelline",
      category: "Concealer",
      icon: "🎯",
      rating: 4.2,
      price: "₹299 – ₹399",
      worthBuying: "yes",
      skinTypes: ["All Skin Types", "Oily Skin"],
      ingredients: ["Niacinamide", "Vitamin C", "Aqua"],
      pros: [
        "Creamy and blendable formula",
        "Good coverage for dark circles",
        "Affordable price",
        "Multiple shades",
        "Doesn't crease easily"
      ],
      cons: [
        "May oxidize over time",
        "Not very long-lasting without setting powder",
        "Limited shades for deep skin tones"
      ],
      review: "Maybelline Fit Me Concealer is one of the best budget concealers in India. Its creamy formula blends effortlessly and provides decent coverage for dark circles and blemishes. Setting it with a powder extends its wear time significantly. While not perfect for very deep skin tones, it remains a top pick for most Indian skin tones at this price point."
    },
    {
      name: "Maybelline Colossal Kajal",
      brand: "Maybelline",
      category: "Kajal",
      icon: "👁️",
      rating: 4.5,
      price: "₹149 – ₹199",
      worthBuying: "yes",
      skinTypes: ["All Skin Types"],
      ingredients: ["Carbon Black", "Wax", "Vitamin E"],
      pros: [
        "Intensely black pigment",
        "Smooth and effortless application",
        "Long-lasting formula",
        "Doesn't smudge easily",
        "Extremely affordable"
      ],
      cons: [
        "Can smudge in extreme humidity",
        "Needs sharpening regularly",
        "May irritate very sensitive eyes"
      ],
      review: "Maybelline Colossal Kajal is arguably the most popular kajal in India — and for good reason. Its intensely black pigment glides on smoothly without tugging, and it lasts through most of the day without significant smudging. At under ₹200, it offers incredible value for money. A must-have in every Indian makeup bag."
    },
    {
      name: "Lakme Eyeconic Kajal",
      brand: "Lakme",
      category: "Kajal",
      icon: "🌙",
      rating: 4.3,
      price: "₹175 – ₹225",
      worthBuying: "yes",
      skinTypes: ["All Skin Types", "Sensitive Eyes"],
      ingredients: ["Shea Butter", "Aloe Vera", "Carbon Black"],
      pros: [
        "Smudge-proof waterproof formula",
        "Enriched with shea butter — gentle on eyes",
        "Deep black colour payoff",
        "Retractable — no sharpening needed",
        "Long-lasting up to 12 hours"
      ],
      cons: [
        "Slightly more expensive than Colossal",
        "Can be too soft in hot weather",
        "Limited colour options"
      ],
      review: "Lakme Eyeconic Kajal is a fan-favourite for its smooth, buttery application and smudge-proof finish. The shea butter formula is gentle enough for sensitive eyes, and the retractable design eliminates the need for a sharpener. It lasts well throughout the day and is especially great for monsoon and humid weather. A worthy competitor to Maybelline Colossal."
    },
    {
      name: "Sugar Cosmetics Matte Attack Lipstick",
      brand: "Sugar Cosmetics",
      category: "Lipstick",
      icon: "💋",
      rating: 4.4,
      price: "₹499 – ₹699",
      worthBuying: "yes",
      skinTypes: ["All Skin Types"],
      ingredients: ["Vitamin E", "Castor Oil", "Shea Butter"],
      pros: [
        "Intense pigmentation in one swipe",
        "Comfortable matte finish — not drying",
        "Wide range of Indian-friendly shades",
        "Long-lasting up to 8 hours",
        "Cruelty-free brand"
      ],
      cons: [
        "Slightly drying for very dry lips",
        "Price higher than drugstore picks",
        "Some shades appear different from swatch"
      ],
      review: "Sugar Cosmetics Matte Attack Lipstick has built a loyal fanbase for good reason. The pigmentation is exceptional — one swipe delivers rich, bold colour. Unlike many matte lipsticks, it doesn't feel uncomfortably drying. The shade range caters beautifully to Indian skin tones, offering nudes, reds, and bold pinks. A premium homegrown brand that punches above its weight."
    },
    {
      name: "Lakme Cushion Foundation",
      brand: "Lakme",
      category: "Foundation",
      icon: "🌺",
      rating: 4.0,
      price: "₹650 – ₹850",
      worthBuying: "maybe",
      skinTypes: ["Normal Skin", "Dry Skin"],
      ingredients: ["SPF 40", "Hyaluronic Acid", "Aqua"],
      pros: [
        "High SPF 40 sun protection",
        "Dewy, glass-skin finish",
        "Easy on-the-go application",
        "Hydrating formula",
        "Portable compact design"
      ],
      cons: [
        "Not suitable for oily skin",
        "Medium coverage only",
        "Cushion puff can harbour bacteria",
        "Expensive refills"
      ],
      review: "Lakme Cushion Foundation is great for those who love a dewy, hydrated look. The SPF 40 is an impressive plus for Indian summers. However, it is not recommended for oily skin as it can look greasy. The medium coverage may not satisfy those who need to conceal blemishes. Best suited for dry skin types who want a quick, glowy look on the go."
    },
    {
      name: "NYX Professional Makeup Butter Lipstick",
      brand: "NYX",
      category: "Lipstick",
      icon: "🧈",
      rating: 4.3,
      price: "₹850 – ₹1,100",
      worthBuying: "yes",
      skinTypes: ["All Skin Types", "Dry Lips"],
      ingredients: ["Shea Butter", "Vitamin E", "Jojoba Oil"],
      pros: [
        "Creamy, moisturising formula",
        "Rich colour payoff",
        "Comfortable all-day wear",
        "Beautiful range of shades",
        "Cruelty-free"
      ],
      cons: [
        "Not transfer-proof",
        "Needs reapplication after meals",
        "Slightly expensive"
      ],
      review: "NYX Butter Lipstick lives up to its name — it glides on like butter and keeps lips feeling moisturised throughout the day. The colour payoff is stunning and the shade range is extensive. While it is not transfer-proof and requires touch-ups, the comfortable wear experience makes it worth it. A great lipstick for those who prioritise comfort over longevity."
    },
    {
      name: "Maybelline Sky High Mascara",
      brand: "Maybelline",
      category: "Mascara",
      icon: "🦋",
      rating: 4.5,
      price: "₹599 – ₹799",
      worthBuying: "yes",
      skinTypes: ["All Lash Types"],
      ingredients: ["Bamboo Extract", "Fiber Technology", "Aqua"],
      pros: [
        "Incredible lengthening effect",
        "Buildable for volume and drama",
        "Brush reaches every lash",
        "Doesn't clump or flake",
        "Long-lasting formula"
      ],
      cons: [
        "Not waterproof by default",
        "Can smudge in high humidity",
        "Removal requires oil-based remover"
      ],
      review: "Maybelline Sky High Mascara became a viral sensation for a reason. The flexible brush coats every single lash from root to tip, creating dramatic length without clumping. The bamboo extract formula is nourishing for lashes. While not waterproof, it holds up well in normal conditions. One of the best mascaras available in India at this price range."
    },
    {
      name: "Biotique Bio Papaya Face Scrub",
      brand: "Biotique",
      category: "Skincare",
      icon: "🌿",
      rating: 4.1,
      price: "₹149 – ₹249",
      worthBuying: "yes",
      skinTypes: ["Normal Skin", "Combination Skin", "Oily Skin"],
      ingredients: ["Papaya Extract", "Honey", "Almond Oil", "Neem"],
      pros: [
        "Natural and ayurvedic ingredients",
        "Gentle exfoliation",
        "Brightens dull skin",
        "Affordable price",
        "Pleasant fragrance"
      ],
      cons: [
        "Not suitable for sensitive skin",
        "Grainy texture may irritate acne-prone skin",
        "Results take time"
      ],
      review: "Biotique Bio Papaya Scrub is a gentle, natural exfoliator that works well for most Indian skin types. The papaya extract helps brighten dull skin over time, while honey adds moisture. It's a great affordable option for those who prefer ayurvedic skincare. However, those with sensitive or acne-prone skin should use it with caution as the scrub particles can be slightly harsh."
    },
    {
      name: "Plum Green Tea Pore Cleansing Face Wash",
      brand: "Plum",
      category: "Skincare",
      icon: "🍵",
      rating: 4.4,
      price: "₹225 – ₹350",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Acne-Prone Skin", "Combination Skin"],
      ingredients: ["Green Tea Extract", "Glycolic Acid", "Glycerin"],
      pros: [
        "Controls excess oil effectively",
        "Minimises appearance of pores",
        "Gentle enough for daily use",
        "Vegan and cruelty-free",
        "No SLS or parabens"
      ],
      cons: [
        "May be too drying for dry skin types",
        "Lathers less than traditional face washes",
        "Price slightly high for the quantity"
      ],
      review: "Plum Green Tea Face Wash is a cult favourite for oily and acne-prone skin. The green tea extract provides antioxidant benefits while keeping oil at bay, and glycolic acid gently exfoliates the skin over time. It cleans thoroughly without stripping the skin of all moisture. Vegan, cruelty-free, and free of harmful chemicals — it ticks all the boxes for conscious beauty consumers."
    },
    {
      name: "Dot & Key Vitamin C Serum",
      brand: "Dot & Key",
      category: "Skincare",
      icon: "🍊",
      rating: 4.3,
      price: "₹595 – ₹795",
      worthBuying: "yes",
      skinTypes: ["All Skin Types", "Dull Skin", "Hyperpigmentation"],
      ingredients: ["Vitamin C (15%)", "Hyaluronic Acid", "Niacinamide", "Ferulic Acid"],
      pros: [
        "Visibly brightens skin in 2-4 weeks",
        "Reduces dark spots and hyperpigmentation",
        "Lightweight texture absorbs quickly",
        "Stable vitamin C formulation",
        "Affordable compared to luxury brands"
      ],
      cons: [
        "Slight citrus smell some may dislike",
        "Must use sunscreen alongside",
        "Results vary by skin type"
      ],
      review: "Dot & Key Vitamin C Serum is one of the most effective brightening serums available in India at this price range. The 15% vitamin C concentration is potent enough to deliver visible results — expect brighter, more even-toned skin within a few weeks. The addition of hyaluronic acid ensures it doesn't feel drying. Always pair with a good sunscreen for best results."
    },
    {
      name: "Himalaya Herbals Face Wash",
      brand: "Himalaya",
      category: "Skincare",
      icon: "🌱",
      rating: 4.2,
      price: "₹99 – ₹175",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Acne-Prone Skin", "Sensitive Skin"],
      ingredients: ["Neem", "Turmeric", "Aloe Vera"],
      pros: [
        "Trusted brand with decades of heritage",
        "Natural neem and turmeric for acne",
        "Very affordable",
        "Gentle for sensitive skin",
        "Widely available everywhere"
      ],
      cons: [
        "Basic formula — no active ingredients",
        "May not be enough for severe acne",
        "Some users find it drying"
      ],
      review: "Himalaya Neem Face Wash is a household staple in India and for good reason. It's affordable, gentle, and the neem-turmeric combination helps control mild acne. While it lacks advanced active ingredients like salicylic acid or niacinamide, it's a reliable daily cleanser for most skin types. Perfect as a budget-friendly, everyday face wash."
    },
    {
      name: "Lakme Absolute Matte Melt Lipstick",
      brand: "Lakme",
      category: "Lipstick",
      icon: "❤️",
      rating: 4.2,
      price: "₹499 – ₹650",
      worthBuying: "yes",
      skinTypes: ["All Skin Types"],
      ingredients: ["Shea Butter", "Vitamin E", "Jojoba Wax"],
      pros: [
        "Comfortable matte finish",
        "Highly pigmented",
        "Doesn't settle into lip lines",
        "Indian-friendly bold shades",
        "Good staying power"
      ],
      cons: [
        "Slightly drying for very dry lips",
        "Needs lip balm underneath for best results",
        "Packaging can be flimsy"
      ],
      review: "Lakme Absolute Matte Melt Lipstick is a go-to for bold Indian-inspired shades. The colour payoff is excellent and the matte finish looks polished. While it can feel slightly drying, applying a thin layer of lip balm underneath solves the problem entirely. The shade range has gorgeous options from classic reds to plummy nudes. A solid pick at this price point."
    },
    {
      name: "Colorbar Matte Touch Lip Color",
      brand: "Colorbar",
      category: "Lipstick",
      icon: "🌹",
      rating: 4.0,
      price: "₹399 – ₹550",
      worthBuying: "yes",
      skinTypes: ["All Skin Types"],
      ingredients: ["Vitamin E", "Sunflower Oil", "Beeswax"],
      pros: [
        "Comfortable matte wear",
        "Great pigmentation",
        "Wide colour selection",
        "Moisturising formula",
        "Good for Indian skin tones"
      ],
      cons: [
        "Slightly pricier than drugstore",
        "Transfer-prone",
        "Scent may not suit everyone"
      ],
      review: "Colorbar Matte Touch Lip Colour is a reliable mid-range lipstick that delivers on comfort and pigmentation. The moisturising formula prevents the dry, patchy look that many matte lipsticks cause. The shade range is well-curated for Indian complexions. While not the longest lasting, it's a comfortable everyday lipstick that balances colour and care well."
    },
    {
      name: "The Ordinary Niacinamide 10% + Zinc 1%",
      brand: "The Ordinary",
      category: "Skincare",
      icon: "🧪",
      rating: 4.5,
      price: "₹650 – ₹900",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Acne-Prone Skin", "Combination Skin"],
      ingredients: ["Niacinamide 10%", "Zinc PCA 1%", "Aqua"],
      pros: [
        "Reduces blemishes and pore appearance",
        "Controls excess sebum production",
        "Brightens uneven skin tone",
        "Lightweight water-based formula",
        "Excellent value for money"
      ],
      cons: [
        "Can pill under makeup if over-applied",
        "Overuse can cause purging initially",
        "Authentic product hard to find in India"
      ],
      review: "The Ordinary Niacinamide Serum is one of the most talked-about skincare products globally — and it earns the hype. At 10% concentration, it effectively reduces acne, minimises pores, and evens out skin tone over consistent use. The lightweight formula layers well under moisturiser and SPF. Ensure you purchase from authorised retailers in India to avoid counterfeits."
    },
    {
      name: "Neutrogena Hydro Boost Water Gel",
      brand: "Neutrogena",
      category: "Skincare",
      icon: "💧",
      rating: 4.4,
      price: "₹799 – ₹1,099",
      worthBuying: "yes",
      skinTypes: ["Dry Skin", "Dehydrated Skin", "Normal Skin"],
      ingredients: ["Hyaluronic Acid", "Dimethicone", "Glycerin"],
      pros: [
        "Instant and lasting hydration",
        "Lightweight gel texture",
        "Non-greasy — suitable for humid weather",
        "Fragrance-free formula",
        "Dermatologist recommended"
      ],
      cons: [
        "Expensive for a moisturiser",
        "May not provide enough moisture for very dry skin",
        "Not ideal for oily skin in summer"
      ],
      review: "Neutrogena Hydro Boost Water Gel is a hydration powerhouse. The hyaluronic acid formula delivers intense moisture that lasts throughout the day without leaving a greasy residue. The gel texture makes it ideal for India's humid climate — it sinks in quickly and leaves skin plump and comfortable. Slightly expensive but the quality is consistent and dermatologist-approved."
    },
    {
      name: "Mamaearth Ubtan Face Wash",
      brand: "Mamaearth",
      category: "Skincare",
      icon: "🌾",
      rating: 4.1,
      price: "₹199 – ₹299",
      worthBuying: "yes",
      skinTypes: ["All Skin Types", "Dull Skin"],
      ingredients: ["Turmeric", "Saffron", "Chickpea Flour", "Kojic Acid"],
      pros: [
        "Brightens skin with turmeric and saffron",
        "Free of sulphates and parabens",
        "Safe for daily use",
        "Affordable Indian brand",
        "Pleasant traditional ubtan scent"
      ],
      cons: [
        "Results take consistent use over weeks",
        "Foam lathers less than regular face washes",
        "May not suit acne-prone skin well"
      ],
      review: "Mamaearth Ubtan Face Wash brings the age-old Indian beauty ritual of ubtan into a modern, convenient format. Turmeric and saffron work together to brighten dull skin over time, while chickpea flour provides gentle exfoliation. It's sulphate-free and safe for daily use. Results require consistent use but many users report a visible glow after 3-4 weeks."
    },

    // ===== SUNSCREENS =====
    {
      name: "Plum Broad Spectrum Sunscreen SPF 50",
      brand: "Plum",
      category: "Sunscreen",
      icon: "☀️",
      rating: 4.4,
      price: "₹349 – ₹499",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Acne-Prone Skin", "Combination Skin"],
      ingredients: ["SPF 50 PA++++", "Zinc Oxide", "Niacinamide", "Aloe Vera"],
      pros: [
        "No white cast on Indian skin tones",
        "Lightweight gel formula — non-greasy",
        "PA++++ for broad UVA protection",
        "Vegan and cruelty-free",
        "Suitable under makeup as base"
      ],
      cons: [
        "Needs reapplication every 2 hours outdoors",
        "Slightly pricier than basic sunscreens",
        "Fragrance may not suit very sensitive skin"
      ],
      review: "Plum SPF 50 Sunscreen is one of the best gel sunscreens for Indian oily skin. It absorbs quickly, leaves no white cast, and feels weightless even in humid Chennai weather. The niacinamide addition helps with oil control and brightening simultaneously. A must-have everyday sunscreen that works beautifully under makeup."
    },
    {
      name: "Dot & Key Waterlight Sunscreen SPF 50",
      brand: "Dot & Key",
      category: "Sunscreen",
      icon: "🌤️",
      rating: 4.3,
      price: "₹425 – ₹595",
      worthBuying: "yes",
      skinTypes: ["All Skin Types", "Sensitive Skin"],
      ingredients: ["SPF 50 PA++++", "Hyaluronic Acid", "Ceramides", "Green Tea"],
      pros: [
        "Water-light texture — barely feels like sunscreen",
        "Hydrating with hyaluronic acid",
        "No white cast",
        "Skin barrier supporting ceramides",
        "Pleasant mild scent"
      ],
      cons: [
        "Expensive for daily use",
        "May feel insufficient alone for extreme sun exposure",
        "Small bottle quantity"
      ],
      review: "Dot & Key Waterlight Sunscreen feels like nothing on the skin — it's that lightweight. The hyaluronic acid and ceramide formula protects while simultaneously hydrating and supporting the skin barrier. Ideal for those who hate the sticky, heavy feel of traditional sunscreens. Worth the investment for daily SPF protection."
    },
    {
      name: "Cetaphil Sun SPF 50 Light Gel",
      brand: "Cetaphil",
      category: "Sunscreen",
      icon: "🛡️",
      rating: 4.2,
      price: "₹699 – ₹899",
      worthBuying: "yes",
      skinTypes: ["Sensitive Skin", "Dry Skin", "Normal Skin"],
      ingredients: ["SPF 50", "Tinosorb S", "Uvinul A Plus", "Glycerin"],
      pros: [
        "Dermatologist recommended brand",
        "Very gentle — ideal for sensitive skin",
        "Moisturising and non-drying",
        "No fragrance",
        "Stable UV filters"
      ],
      cons: [
        "Slight white cast on darker skin tones",
        "Expensive compared to Indian brands",
        "Heavier texture than gel sunscreens"
      ],
      review: "Cetaphil Sun SPF 50 is a trusted dermatologist-recommended sunscreen that prioritises skin safety. The gentle, fragrance-free formula is ideal for sensitive and dry skin. While it may leave a slight white cast on very deep skin tones, it provides excellent, stable UV protection. A reliable option for those with reactive skin who need a no-fuss sunscreen."
    },
    {
      name: "Plix Jamun Active Acne Sunscreen SPF 50",
      brand: "Plix",
      category: "Sunscreen",
      icon: "🫐",
      rating: 4.1,
      price: "₹399 – ₹549",
      worthBuying: "yes",
      skinTypes: ["Acne-Prone Skin", "Oily Skin"],
      ingredients: ["Jamun Extract", "Salicylic Acid", "SPF 50", "Zinc Oxide"],
      pros: [
        "Fights acne while protecting from sun",
        "Salicylic acid keeps pores clear",
        "No white cast",
        "Lightweight non-comedogenic formula",
        "Vegan and plant-based"
      ],
      cons: [
        "Not ideal for dry or sensitive skin",
        "Salicylic acid may cause purging initially",
        "Newer brand — limited long-term reviews"
      ],
      review: "Plix Jamun Active Acne Sunscreen is a clever 2-in-1 product that protects against UV damage while actively fighting acne. The salicylic acid keeps pores clear throughout the day, and the jamun extract provides antioxidant benefits. A smart pick for those dealing with acne and sun damage simultaneously. Best for oily and acne-prone skin types."
    },

    // ===== MOISTURISERS =====
    {
      name: "Cetaphil Moisturising Cream",
      brand: "Cetaphil",
      category: "Moisturiser",
      icon: "🧴",
      rating: 4.6,
      price: "₹399 – ₹699",
      worthBuying: "yes",
      skinTypes: ["Dry Skin", "Sensitive Skin", "All Skin Types"],
      ingredients: ["Glycerin", "Petrolatum", "Sweet Almond Oil", "Vitamin E"],
      pros: [
        "Deeply moisturising for very dry skin",
        "Fragrance-free and hypoallergenic",
        "Dermatologist recommended worldwide",
        "Long-lasting moisture barrier",
        "Safe for face and body"
      ],
      cons: [
        "Too heavy for oily skin",
        "Petrolatum may clog pores for some",
        "Thick consistency — takes time to absorb"
      ],
      review: "Cetaphil Moisturising Cream is a dermatology staple trusted by millions globally. Its rich, fragrance-free formula is ideal for dry and sensitive skin that needs serious hydration without irritation. While too heavy for oily skin types, it's exceptional for dry skin especially during winters. A reliable, science-backed moisturiser that truly delivers on its promises."
    },
    {
      name: "Plum Hello Aloe Caring Day Moisturiser",
      brand: "Plum",
      category: "Moisturiser",
      icon: "🌵",
      rating: 4.2,
      price: "₹275 – ₹395",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Combination Skin", "Normal Skin"],
      ingredients: ["Aloe Vera", "Green Tea Extract", "Hyaluronic Acid"],
      pros: [
        "Lightweight gel moisturiser — perfect for summer",
        "Non-greasy finish",
        "Vegan and cruelty-free",
        "Affordable price point",
        "Calms irritated skin with aloe"
      ],
      cons: [
        "Not moisturising enough for dry skin",
        "No SPF included",
        "Results best with consistent use"
      ],
      review: "Plum Hello Aloe Moisturiser is a refreshing, lightweight option perfect for India's hot and humid climate. The aloe vera formula soothes and hydrates without any greasiness — ideal for oily and combination skin. At this price point, it's one of the best budget gel moisturisers available from a cruelty-free brand. Pair it with a good sunscreen for a complete morning routine."
    },
    {
      name: "Dot & Key Barrier Repair Moisturiser",
      brand: "Dot & Key",
      category: "Moisturiser",
      icon: "🔬",
      rating: 4.4,
      price: "₹595 – ₹795",
      worthBuying: "yes",
      skinTypes: ["Dry Skin", "Sensitive Skin", "Damaged Skin Barrier"],
      ingredients: ["Ceramides", "Peptides", "Squalane", "Hyaluronic Acid"],
      pros: [
        "Repairs damaged skin barrier effectively",
        "Rich but non-sticky texture",
        "Ceramides strengthen skin long-term",
        "Peptides boost collagen production",
        "Fragrance-free"
      ],
      cons: [
        "Expensive for a moisturiser",
        "May feel too rich for oily skin",
        "Results take 4-6 weeks of consistent use"
      ],
      review: "Dot & Key Barrier Repair Moisturiser is a premium skincare investment for those with compromised or sensitive skin. The ceramide and peptide formula works to rebuild and strengthen the skin barrier over time, reducing redness, sensitivity, and dryness. Results are gradual but noticeable with consistent use. Recommended for those recovering from over-exfoliation or harsh treatments."
    },
    {
      name: "Plix Guava Glow Moisturiser",
      brand: "Plix",
      category: "Moisturiser",
      icon: "🍈",
      rating: 4.0,
      price: "₹349 – ₹499",
      worthBuying: "yes",
      skinTypes: ["Normal Skin", "Combination Skin", "Dull Skin"],
      ingredients: ["Guava Extract", "Vitamin C", "Hyaluronic Acid", "Niacinamide"],
      pros: [
        "Brightening and moisturising in one step",
        "Plant-based and vegan formula",
        "Light texture suitable for day use",
        "Pleasant fruity scent",
        "Improves skin radiance over time"
      ],
      cons: [
        "Fragrance may irritate sensitive skin",
        "Moderate hydration only",
        "Newer brand with limited reviews"
      ],
      review: "Plix Guava Glow Moisturiser is a fun, plant-powered moisturiser that doubles up as a brightening treatment. The guava extract and vitamin C combination works to improve skin radiance with regular use. It's light enough for daytime use and the pleasant scent makes application enjoyable. A good option for those looking for a brightening moisturiser at a mid-range price."
    },

    // ===== VITAMIN C SERUMS =====
    {
      name: "Plum 15% Vitamin C Serum",
      brand: "Plum",
      category: "Vitamin C Serum",
      icon: "🍋",
      rating: 4.3,
      price: "₹595 – ₹795",
      worthBuying: "yes",
      skinTypes: ["Dull Skin", "Hyperpigmentation", "All Skin Types"],
      ingredients: ["Vitamin C (15%)", "Ferulic Acid", "Vitamin E", "Hyaluronic Acid"],
      pros: [
        "Stable and effective 15% vitamin C",
        "Ferulic acid boosts vitamin C effectiveness",
        "Brightens dark spots in 4-6 weeks",
        "Lightweight serum texture",
        "Vegan and cruelty-free"
      ],
      cons: [
        "Must be used with sunscreen daily",
        "Strong citrus smell",
        "May tingle initially on sensitive skin"
      ],
      review: "Plum 15% Vitamin C Serum is a well-formulated brightening serum that delivers visible results. The stable vitamin C formula, enhanced by ferulic acid and vitamin E, effectively reduces dark spots and evens out skin tone. Consistent use over 4-6 weeks yields a noticeably brighter complexion. Always follow with SPF during the day for best results."
    },
    {
      name: "Plix Jamun 10% Vitamin C Serum",
      brand: "Plix",
      category: "Vitamin C Serum",
      icon: "🟣",
      rating: 4.1,
      price: "₹449 – ₹599",
      worthBuying: "yes",
      skinTypes: ["Acne-Prone Skin", "Dull Skin", "Oily Skin"],
      ingredients: ["Vitamin C (10%)", "Jamun Extract", "Niacinamide", "Kojic Acid"],
      pros: [
        "Gentle 10% concentration — good for beginners",
        "Jamun extract adds extra brightening power",
        "Fights acne marks and pigmentation",
        "Vegan and plant-powered",
        "Affordable for the quality"
      ],
      cons: [
        "10% may be less effective for stubborn dark spots",
        "Results slower compared to higher concentration serums",
        "Newer brand — limited long-term data"
      ],
      review: "Plix Jamun Vitamin C Serum is a beginner-friendly brightening serum with a gentle 10% vitamin C concentration. The jamun extract adds unique antioxidant benefits while niacinamide and kojic acid tackle pigmentation from multiple angles. A good starting point for those new to vitamin C serums or with sensitive skin. Expect gradual but steady brightening results."
    },
    {
      name: "Cetaphil Bright Healthy Radiance Serum",
      brand: "Cetaphil",
      category: "Vitamin C Serum",
      icon: "✨",
      rating: 4.2,
      price: "₹799 – ₹1,099",
      worthBuying: "yes",
      skinTypes: ["Sensitive Skin", "Dry Skin", "Normal Skin"],
      ingredients: ["Vitamin C", "Niacinamide", "Turmeric", "Glycerin"],
      pros: [
        "Gentle formula — ideal for sensitive skin",
        "Dermatologist tested and recommended",
        "Visible brightening in 4 weeks",
        "Moisturising alongside brightening",
        "Fragrance-free"
      ],
      cons: [
        "Expensive compared to alternatives",
        "Lower vitamin C concentration",
        "Results may be slower than higher-concentration serums"
      ],
      review: "Cetaphil Bright Healthy Radiance Serum is the safest choice for sensitive skin types who want to try vitamin C. The gentle concentration and dermatologist-tested formula ensures minimal irritation while still delivering gradual brightening benefits. Niacinamide and turmeric complement vitamin C for a more even skin tone. A premium but reliable option for sensitive skin."
    },

    // ===== LIP BALMS =====
    {
      name: "Plum Butter Up! Lip Balm",
      brand: "Plum",
      category: "Lip Balm",
      icon: "💧",
      rating: 4.4,
      price: "₹149 – ₹199",
      worthBuying: "yes",
      skinTypes: ["Dry Lips", "Chapped Lips", "All Lip Types"],
      ingredients: ["Shea Butter", "Cocoa Butter", "Vitamin E", "Beeswax"],
      pros: [
        "Deeply moisturising and long-lasting",
        "No harmful parabens or mineral oil",
        "Pleasant mild flavour",
        "Compact and travel-friendly",
        "Cruelty-free"
      ],
      cons: [
        "Slight waxy feel initially",
        "Not tinted — purely a treatment balm",
        "Needs frequent reapplication in dry weather"
      ],
      review: "Plum Butter Up Lip Balm is one of the best affordable lip balms in India. The shea and cocoa butter combination provides rich, lasting moisture for dry and chapped lips. It's clean, cruelty-free, and free of harmful ingredients. While it's not tinted, it works brilliantly as a treatment balm overnight or under lipstick for a smooth base."
    },
    {
      name: "Dot & Key Lip Sleeping Mask",
      brand: "Dot & Key",
      category: "Lip Balm",
      icon: "🌙",
      rating: 4.3,
      price: "₹295 – ₹395",
      worthBuying: "yes",
      skinTypes: ["Dry Lips", "Pigmented Lips", "Chapped Lips"],
      ingredients: ["Shea Butter", "Vitamin C", "Hyaluronic Acid", "Peptides"],
      pros: [
        "Overnight treatment — wake up with soft lips",
        "Vitamin C brightens lip pigmentation",
        "Hyaluronic acid plumps lips",
        "Non-sticky formula",
        "Beautiful packaging"
      ],
      cons: [
        "Expensive for a lip product",
        "Results on pigmentation take weeks",
        "Small product quantity"
      ],
      review: "Dot & Key Lip Sleeping Mask is more than a basic lip balm — it's an overnight treatment. The combination of vitamin C, hyaluronic acid, and peptides works to hydrate, plump, and gradually lighten pigmented lips while you sleep. Wake up to noticeably softer, smoother lips. While pricey for a lip product, the results justify the investment for those with pigmented or very dry lips."
    },
    {
      name: "Plix Jamun Lip Balm",
      brand: "Plix",
      category: "Lip Balm",
      icon: "🫐",
      rating: 4.0,
      price: "₹199 – ₹299",
      worthBuying: "yes",
      skinTypes: ["Dry Lips", "Pigmented Lips"],
      ingredients: ["Jamun Extract", "Vitamin C", "Shea Butter", "Almond Oil"],
      pros: [
        "Plant-based and vegan",
        "Brightens dark or pigmented lips",
        "Moisturising shea butter base",
        "Affordable price",
        "Gentle enough for daily use"
      ],
      cons: [
        "Results on pigmentation are slow",
        "Scent may not suit everyone",
        "Not very long-lasting — needs reapplication"
      ],
      review: "Plix Jamun Lip Balm is a plant-powered lip treatment aimed at brightening pigmented lips while keeping them moisturised. The jamun extract and vitamin C work over time to reduce lip darkening. While results are gradual, the moisturising base keeps lips comfortable from the very first use. A good vegan option for those wanting to address lip pigmentation naturally."
    },
    {
      name: "Cetaphil Moisturising Lip Balm SPF 15",
      brand: "Cetaphil",
      category: "Lip Balm",
      icon: "🏥",
      rating: 4.3,
      price: "₹249 – ₹349",
      worthBuying: "yes",
      skinTypes: ["Sensitive Lips", "Dry Lips", "All Lip Types"],
      ingredients: ["SPF 15", "Shea Butter", "Vitamin E", "Glycerin"],
      pros: [
        "SPF 15 protection for lips",
        "Fragrance-free — perfect for sensitive skin",
        "Dermatologist recommended",
        "Long-lasting moisture",
        "Safe for children too"
      ],
      cons: [
        "No tint or flavour",
        "Slightly waxy texture",
        "Not widely available in all stores"
      ],
      review: "Cetaphil Lip Balm is a no-nonsense, dermatologist-recommended option for those who need gentle, effective lip care. The SPF 15 is a welcome addition for daily use, protecting lips from sun damage. Fragrance-free and hypoallergenic, it is safe for even the most sensitive lips. While plain in terms of experience, it reliably does exactly what a good lip balm should."
    },

    // ===== TONERS =====
    {
      name: "Plum Green Tea Alcohol-Free Toner",
      brand: "Plum",
      category: "Toner",
      icon: "🍵",
      rating: 4.4,
      price: "₹225 – ₹325",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Acne-Prone Skin", "Combination Skin"],
      ingredients: ["Green Tea Extract", "Glycolic Acid", "Witch Hazel", "Aloe Vera"],
      pros: [
        "Alcohol-free — doesn't strip skin",
        "Controls oil and minimises pores",
        "Gentle exfoliation with glycolic acid",
        "Vegan and cruelty-free",
        "Refreshing and soothing"
      ],
      cons: [
        "Not hydrating enough for dry skin",
        "Witch hazel may irritate very sensitive skin",
        "Results need 4-6 weeks of consistent use"
      ],
      review: "Plum Green Tea Toner is a cult-favourite in the Indian skincare community. It's an alcohol-free formula that tones, refreshes, and gently exfoliates without stripping the skin of moisture. The green tea antioxidants combat free radicals while witch hazel tightens pores. Perfect as the second step of any skincare routine after cleansing."
    },
    {
      name: "Dot & Key Pore Tightening Toner",
      brand: "Dot & Key",
      category: "Toner",
      icon: "🔍",
      rating: 4.2,
      price: "₹395 – ₹545",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Large Pores", "Combination Skin"],
      ingredients: ["Niacinamide", "Zinc", "AHA", "Witch Hazel"],
      pros: [
        "Visibly minimises pore appearance",
        "Niacinamide controls sebum production",
        "AHA gently resurfaces skin texture",
        "Brightening effect over time",
        "Lightweight and fast-absorbing"
      ],
      cons: [
        "Not suitable for dry or sensitive skin",
        "AHA may cause sensitivity — always use SPF",
        "Pricier than basic toners"
      ],
      review: "Dot & Key Pore Tightening Toner is a targeted treatment for oily and large-pored skin. The niacinamide and zinc duo controls sebum, while AHA exfoliates dead skin cells that clog pores. Regular use leads to visibly smoother, tighter-looking skin. Always follow up with SPF when using AHA products, especially during the day."
    },
    {
      name: "Plix Jamun Clarifying Toner",
      brand: "Plix",
      category: "Toner",
      icon: "💜",
      rating: 4.0,
      price: "₹349 – ₹449",
      worthBuying: "yes",
      skinTypes: ["Acne-Prone Skin", "Oily Skin", "Combination Skin"],
      ingredients: ["Jamun Extract", "Salicylic Acid", "Niacinamide", "Aloe Vera"],
      pros: [
        "Salicylic acid clears acne and blackheads",
        "Jamun extract adds brightening benefits",
        "Balances skin pH effectively",
        "Vegan and plant-based",
        "Gentle enough for regular use"
      ],
      cons: [
        "Can be drying with overuse",
        "Not ideal for dry or sensitive skin",
        "Newer brand — fewer long-term reviews"
      ],
      review: "Plix Jamun Clarifying Toner combines the acne-fighting power of salicylic acid with the brightening properties of jamun extract. It effectively clears blackheads, controls breakouts, and balances skin pH after cleansing. The aloe vera base prevents excessive dryness. A solid option for acne-prone and oily skin types looking for a clarifying toner at a reasonable price."
    },
    {
      name: "Cetaphil Gentle Skin Toner",
      brand: "Cetaphil",
      category: "Toner",
      icon: "🧼",
      rating: 4.1,
      price: "₹499 – ₹699",
      worthBuying: "yes",
      skinTypes: ["Sensitive Skin", "Dry Skin", "Normal Skin"],
      ingredients: ["Glycerin", "Niacinamide", "Panthenol", "Aloe Vera"],
      pros: [
        "Ultra-gentle — perfect for sensitive skin",
        "Hydrating rather than drying",
        "Fragrance-free and hypoallergenic",
        "Dermatologist tested",
        "Strengthens skin barrier"
      ],
      cons: [
        "No active exfoliating ingredients",
        "May feel too mild for oily or acne-prone skin",
        "Expensive for a basic toner"
      ],
      review: "Cetaphil Gentle Toner is designed for those who want the benefits of a toner without any irritation. It hydrates and soothes rather than exfoliating, making it ideal for sensitive, reactive, or dry skin. While it won't target acne or pores directly, it perfectly preps skin for the next steps in your routine. The dermatologist-tested formula makes it a safe everyday choice."
    },

    // ===== EXTRA BRAND PRODUCTS =====
    {
      name: "Plix Ashwagandha Anti-Stress Serum",
      brand: "Plix",
      category: "Serum",
      icon: "🌿",
      rating: 4.1,
      price: "₹549 – ₹699",
      worthBuying: "maybe",
      skinTypes: ["Stressed Skin", "Dull Skin", "All Skin Types"],
      ingredients: ["Ashwagandha Extract", "Peptides", "Hyaluronic Acid", "Vitamin E"],
      pros: [
        "Adaptogen-powered — reduces stress-related skin damage",
        "Peptides improve skin firmness",
        "Deeply hydrating formula",
        "Vegan and plant-based",
        "Unique ingredient story"
      ],
      cons: [
        "Limited scientific evidence for ashwagandha in topical form",
        "Results may vary significantly",
        "Expensive for an unproven concept"
      ],
      review: "Plix Ashwagandha Serum is an innovative product riding the adaptogen skincare trend. While the hyaluronic acid and peptides provide solid, evidence-backed hydration and firming benefits, the ashwagandha's topical effectiveness is still emerging in research. The serum itself is pleasant to use and hydrating, but approach the stress-reduction claims with moderate expectations."
    },
    {
      name: "Plum 3% AHA BHA Exfoliating Toner",
      brand: "Plum",
      category: "Toner",
      icon: "⚗️",
      rating: 4.3,
      price: "₹395 – ₹495",
      worthBuying: "yes",
      skinTypes: ["Oily Skin", "Acne-Prone Skin", "Uneven Skin Texture"],
      ingredients: ["Glycolic Acid (AHA)", "Salicylic Acid (BHA)", "Green Tea", "Aloe Vera"],
      pros: [
        "Dual acid exfoliation — AHA and BHA",
        "Smooths skin texture quickly",
        "Reduces blackheads and whiteheads",
        "Alcohol-free formula",
        "Cruelty-free and vegan"
      ],
      cons: [
        "Must use SPF daily when using this toner",
        "Can over-exfoliate if used more than 3x per week",
        "Not for beginners or sensitive skin"
      ],
      review: "Plum AHA BHA Toner is a powerful exfoliating toner that delivers smooth, clear skin with regular use. The combination of glycolic acid and salicylic acid works on both the skin surface and inside pores simultaneously — tackling texture, blackheads, and dullness. Suitable for oily and acne-prone skin, but must always be paired with SPF. Use 2-3 times per week maximum."
    }
  ];

  const suggestions = [
    "Plum Sunscreen",
    "Cetaphil Moisturiser",
    "Plix Vitamin C Serum",
    "Dot & Key Toner",
    "Plum Lip Balm",
    "Maybelline Kajal",
    "Sugar Lipstick",
    "The Ordinary Niacinamide",
    "Lakme Foundation",
    "Plix Jamun Toner"
  ];

  const productInput = document.getElementById('productInput');
  const reviewBtn    = document.getElementById('reviewBtn');
  const loading      = document.getElementById('loading');
  const notFound     = document.getElementById('notFound');
  const result       = document.getElementById('result');
  const tagsContainer = document.getElementById('suggestionTags');

  suggestions.forEach(s => {
    const tag = document.createElement('div');
    tag.className = 'tag';
    tag.textContent = s;
    tag.onclick = () => { productInput.value = s; getReview(); };
    tagsContainer.appendChild(tag);
  });

  reviewBtn.addEventListener('click', getReview);
  productInput.addEventListener('keypress', e => { if (e.key === 'Enter') getReview(); });

  function getReview() {
    const query = productInput.value.trim().toLowerCase();
    if (!query) { alert('Please enter a product name!'); return; }

    result.style.display = 'none';
    notFound.style.display = 'none';
    loading.style.display = 'block';

    setTimeout(() => {
      loading.style.display = 'none';

      const product = dataset.find(p =>
        p.name.toLowerCase().includes(query) ||
        p.brand.toLowerCase().includes(query) ||
        p.category.toLowerCase().includes(query) ||
        query.split(' ').some(word => word.length > 2 && p.name.toLowerCase().includes(word))
      );

      if (!product) {
        notFound.style.display = 'block';
        return;
      }

      document.getElementById('productIcon').textContent = product.icon;
      document.getElementById('productName').textContent = product.name;
      document.getElementById('productBrand').textContent = product.brand;
      document.getElementById('productCategory').textContent = product.category;
      document.getElementById('productRating').textContent = product.rating + ' / 5';
      document.getElementById('productStars').textContent = getStars(product.rating);
      document.getElementById('productPrice').textContent = product.price;
      document.getElementById('reviewText').textContent = product.review;

      const verdictEl = document.getElementById('verdict');
      if (product.worthBuying === 'yes') {
        verdictEl.textContent = '👍 Yes, Buy It!';
        verdictEl.className = 'verdict yes';
      } else if (product.worthBuying === 'no') {
        verdictEl.textContent = '👎 Skip It';
        verdictEl.className = 'verdict no';
      } else {
        verdictEl.textContent = '🤔 Maybe';
        verdictEl.className = 'verdict maybe';
      }

      const prosList = document.getElementById('prosList');
      prosList.innerHTML = '';
      product.pros.forEach(p => {
        const li = document.createElement('li');
        li.textContent = p;
        prosList.appendChild(li);
      });

      const consList = document.getElementById('consList');
      consList.innerHTML = '';
      product.cons.forEach(c => {
        const li = document.createElement('li');
        li.textContent = c;
        consList.appendChild(li);
      });

      const skinEl = document.getElementById('skinTypes');
      skinEl.innerHTML = product.skinTypes.map(s => `<span class="skin-tag">${s}</span>`).join('');

      const ingEl = document.getElementById('ingredients');
      ingEl.innerHTML = product.ingredients.map(i => `<span class="skin-tag">${i}</span>`).join('');

      result.style.display = 'block';
      result.scrollIntoView({ behavior: 'smooth', block: 'start' });

    }, 900);
  }

  function getStars(rating) {
    const full = Math.floor(rating);
    const half = rating % 1 >= 0.5 ? 1 : 0;
    const empty = 5 - full - half;
    return '★'.repeat(full) + (half ? '½' : '') + '☆'.repeat(empty);
  }
</script>

</body>
</html># cosmetic-review-chatbot
