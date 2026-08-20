<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101828">

<title>BookSwap.in | Read More. Spend Less. Waste Less.</title>

<style>
:root {
    --bg:#f5f7fb;
    --surface:#fff;
    --surface2:#eef2f7;
    --text:#101828;
    --muted:#667085;
    --border:#d8dee8;
    --primary:#42d392;
    --primary-dark:#159b61;
    --navy:#101828;
    --navy2:#172a46;
    --gold:#f5c451;
    --danger:#ef6671;
    --blue:#4f7cff;
    --shadow:0 12px 35px rgba(16,24,40,.08);
}

body.dark {
    --bg:#0c1320;
    --surface:#121c2b;
    --surface2:#1a2638;
    --text:#f5f7fb;
    --muted:#a6b1c0;
    --border:#2a394d;
    --navy:#09101c;
    --navy2:#13243d;
    --shadow:0 12px 35px rgba(0,0,0,.25);
}

* {
    box-sizing:border-box;
    margin:0;
    padding:0;
}

html {
    scroll-behavior:smooth;
}

body {
    font-family:Arial,Helvetica,sans-serif;
    background:var(--bg);
    color:var(--text);
}

button,input,select,textarea {
    font:inherit;
}

button {
    cursor:pointer;
}

header {
    position:sticky;
    top:0;
    z-index:2000;
    background:rgba(16,24,40,.97);
    color:white;
    border-bottom:1px solid rgba(255,255,255,.08);
}

.navbar {
    width:92%;
    max-width:1350px;
    margin:auto;
    min-height:72px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:15px;
}

.brand {
    display:flex;
    align-items:center;
    gap:11px;
    cursor:pointer;
}

.brand-icon {
    width:44px;
    height:44px;
    border-radius:12px;
    display:grid;
    place-items:center;
    background:var(--primary);
    color:var(--navy);
    font-size:24px;
}

.brand-title {
    font-size:21px;
    font-weight:900;
}

.brand-title span {
    color:var(--primary);
}

.brand-subtitle {
    font-size:10px;
    color:#b5c0ce;
    margin-top:2px;
}

.nav-links {
    display:flex;
    gap:4px;
    align-items:center;
}

.nav-btn {
    color:#e9edf4;
    background:transparent;
    border:0;
    padding:10px 12px;
    border-radius:8px;
}

.nav-btn:hover {
    background:#22334f;
}

.nav-btn.primary {
    background:var(--primary);
    color:var(--navy);
    font-weight:800;
}

.icon-btn {
    width:40px;
    height:40px;
    border-radius:10px;
    border:1px solid rgba(255,255,255,.12);
    background:transparent;
    color:white;
}

.icon-btn:hover {
    background:#22334f;
}

/* HERO */

.hero {
    color:white;
    background:
        radial-gradient(circle at 12% 15%,rgba(66,211,146,.18),transparent 25%),
        radial-gradient(circle at 85% 20%,rgba(79,124,255,.18),transparent 30%),
        linear-gradient(135deg,var(--navy),var(--navy2));
    padding:90px 5% 130px;
}

.hero-inner {
    width:92%;
    max-width:1250px;
    margin:auto;
    display:grid;
    grid-template-columns:1.15fr .85fr;
    gap:45px;
    align-items:center;
}

.hero-badge {
    display:inline-flex;
    padding:8px 13px;
    border-radius:99px;
    background:rgba(66,211,146,.12);
    color:var(--primary);
    border:1px solid rgba(66,211,146,.25);
    font-weight:800;
    margin-bottom:20px;
}

.hero h1 {
    font-size:clamp(46px,7vw,78px);
    line-height:.98;
    margin-bottom:18px;
}

.hero h1 span {
    color:var(--primary);
}

.hero-copy {
    color:#d5deea;
    line-height:1.7;
    font-size:18px;
    max-width:680px;
}

.hero-buttons {
    display:flex;
    flex-wrap:wrap;
    gap:11px;
    margin-top:28px;
}

.btn {
    border:0;
    border-radius:10px;
    padding:12px 18px;
    font-weight:800;
}

.btn-primary {
    background:var(--primary);
    color:var(--navy);
}

.btn-dark {
    background:#243a5e;
    color:white;
}

.btn-light {
    background:var(--surface2);
    color:var(--text);
}

.btn-danger {
    background:var(--danger);
    color:white;
}

.btn-blue {
    background:var(--blue);
    color:white;
}

.btn-gold {
    background:var(--gold);
    color:#3b2a00;
}

