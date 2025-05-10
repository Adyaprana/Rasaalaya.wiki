
<p align="center">
  <img src="static/images/logo.png" alt="Rasaalaya Logo" width="120"/>
</p>
<h1 align="center">🗂️ Rasaalaya Wiki</h1>
<p align="center">🍽️ Your go-to Flask-powered restaurant listing & ordering platform</p>

---

## 📋 Table of Contents

1. [Overview](#overview)  
2. [Features](#features)  
3. [Architecture & Tech Stack](#architecture--tech-stack)  
4. [Getting Started](#getting-started)  
   - [Prerequisites](#prerequisites)  
   - [Installation](#installation)  
   - [Running Locally](#running-locally)  
5. [Folder Structure](#folder-structure)  
6. [Core Workflows](#core-workflows)  
   - [Restaurant Listing](#restaurant-listing)  
   - [Menu & Ordering](#menu--ordering)  
   - [Table Reservation](#table-reservation)  
   - [Community Forum](#community-forum)  
   - [Dark/Light Theme Toggle](#darklight-theme-toggle)  
7. [Styling & Theming](#styling--theming)  
8. [API Endpoints](#api-endpoints)  
9. [Database Schema](#database-schema)  
10. [Testing](#testing)  
11. [Deployment](#deployment)  
12. [Contributing](#contributing)  
13. [License](#license)  
14. [Acknowledgments](#acknowledgments)  

---

## 🧐 Overview

**Rasaalaya** is a dynamic, responsive web application built with **Flask**. It allows users to:

- Browse restaurants by cuisine  
- View detailed menus with images, descriptions, prices, and ratings  
- Place food orders through a simple multi-step workflow  
- Reserve tables at restaurants  
- Participate in a community forum for reviews and discussions  
- Toggle between light and dark modes (preference stored in `localStorage`)

---

## ✨ Features

- **Cuisine-based Listings**: Filter by veg/non-veg, regional and international cuisines  
- **Dynamic Menus**: Jinja2 templates render menus on the fly  
- **Ordering Flow**:  
  1. Select items from the “Order Now” page  
  2. Complete order form (name, quantity, address)  
  3. View confirmation with total price  
- **Table Reservations**: Date/time picker, party size, contact details  
- **Community Forum**: Create/read posts; comment and discuss  
- **Responsive UI/UX**: Grid & Flex layouts, premium hover effects, image zoom  
- **Theme Toggle**: Light & dark modes with smooth transitions  
- **Modular Codebase**: Clear separation of routes, templates, and static assets  

---

## 🏗️ Architecture & Tech Stack

- **Backend**: Python 3.12, Flask 2.1.1  
- **Templating**: Jinja2  
- **Frontend**: HTML5, CSS3 (Flexbox & Grid), JavaScript  
- **Data Storage**: SQLite (default, easily swappable)  
- **Version Control**: Git & GitHub  
- **Dev Tools**: VSCode/PyCharm, Prettier, flake8 (PEP8)

---

## 🚀 Getting Started

### Prerequisites

- Python 3.7+  
- Git  
- (Optional) Virtual environment tool (venv, pipenv, etc.)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Adyaprana/Rasaalaya.git
cd Rasaalaya

# 2. Create & activate a virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
Running Locally
bash
Copy
Edit
# Unix/macOS
export FLASK_APP=app.py
# Windows
set FLASK_APP=app.py

flask run
Visit http://127.0.0.1:5000 in your browser.
```
<html>
<body>
<!--StartFragment--><h2 data-start="3502" data-end="3524" class="">📁 Folder Structure</h2>
<pre class="overflow-visible!" data-start="3526" data-end="4506"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">plaintext</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-plaintext"><span><span>Rasaalaya/
├── app.py                   # Flask app &amp; route definitions
├── requirements.txt         # Python dependencies
├── LICENSE                  # MIT License
├── .gitignore               # ignores venv, __pycache__, etc.
├── static/
│   ├── css/
│   │   └── style.css        # Core styles (responsive, themes)
│   ├── js/
│   │   └── main.js          # Theme toggle script
│   └── images/              # Dish &amp; logo images
└── templates/
    ├── base.html            # Layout (header, footer, nav)
    ├── index.html           # Restaurant listing
    ├── restaurant.html      # Restaurant menu
    ├── order_menu.html      # Consolidated “Order Now” page
    ├── order.html           # Order form
    ├── order_success.html   # Confirmation page
    ├── reserve.html         # Table reservation form
    ├── forum.html           # Community forum list
    ├── view_post.html       # Single forum post view
    └── new_post.html        # Create forum post
</span></span></code></div></div></pre>
<hr data-start="4508" data-end="4511" class="">
<h2 data-start="4513" data-end="4533" class="">⚙️ Core Workflows</h2>
<h3 data-start="4535" data-end="4557" class="">Restaurant Listing</h3>
<ol data-start="4559" data-end="4711">
<li data-start="4559" data-end="4604" class="">
<p data-start="4562" data-end="4604" class=""><strong data-start="4562" data-end="4576">Home (<code data-start="4570" data-end="4573">/</code>)</strong> displays all restaurants.</p>
</li>
<li data-start="4605" data-end="4666" class="">
<p data-start="4608" data-end="4666" class="">Filter by cuisine with query params: <code data-start="4645" data-end="4663">?cuisine=italian</code>.</p>
</li>
<li data-start="4667" data-end="4711" class="">
<p data-start="4670" data-end="4711" class="">Click a restaurant name to view its menu.</p>
</li>
</ol>
<h3 data-start="4713" data-end="4732" class="">Menu &amp; Ordering</h3>
<ol data-start="4734" data-end="4874">
<li data-start="4734" data-end="4786" class="">
<p data-start="4737" data-end="4786" class=""><strong data-start="4737" data-end="4750">Menu Page</strong>: <code data-start="4752" data-end="4770">/restaurant/&lt;id&gt;</code> shows dishes.</p>
</li>
<li data-start="4787" data-end="4820" class="">
<p data-start="4790" data-end="4820" class="">“Order Now” → <code data-start="4804" data-end="4817">/order/menu</code>.</p>
</li>
<li data-start="4821" data-end="4874" class="">
<p data-start="4824" data-end="4874" class="">Fill in details → POST to <code data-start="4850" data-end="4858">/order</code> → success page.</p>
</li>
</ol>
<h3 data-start="4876" data-end="4897" class="">Table Reservation</h3>
<ol data-start="4899" data-end="5007">
<li data-start="4899" data-end="4955" class="">
<p data-start="4902" data-end="4955" class=""><strong data-start="4902" data-end="4918">Reserve Page</strong>: <code data-start="4920" data-end="4930">/reserve</code> with date/time picker.</p>
</li>
<li data-start="4956" data-end="5007" class="">
<p data-start="4959" data-end="5007" class="">Submit form → POST to <code data-start="4981" data-end="4991">/reserve</code> → confirmation.</p>
</li>
</ol>
<h3 data-start="5009" data-end="5028" class="">Community Forum</h3>
<ol data-start="5030" data-end="5130">
<li data-start="5030" data-end="5067" class="">
<p data-start="5033" data-end="5067" class=""><strong data-start="5033" data-end="5042">Forum</strong>: <code data-start="5044" data-end="5052">/forum</code> lists posts.</p>
</li>
<li data-start="5068" data-end="5096" class="">
<p data-start="5071" data-end="5096" class="">New Post → <code data-start="5082" data-end="5093">/new_post</code>.</p>
</li>
<li data-start="5097" data-end="5130" class="">
<p data-start="5100" data-end="5130" class="">View Post → <code data-start="5112" data-end="5129">/view_post/&lt;id&gt;</code>.</p>
</li>
</ol>
<h3 data-start="5132" data-end="5159" class="">Dark/Light Theme Toggle</h3>
<ul data-start="5161" data-end="5257">
<li data-start="5161" data-end="5188" class="">
<p data-start="5163" data-end="5188" class="">Toggle switch in header</p>
</li>
<li data-start="5189" data-end="5220" class="">
<p data-start="5191" data-end="5220" class="">JS toggles <code data-start="5202" data-end="5218">body.dark-mode</code></p>
</li>
<li data-start="5221" data-end="5257" class="">
<p data-start="5223" data-end="5257" class="">Preference saved in <code data-start="5243" data-end="5257">localStorage</code></p>
</li>
</ul>
<hr data-start="5259" data-end="5262" class="">
<h2 data-start="5264" data-end="5287" class="">🎨 Styling &amp; Theming</h2>
<ul data-start="5289" data-end="5519">
<li data-start="5289" data-end="5334" class="">
<p data-start="5291" data-end="5334" class="">CSS variables for brand colors in <code data-start="5325" data-end="5332">:root</code></p>
</li>
<li data-start="5335" data-end="5395" class="">
<p data-start="5337" data-end="5395" class=""><code data-start="5337" data-end="5349">.dark-mode</code> overrides for dark backgrounds &amp; light text</p>
</li>
<li data-start="5396" data-end="5446" class="">
<p data-start="5398" data-end="5446" class="">Responsive breakpoints at 1024px, 768px, 480px</p>
</li>
<li data-start="5447" data-end="5519" class="">
<p data-start="5449" data-end="5519" class="">Card components with uniform aspect ratios, hover lifts, and shadows</p>
</li>
</ul>
<hr data-start="5521" data-end="5524" class="">
<h2 data-start="5526" data-end="5545" class="">🔌 API Endpoints</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">

**1. Home & Restaurant**  
- `GET /`  
  → Home / Restaurant listing  
- `GET /restaurant/<int:id>`  
  → Single restaurant menu  

**2. Ordering**  
- `GET /order/menu`  
  → Consolidated “Order Now” page  
- `GET /order`  
  → Display order form  
- `POST /order`  
  → Submit an order  
- `GET /order_success`  
  → Order confirmation page  

**3. Table Reservation**  
- `GET /reserve`  
  → Display reservation form  
- `POST /reserve`  
  → Submit reservation request  

**4. Forum**  
- `GET /forum`  
  → Forum post list  
- `GET /new_post`  
  → Show “create new post” form  
- `POST /new_post`  
  → Submit new forum post  
- `GET /view_post/<int:id>`  
  → View a specific forum post  

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="6395" data-end="6398" class="">
<h2 data-start="6400" data-end="6422" class="">🗄️ Database Schema</h2>
<ul data-start="6424" data-end="6776">
<li data-start="6424" data-end="6482" class="">
<p data-start="6426" data-end="6482" class=""><strong data-start="6426" data-end="6440">Restaurant</strong>: <code data-start="6442" data-end="6446">id</code>, <code data-start="6448" data-end="6454">name</code>, <code data-start="6456" data-end="6469">description</code>, <code data-start="6471" data-end="6480">cuisine</code></p>
</li>
<li data-start="6483" data-end="6563" class="">
<p data-start="6485" data-end="6563" class=""><strong data-start="6485" data-end="6497">MenuItem</strong>: <code data-start="6499" data-end="6503">id</code>, <code data-start="6505" data-end="6520">restaurant_id</code>, <code data-start="6522" data-end="6528">name</code>, <code data-start="6530" data-end="6543">description</code>, <code data-start="6545" data-end="6552">price</code>, <code data-start="6554" data-end="6561">image</code></p>
</li>
<li data-start="6564" data-end="6640" class="">
<p data-start="6566" data-end="6640" class=""><strong data-start="6566" data-end="6575">Order</strong>: <code data-start="6577" data-end="6581">id</code>, <code data-start="6583" data-end="6589">name</code>, <code data-start="6591" data-end="6602">food_item</code>, <code data-start="6604" data-end="6614">quantity</code>, <code data-start="6616" data-end="6625">address</code>, <code data-start="6627" data-end="6638">timestamp</code></p>
</li>
<li data-start="6641" data-end="6715" class="">
<p data-start="6643" data-end="6715" class=""><strong data-start="6643" data-end="6658">Reservation</strong>: <code data-start="6660" data-end="6664">id</code>, <code data-start="6666" data-end="6672">name</code>, <code data-start="6674" data-end="6686">party_size</code>, <code data-start="6688" data-end="6694">date</code>, <code data-start="6696" data-end="6702">time</code>, <code data-start="6704" data-end="6713">contact</code></p>
</li>
<li data-start="6716" data-end="6776" class="">
<p data-start="6718" data-end="6776" class=""><strong data-start="6718" data-end="6726">Post</strong>: <code data-start="6728" data-end="6732">id</code>, <code data-start="6734" data-end="6741">title</code>, <code data-start="6743" data-end="6751">author</code>, <code data-start="6753" data-end="6759">body</code>, <code data-start="6761" data-end="6774">date_posted</code></p>
</li>
</ul>
<hr data-start="6778" data-end="6781" class="">
<h2 data-start="6783" data-end="6796" class="">🧪 Testing</h2>
<ul data-start="6798" data-end="6999">
<li data-start="6798" data-end="6838" class="">
<p data-start="6800" data-end="6838" class="">Ensure virtual environment is active</p>
</li>
<li data-start="6839" data-end="6936" class="">
<p data-start="6841" data-end="6866" class="">Run linter &amp; formatter:</p>
<pre class="overflow-visible!" data-start="6869" data-end="6936"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>flake8 .
prettier --check </span><span><span class="hljs-string">"static/css/**/*.css"</span></span><span>
</span></span></code></div></div></pre>
</li>
<li data-start="6937" data-end="6999" class="">
<p data-start="6939" data-end="6999" class="">(Future) Add unit tests under <code data-start="6969" data-end="6977">/tests</code> and run with <code data-start="6991" data-end="6999">pytest</code></p>
</li>
</ul>
<hr data-start="7001" data-end="7004" class="">
<h2 data-start="7006" data-end="7022" class="">🚢 Deployment</h2>
<ol data-start="7024" data-end="7273">
<li data-start="7024" data-end="7177" class="">
<p data-start="7027" data-end="7039" class=""><strong data-start="7027" data-end="7037">Heroku</strong></p>
<pre class="overflow-visible!" data-start="7043" data-end="7177"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>heroku create rasaalaya-app
git push heroku main
heroku config:</span><span><span class="hljs-built_in">set</span></span><span> FLASK_APP=app.py
heroku ps:scale web=1
</span></span></code></div></div></pre>
</li>
<li data-start="7178" data-end="7217" class="">
<p data-start="7181" data-end="7217" class=""><strong data-start="7181" data-end="7191">Docker</strong> (add your <code data-start="7202" data-end="7214">Dockerfile</code>)</p>
</li>
<li data-start="7218" data-end="7273" class="">
<p data-start="7221" data-end="7273" class=""><strong data-start="7221" data-end="7230">Other</strong>: AWS Elastic Beanstalk, DigitalOcean, etc.</p>
</li>
</ol>
<hr data-start="7275" data-end="7278" class="">
<h2 data-start="7280" data-end="7298" class="">🤝 Contributing</h2>
<ol data-start="7300" data-end="7504">
<li data-start="7300" data-end="7344" class="">
<p data-start="7303" data-end="7344" class="">Fork the repo &amp; create a feature branch</p>
</li>
<li data-start="7345" data-end="7378" class="">
<p data-start="7348" data-end="7378" class="">Commit clear, atomic changes</p>
</li>
<li data-start="7379" data-end="7423" class="">
<p data-start="7382" data-end="7423" class="">Push to your fork &amp; open a Pull Request</p>
</li>
<li data-start="7424" data-end="7504" class="">
<p data-start="7427" data-end="7504" class="">Adhere to <a data-start="7437" data-end="7486" rel="noopener" target="_new" class="" href="https://www.python.org/dev/peps/pep-0008/">PEP8</a> and project style</p>
</li>
</ol>
<hr data-start="7506" data-end="7509" class="">
<h2 data-start="7511" data-end="7524" class="">📄 License</h2>
<p data-start="7526" data-end="7600" class="">Distributed under the <strong data-start="7548" data-end="7563">MIT License</strong>. See <a data-start="7569" data-end="7587" class="" rel="noopener" href="LICENSE">LICENSE</a> for details.</p>
<hr data-start="7602" data-end="7605" class="">
<h2 data-start="7607" data-end="7628" class="">🙌 Acknowledgments</h2>
<ul data-start="7630" data-end="7747">
<li data-start="7630" data-end="7662" class="">
<p data-start="7632" data-end="7662" class="">Flask community &amp; extensions</p>
</li>
<li data-start="7663" data-end="7694" class="">
<p data-start="7665" data-end="7694" class="">Open-source image libraries</p>
</li>
<li data-start="7695" data-end="7747" class="">
<p data-start="7697" data-end="7747" class="">Inspiration from leading food-delivery platforms</p>
</li>
</ul>
<!--EndFragment-->