.hero-card {
    background:rgba(255,255,255,.07);
    border:1px solid rgba(255,255,255,.11);
    border-radius:22px;
    padding:22px;
}

.hero-mini-card {
    background:rgba(255,255,255,.08);
    border-radius:14px;
    padding:16px;
    margin-top:12px;
}

.hero-mini-row {
    display:flex;
    justify-content:space-between;
    gap:10px;
    color:#e6ebf2;
    font-size:13px;
    margin-top:12px;
}

.hero-mini-title {
    font-size:18px;
    font-weight:800;
}

/* STATS */

.stats-wrap {
    width:92%;
    max-width:1150px;
    margin:-46px auto 45px;
    position:relative;
    z-index:20;
}

.stats {
    background:var(--surface);
    border-radius:18px;
    box-shadow:var(--shadow);
    display:grid;
    grid-template-columns:repeat(5,1fr);
    overflow:hidden;
}

.stat {
    padding:22px 14px;
    text-align:center;
    border-right:1px solid var(--border);
}

.stat:last-child {
    border-right:0;
}

.stat-number {
    font-size:28px;
    font-weight:900;
    color:var(--primary-dark);
}

.stat-label {
    color:var(--muted);
    font-size:12px;
    margin-top:5px;
}

/* GENERAL */

.container {
    width:92%;
    max-width:1250px;
    margin:55px auto;
}

.section-heading {
    display:flex;
    justify-content:space-between;
    align-items:end;
    gap:15px;
    margin-bottom:18px;
}

.section-title {
    font-size:30px;
}

.section-subtitle {
    color:var(--muted);
    margin-top:5px;
    line-height:1.6;
}

.card {
    background:var(--surface);
    border:1px solid var(--border);
    border-radius:17px;
    box-shadow:var(--shadow);
}

/* FEATURED */

.featured-grid {
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:18px;
}

.featured-card {
    padding:22px;
    background:linear-gradient(135deg,var(--navy),var(--navy2));
    color:white;
    border-radius:17px;
    min-height:180px;
}

/* MARKETPLACE */

.market-tools {
    padding:20px;
}

.search-line {
    display:grid;
    grid-template-columns:2fr repeat(3,1fr);
    gap:10px;
}

.filter-line {
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:10px;
    margin-top:10px;
}

input,select,textarea {
    width:100%;
    border:1px solid var(--border);
    border-radius:9px;
    background:var(--surface);
    color:var(--text);
    padding:12px;
    outline:none;
}

input:focus,select:focus,textarea:focus {
    border-color:var(--primary-dark);
}

.books-grid {
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:18px;
    margin-top:22px;
}

.book-card {
    overflow:hidden;
}

.book-image {
    height:220px;
    background:var(--surface2);
    display:grid;
    place-items:center;
    position:relative;
}

.book-image img {
    width:100%;
    height:100%;
    object-fit:cover;
}

.book-placeholder {
    font-size:72px;
}

.favorite-btn {
    position:absolute;
    top:10px;
    right:10px;
    width:38px;
    height:38px;
    border:0;
    border-radius:50%;
    background:white;
    color:#d64661;
    font-size:18px;
}

.book-body {
    padding:17px;
}

.book-title {
    font-size:18px;
    font-weight:900;
}

.book-author {
    color:var(--muted);
    font-size:12px;
    margin-top:3px;
}

.badges {
    display:flex;
    gap:6px;
    flex-wrap:wrap;
    margin:10px 0;
}

.badge {
    font-size:10px;
    border-radius:999px;
    padding:5px 8px;
    font-weight:800;
}

.badge-green {
    background:rgba(66,211,146,.14);
    color:var(--primary-dark);
}

.badge-blue {
    background:rgba(79,124,255,.13);
    color:var(--blue);
}

.badge-gold {
    background:rgba(245,196,81,.18);
    color:#916d00;
}

.book-meta {
    color:var(--muted);
    font-size:12px;
    line-height:1.75;
}

.book-price {
    color:var(--primary-dark);
    font-size:22px;
    font-weight:900;
    margin-top:8px;
}

.book-price small {
    color:#98a2b3;
    text-decoration:line-through;
    font-size:11px;
}

.book-actions {
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:7px;
    margin-top:10px;
}

.book-actions button {
    border:0;
    border-radius:8px;
    padding:9px 4px;
    font-size:11px;
    font-weight:900;
}

.action-buy {
    background:var(--navy);
    color:white;
}

.action-swap {
    background:var(--primary);
    color:var(--navy);
}

.action-offer {
    background:var(--gold);
    color:#3b2a00;
}

.action-message {
    background:var(--surface2);
    color:var(--text);
}

.sold-overlay {
    padding:8px;
    background:var(--danger);
    color:white;
    text-align:center;
    font-weight:900;
    font-size:12px;
}

.empty-state {
    grid-column:1/-1;
    text-align:center;
    padding:65px 20px;
}

.empty-icon {
    font-size:65px;
}

/* FORM */

.form-card {
    padding:24px;
}

.form-grid {
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:15px;
}

.field label {
    font-size:12px;
    font-weight:900;
    display:block;
    margin-bottom:6px;
}

.full {
    grid-column:1/-1;
}

.help {
    color:var(--muted);
    font-size:11px;
    margin-top:5px;
}

.location-box {
    background:var(--surface2);
    border:1px solid var(--border);
    padding:17px;
    border-radius:12px;
}

.location-options {
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:10px;
    margin-top:12px;
}

.location-option {
    background:var(--surface);
    border:1px solid var(--border);
    border-radius:10px;
    padding:13px 8px;
    text-align:center;
    cursor:pointer;
}

.location-option.active {
    border-color:var(--primary-dark);
    background:rgba(66,211,146,.10);
}

.custom-location {
    display:none;
    margin-top:12px;
}

.custom-location.show {
    display:block;
}

.image-preview {
    margin-top:10px;
}

.image-preview img {
    width:150px;
    height:150px;
    object-fit:cover;
    border-radius:12px;
}

.form-submit {
    width:100%;
    padding:14px;
}

/* DASHBOARD */

.dashboard-grid {
    display:grid;
    grid-template-columns:1.1fr .9fr;
    gap:18px;
}

.dashboard-card {
    padding:22px;
}

.dashboard-list {
    margin-top:15px;
    display:grid;
    gap:10px;
}

.dashboard-item {
    border:1px solid var(--border);
    border-radius:11px;
    padding:12px;
    display:flex;
    justify-content:space-between;
    gap:15px;
    align-items:center;
}

.dashboard-actions {
    display:flex;
    gap:6px;
    flex-wrap:wrap;
}

.dashboard-actions button {
    border:0;
    border-radius:7px;
    padding:8px 9px;
    font-size:11px;
    font-weight:800;
}

/* IMPACT */

.impact {
    background:linear-gradient(135deg,var(--navy),var(--navy2));
    color:white;
    padding:32px;
    border-radius:18px;
}

.impact-grid {
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
    margin-top:20px;
}

.impact-box {
    padding:18px;
    border-radius:13px;
    background:rgba(255,255,255,.07);
}

.impact-number {
    color:var(--primary);
    font-size:32px;
    font-weight:900;
}

/* MODAL */

.modal {
    position:fixed;
    inset:0;
    z-index:5000;
    background:rgba(0,0,0,.62);
    display:none;
    align-items:center;
    justify-content:center;
    padding:18px;
}

.modal.show {
    display:flex;
}

.modal-card {
    background:var(--surface);
    color:var(--text);
    width:100%;
    max-width:620px;
    max-height:90vh;
    overflow-y:auto;
    border-radius:18px;
    padding:22px;
}

.modal-head {
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:18px;
}

.close-btn {
    width:36px;
    height:36px;
    border-radius:50%;
    border:0;
    background:var(--surface2);
    color:var(--text);
}

/* TOAST */

.toast {
    position:fixed;
    right:18px;
    bottom:18px;
    z-index:7000;
    background:var(--navy);
    color:white;
    border-radius:11px;
    padding:13px 16px;
    display:none;
}

.toast.show {
    display:block;
}

/* FOOTER */

footer {
    background:var(--navy);
    color:#d8e0eb;
    text-align:center;
    padding:38px 20px;
    margin-top:80px;
}

footer strong {
    color:var(--primary);
}

.footer-small {
    margin-top:7px;
    color:#9ba8ba;
    font-size:12px;
}

/* RESPONSIVE */

@media(max-width:1100px) {
    .books-grid {
        grid-template-columns:repeat(3,1fr);
    }

    .search-line {
        grid-template-columns:2fr 1fr 1fr;
    }

    .filter-line {
        grid-template-columns:repeat(3,1fr);
    }
}

@media(max-width:850px) {
    .hero-inner {
        grid-template-columns:1fr;
    }

    .stats {
        grid-template-columns:repeat(2,1fr);
    }

    .featured-grid {
        grid-template-columns:1fr;
    }

    .books-grid {
        grid-template-columns:repeat(2,1fr);
    }

    .dashboard-grid {
        grid-template-columns:1fr;
    }
}

@media(max-width:650px) {
    .nav-links .nav-btn:not(.primary) {
        display:none;
    }

    .hero {
        padding:70px 4% 120px;
    }

    .stats {
        grid-template-columns:1fr;
    }

    .container {
        width:94%;
    }

    .books-grid {
        grid-template-columns:1fr;
    }

    .search-line,
    .filter-line,
    .form-grid {
        grid-template-columns:1fr;
    }

    .full {
        grid-column:auto;
    }

    .location-options,
    .impact-grid {
        grid-template-columns:1fr;
    }
}
</style>
</head>

<body>

<header>
<div class="navbar">

<div class="brand" onclick="goHome()">
<div class="brand-icon">📚</div>

<div>
<div class="brand-title">
Book<span>Swap</span>
</div>

<div class="brand-subtitle">
BOOKSWAP.IN • STUDENT MARKETPLACE
</div>
</div>
</div>

<div class="nav-links">

<button class="nav-btn" onclick="scrollToId('marketplace')">
Marketplace
</button>

<button class="nav-btn" onclick="scrollToId('sell')">
Sell / Swap
</button>

<button class="nav-btn" onclick="scrollToId('dashboard')">
My Listings
</button>

<button class="nav-btn" onclick="toggleFavorites()">
❤️ Favorites
</button>

<button class="icon-btn" onclick="toggleNotifications()">
🔔
</button>

<button class="icon-btn" onclick="toggleDarkMode()">
🌓
</button>

<button class="nav-btn primary" onclick="scrollToId('sell')">
+ List Book
</button>

</div>
</div>
</header>

<section class="hero" id="home">

<div class="hero-inner">

<div>

<div class="hero-badge">
🦈 School Startup • Book Marketplace
</div>

<h1>
Your old book<br>
deserves a <span>second chapter.</span>
</h1>

<p class="hero-copy">
Buy, sell, swap, negotiate or give away books.
BookSwap connects students with books they need
while helping useful books stay in circulation.
</p>

<div class="hero-buttons">

<button class="btn btn-primary"
onclick="scrollToId('marketplace')">
🔎 Find a Book
</button>

<button class="btn btn-dark"
onclick="scrollToId('sell')">
📚 List My Book
</button>

</div>

</div>

<div class="hero-card">

<div style="font-size:13px;color:#aeb8c8;">
⭐ HOW BOOKSWAP WORKS
</div>

<div class="hero-mini-card">

<div class="hero-mini-title">
📚 Give your old books a new reader.
</div>

<div class="hero-mini-row">
<span>Buy</span>
<strong>Save money</strong>
</div>

<div class="hero-mini-row">
<span>Swap</span>
<strong>Trade smarter</strong>
</div>

<div class="hero-mini-row">
<span>Free</span>
<strong>Pass it on</strong>
</div>

<div class="hero-mini-row">
<span>Offer</span>
<strong>Negotiate</strong>
</div>

</div>

</div>

</div>

</section>

<div class="stats-wrap">

<div class="stats">

<div class="stat">
<div class="stat-number" id="statBooks">0</div>
<div class="stat-label">Books Listed</div>
</div>

<div class="stat">
<div class="stat-number" id="statAvailable">0</div>
<div class="stat-label">Available Now</div>
</div>

<div class="stat">
<div class="stat-number" id="statReused">0</div>
<div class="stat-label">Books Reused</div>
</div>

<div class="stat">
<div class="stat-number" id="statFavorites">0</div>
<div class="stat-label">Favorites</div>
</div>

<div class="stat">
<div class="stat-number">🌱</div>
<div class="stat-label">Less Waste</div>
</div>

</div>

</div>

<section class="container">

<div class="section-heading">

<div>

<h2 class="section-title">
⭐ Featured Books
</h2>

<p class="section-subtitle">
Books listed by real users will appear here.
</p>

</div>

</div>

<div class="featured-grid" id="featuredBooks">

<div class="card" style="padding:30px;text-align:center;grid-column:1/-1;">
<div style="font-size:45px;">📚</div>
<h3 style="margin-top:10px;">
No featured books yet
</h3>
<p class="section-subtitle">
Be the first person to list a book!
</p>
<button class="btn btn-primary"
style="margin-top:15px;"
onclick="scrollToId('sell')">
+ List the First Book
</button>
</div>

</div>

</section>

<section class="container" id="marketplace">

<div class="section-heading">

<div>

<h2 class="section-title">
📖 Marketplace
</h2>

<p class="section-subtitle">
Only books added by users appear here.
</p>

</div>

<button class="btn btn-light"
onclick="resetFilters()">
Reset Filters
</button>

</div>

<div class="card market-tools">

<div class="search-line">

<input
id="search"
type="text"
placeholder="🔎 Search book, author or subject..."
oninput="renderBooks()"
>

<select id="subjectFilter" onchange="renderBooks()">
<option value="all">All Subjects</option>
<option>Maths</option>
<option>Science</option>
<option>English</option>
<option>Social Science</option>
<option>French</option>
<option>Storybook</option>
<option>Other</option>
</select>

<select id="classFilter" onchange="renderBooks()">
<option value="all">All Classes</option>
<option value="6">Class 6</option>
<option value="7">Class 7</option>
<option value="8">Class 8</option>
<option value="9">Class 9</option>
<option value="10">Class 10</option>
</select>

<select id="typeFilter" onchange="renderBooks()">
<option value="all">Buy / Swap / Free</option>
<option value="Sale">For Sale</option>
<option value="Swap">For Swap</option>
<option value="Free">Free</option>
<option value="Both">Sell OR Swap</option>
</select>

</div>

<div class="filter-line">

<select id="conditionFilter" onchange="renderBooks()">
<option value="all">Any Condition</option>
<option>Like New</option>
<option>Good</option>
<option>Used</option>
<option>Heavily Used</option>
</select>

<select id="priceFilter" onchange="renderBooks()">
<option value="all">Any Price</option>
<option value="0">Free</option>
<option value="100">Under ₹100</option>
<option value="250">Under ₹250</option>
<option value="500">Under ₹500</option>
</select>

<select id="locationFilter" onchange="renderBooks()">
<option value="all">Any Pickup</option>
<option value="School">🏫 School</option>
<option value="Public">📍 Public Place</option>
<option value="Other">📌 Other</option>
</select>

<select id="sortFilter" onchange="renderBooks()">
<option value="new">Newest First</option>
<option value="low">Price: Low → High</option>
<option value="high">Price: High → Low</option>
</select>

<select id="statusFilter" onchange="renderBooks()">
<option value="Available">Available</option>
<option value="all">All Status</option>
<option value="Sold">Sold</option>
</select>

</div>

</div>

<div class="books-grid" id="booksGrid"></div>

</section>

<section class="container" id="sell">

<div class="section-heading">

<div>

<h2 class="section-title">
➕ List Your Book
</h2>

<p class="section-subtitle">
Add your own book to the BookSwap marketplace.
</p>

</div>

</div>

<div class="card form-card">

<div class="form-grid">

<div class="field">
<label>Book Name *</label>
<input id="bookName"
type="text"
placeholder="Example: My Science Textbook">
</div>

<div class="field">
<label>Author</label>
<input id="author"
type="text"
placeholder="Author name">
</div>

<div class="field">
<label>Subject</label>

<select id="bookSubject">
<option>Maths</option>
<option>Science</option>
<option>English</option>
<option>Social Science</option>
<option>French</option>
<option>Storybook</option>
<option>Other</option>
</select>

</div>

<div class="field">
<label>Class</label>

<select id="bookClass">
<option value="6">Class 6</option>
<option value="7">Class 7</option>
<option value="8">Class 8</option>
<option value="9">Class 9</option>
<option value="10">Class 10</option>
</select>

</div>

<div class="field">
<label>Your Name *</label>
<input id="sellerName"
type="text"
placeholder="Your name">
</div>

<div class="field">
<label>Condition</label>

<select id="bookCondition">
<option>Like New</option>
<option>Good</option>
<option>Used</option>
<option>Heavily Used</option>
</select>

</div>

<div class="field">
<label>Listing Type</label>

<select id="bookType" onchange="updateListingPrice()">
<option value="Sale">💰 Sell</option>
<option value="Swap">🔄 Swap</option>
<option value="Free">🎁 Free</option>
<option value="Both">🤝 Sell OR Swap</option>
</select>

</div>

<div class="field">
<label>Original Price ₹</label>

<input id="originalPrice"
type="number"
min="0"
placeholder="500"
oninput="updateListingPrice()">

</div>

<div class="field">
<label>Your Price ₹</label>

<input id="bookPrice"
type="number"
min="0"
placeholder="250">

<p class="help
