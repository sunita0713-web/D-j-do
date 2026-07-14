<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Déjà Do | Luxury Hair & Beauty Salon</title>

<meta name="description" content="Luxury Hair & Beauty Salon - Déjà Do">

<script src="https://cdn.tailwindcss.com"></script>

<link rel="preconnect" href="https://fonts.googleapis.com">

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@500;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

html{
scroll-behavior:smooth;
}

body{
font-family:'Poppins',sans-serif;
background:#070707;
color:white;
overflow-x:hidden;
}

h1,h2,h3{
font-family:'Cormorant Garamond',serif;
}

.hero-bg{

background:
linear-gradient(rgba(0,0,0,.72),
rgba(0,0,0,.72)),
url("https://images.unsplash.com/photo-1521590832167-7bcbfaa6381f?auto=format&fit=crop&w=1800&q=80");

background-size:cover;
background-position:center;
}

.gold{
color:#d4af37;
}

.gold-bg{
background:#d4af37;
}

.glass{
background:rgba(255,255,255,.08);
backdrop-filter:blur(14px);
border:1px solid rgba(255,255,255,.1);
}

.section-padding{
padding-top:90px;
padding-bottom:90px;
}

.card:hover{

transform:translateY(-8px);

transition:.35s;
}

.gallery img{

transition:.5s;

}

.gallery img:hover{

transform:scale(1.04);

}

.fade{

animation:fade 1.2s ease;

}

@keyframes fade{

from{
opacity:0;
transform:translateY(30px);
}

to{
opacity:1;
transform:translateY(0);
}

}

</style>

</head>

<body>

<!-- NAVBAR -->

<nav class="fixed w-full z-50 bg-black/70 backdrop-blur-lg border-b border-gray-800">

<div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">

<h1 class="text-3xl font-bold gold">
Déjà Do
</h1>

<div class="hidden md:flex gap-8 text-sm">

<a href="#about" class="hover:text-yellow-400 transition">About</a>

<a href="#services" class="hover:text-yellow-400 transition">Services</a>

<a href="#gallery" class="hover:text-yellow-400 transition">Gallery</a>

<a href="#reviews" class="hover:text-yellow-400 transition">Reviews</a>

<a href="#booking" class="hover:text-yellow-400 transition">Book</a>

</div>

<a href="#booking">

<button class="gold-bg text-black font-semibold px-6 py-3 rounded-full hover:scale-105 transition">

Book Appointment

</button>

</a>

</div>

</nav>

<!-- HERO -->

<section class="hero-bg min-h-screen flex items-center">

<div class="max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-16 items-center">

<div class="fade">

<p class="uppercase tracking-[6px] text-yellow-300">

Luxury Hair & Beauty Salon

</p>

<h1 class="text-6xl md:text-8xl mt-4 leading-tight font-bold">

Experience

<span class="gold">

Beauty

</span>

Like Never Before

</h1>

<p class="mt-8 text-gray-300 text-lg leading-8">

Welcome to <strong>Déjà Do</strong>, where luxury meets creativity.
From precision haircuts and stunning colour transformations to relaxing spa rituals and flawless nail artistry, our expert team is dedicated to making every visit unforgettable.

</p>

<div class="mt-10 flex flex-wrap gap-5">

<a href="#booking">

<button class="gold-bg text-black px-8 py-4 rounded-full font-semibold hover:scale-105 transition">

Book Appointment

</button>

</a>

<a href="#services">

<button class="border border-yellow-400 px-8 py-4 rounded-full hover:bg-yellow-500 hover:text-black transition">

View Services

</button>

</a>

</div>

<div class="mt-14 grid grid-cols-3 gap-6">

<div>

<h2 class="text-4xl gold font-bold">

4.9★

</h2>

<p class="text-gray-400">

Google Rating

</p>

</div>

<div>

<h2 class="text-4xl gold font-bold">

72+

</h2>

<p class="text-gray-400">

Happy Reviews

</p>

</div>

<div>

<h2 class="text-4xl gold font-bold">

10AM–9PM

</h2>

<p class="text-gray-400">

Open Daily

</p>

</div>

</div>

</div>

<div class="fade">

<img
src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&w=900&q=80"
class="rounded-3xl shadow-2xl border border-yellow-700">

</div>

</div>

</section>

<!-- ABOUT -->

<section id="about" class="section-padding">

<div class="max-w-6xl mx-auto px-6">

<div class="text-center">

<p class="gold uppercase tracking-[5px]">

About Déjà Do

</p>

<h2 class="text-6xl mt-3">

Luxury Crafted Around You

</h2>

</div>

<div class="mt-16 grid lg:grid-cols-2 gap-16 items-center">

<div>

<img
src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?auto=format&fit=crop&w=900&q=80"
class="rounded-3xl">

</div>

<div>

<p class="text-gray-300 leading-9 text-lg">

For years, Déjà Do has been committed to delivering premium beauty experiences that combine expert craftsmanship with exceptional customer care.

Whether you're visiting for a fresh haircut, highlights, smoothening, hair spa, relaxing facial, luxurious manicure, acrylic nails, or a complete makeover, every appointment is tailored to enhance your confidence and style.

Our experienced professionals use premium products, modern techniques, and a personalised approach to ensure every guest leaves looking and feeling their absolute best.

</p>

<div class="grid grid-cols-2 gap-6 mt-12">

<div class="glass rounded-3xl p-8">

<h3 class="gold text-3xl">

Luxury

</h3>

<p class="mt-3 text-gray-300">

Premium products with expert care.

</p>

</div>

<div class="glass rounded-3xl p-8">

<h3 class="gold text-3xl">

Expert Team

</h3>

<p class="mt-3 text-gray-300">

Experienced stylists & beauty professionals.

</p>

</div>

</div>

</div>

</div>

</div>

</section>

<!-- SERVICES -->

<section id="services" class="section-padding bg-black">

<div class="max-w-7xl mx-auto px-6">

<div class="text-center">

<p class="gold uppercase tracking-[5px]">

Our Services

</p>

<h2 class="text-6xl mt-4">

Luxury Salon Menu

</h2>

<p class="mt-6 text-gray-400">

Professional services designed to help you look and feel your best.

</p>

</div>

<div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 mt-20"><!-- SERVICE CARDS -->

<div class="card glass rounded-3xl p-8">

<h3 class="text-3xl gold mb-6">
Hair Services
</h3>

<div class="space-y-4 text-gray-300">

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Haircuts</span>
<span>₹500 onwards</span>
</div>

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Hair Styling</span>
<span>₹800 onwards</span>
</div>

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Hair Spa</span>
<span>₹1,200 onwards</span>
</div>

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Smoothening</span>
<span>₹4,500 onwards</span>
</div>

<div class="flex justify-between">
<span>Touch Up</span>
<span>₹1,500 onwards</span>
</div>

</div>

</div>

<div class="card glass rounded-3xl p-8">

<h3 class="text-3xl gold mb-6">
Colour Services
</h3>

<div class="space-y-4 text-gray-300">

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Highlights</span>
<span>₹2,500 onwards</span>
</div>

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Bleach</span>
<span>₹600 onwards</span>
</div>

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Facial</span>
<span>₹900 onwards</span>
</div>

<div class="flex justify-between">
<span>Relaxation Therapy</span>
<span>₹1,200 onwards</span>
</div>

</div>

</div>

<div class="card glass rounded-3xl p-8">

<h3 class="text-3xl gold mb-6">
Beauty & Nails
</h3>

<div class="space-y-4 text-gray-300">

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Waxing</span>
<span>₹450 onwards</span>
</div>

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Chocolate Waxing</span>
<span>₹650 onwards</span>
</div>

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Peel Wax</span>
<span>₹700 onwards</span>
</div>

<div class="flex justify-between border-b border-gray-700 pb-2">
<span>Manicure & Pedicure</span>
<span>₹1,000 onwards</span>
</div>

<div class="flex justify-between">
<span>Acrylic Nails</span>
<span>₹2,000 onwards</span>
</div>

</div>

</div>

</div>

</div>

</section>

<!-- GALLERY -->

<section id="gallery" class="section-padding">

<div class="max-w-7xl mx-auto px-6">

<div class="text-center">

<p class="gold uppercase tracking-[5px]">

Gallery

</p>

<h2 class="text-6xl mt-3">

Our Recent Transformations

</h2>

<p class="text-gray-400 mt-5">

Every style is crafted with precision, creativity, and care.

</p>

</div>

<div class="gallery grid md:grid-cols-2 lg:grid-cols-4 gap-6 mt-20">

<img src="images/mens-fade.jpg"
class="rounded-3xl shadow-xl h-96 w-full object-cover">

<img src="images/mens-side.jpg"
class="rounded-3xl shadow-xl h-96 w-full object-cover">

<img src="images/highlights.jpg"
class="rounded-3xl shadow-xl h-96 w-full object-cover">

<img src="images/curls.jpg"
class="rounded-3xl shadow-xl h-96 w-full object-cover">

<img
src="https://images.unsplash.com/photo-1521590832167-7bcbfaa6381f?auto=format&fit=crop&w=900&q=80"
class="rounded-3xl shadow-xl h-96 w-full object-cover">

<img
src="https://images.unsplash.com/photo-1562322140-8baeececf3df?auto=format&fit=crop&w=900&q=80"
class="rounded-3xl shadow-xl h-96 w-full object-cover">

<img
src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?auto=format&fit=crop&w=900&q=80"
class="rounded-3xl shadow-xl h-96 w-full object-cover">

<img
src="https://images.unsplash.com/photo-1487412720507-e7ab37603c6f?auto=format&fit=crop&w=900&q=80"
class="rounded-3xl shadow-xl h-96 w-full object-cover">

</div>

<div class="mt-8 text-center text-gray-400">

Replace the first four image paths with your uploaded salon photos:
<br><br>

<b>mens-fade.jpg</b><br>
<b>mens-side.jpg</b><br>
<b>highlights.jpg</b><br>
<b>curls.jpg</b>

</div>

</div>

</section>

<!-- REVIEWS -->

<section id="reviews" class="section-padding bg-black">

<div class="max-w-7xl mx-auto px-6">

<div class="text-center">

<p class="gold uppercase tracking-[5px]">

Client Reviews

</p>

<h2 class="text-6xl mt-4">

Loved By Our Clients

</h2>

<p class="text-gray-400 mt-5">

★★★★★ 4.9 Rating (72 Google Reviews)

</p>

</div>

<div class="grid lg:grid-cols-3 gap-8 mt-20">

<div class="glass rounded-3xl p-8">

<div class="text-yellow-400 text-xl">
★★★★★
</div>

<p class="mt-6 text-gray-300 leading-8">

"The salon exceeded all expectations. The hair colouring looked absolutely stunning, the relaxing head massage was wonderful, and the manicure and pedicure were among the best experiences I've ever had. Highly recommended."

</p>

<p class="gold mt-8">

— Happy Client

</p>

</div>

<div class="glass rounded-3xl p-8">

<div class="text-yellow-400 text-xl">
★★★★★
</div>

<p class="mt-6 text-gray-300 leading-8">

"My stylist understood exactly what I wanted and delivered a perfect result. The team was welcoming, professional, and incredibly attentive. Even the little touches made the experience feel luxurious."

</p>

<p class="gold mt-8">

— Verified Guest

</p>

</div>

<div class="glass rounded-3xl p-8">

<div class="text-yellow-400 text-xl">
★★★★★
</div>

<p class="mt-6 text-gray-300 leading-8">

"A fantastic blow dry, beautiful acrylic nails, and one of the most relaxing salon visits I've had. The staff were gentle, detail-oriented, and made me feel completely comfortable throughout."

</p>

<p class="gold mt-8">

— Satisfied Customer

</p>

</div>

</div><!-- GOOGLE REVIEWS EMBED -->

<div class="mt-20">

<div class="glass rounded-3xl p-10 text-center">

<h3 class="text-4xl gold mb-6">

Google Reviews

</h3>

<p class="text-gray-300 mb-8">

Paste your Google Review Widget embed code inside the box below.

</p>

<div class="bg-black border-2 border-dashed border-yellow-500 rounded-2xl p-12">

<!-- PASTE GOOGLE REVIEW WIDGET HERE -->

<p class="text-gray-500">

Google Reviews Widget Placeholder

</p>

</div>

</div>

</div>

</div>

</section>

<!-- BOOKING -->

<section id="booking" class="section-padding">

<div class="max-w-5xl mx-auto px-6">

<div class="text-center">

<p class="gold uppercase tracking-[5px]">

Book Appointment

</p>

<h2 class="text-6xl mt-4">

Reserve Your Visit

</h2>

<p class="text-gray-400 mt-5">

Open Daily • 10:00 AM – 9:00 PM

</p>

</div>

<form
id="bookingForm"
class="glass rounded-3xl p-10 mt-16 space-y-8">

<div>

<label class="block mb-2">

Customer Name

</label>

<input
required
id="name"
type="text"
placeholder="Enter your full name"
class="w-full bg-black rounded-xl p-4 border border-gray-700">

</div>

<div>

<label class="block mb-2">

Select Service

</label>

<select
required
id="service"
class="w-full bg-black rounded-xl p-4 border border-gray-700">

<option>Haircut</option>

<option>Hair Styling</option>

<option>Touch Up</option>

<option>Highlights</option>

<option>Hair Spa</option>

<option>Facial</option>

<option>Waxing</option>

<option>Chocolate Waxing</option>

<option>Bleach</option>

<option>Peel Wax</option>

<option>Relaxation</option>

<option>Manicure & Pedicure</option>

<option>Smoothening</option>

<option>Nail Bar</option>

<option>Acrylic Nails</option>

</select>

</div>

<div class="grid md:grid-cols-2 gap-6">

<div>

<label class="block mb-2">

Preferred Date

</label>

<input
required
id="date"
type="date"
class="w-full bg-black rounded-xl p-4 border border-gray-700">

</div>

<div>

<label class="block mb-2">

Preferred Time

</label>

<input
required
id="time"
type="time"
class="w-full bg-black rounded-xl p-4 border border-gray-700">

</div>

</div>

<div>

<label class="block mb-2">

Special Requests / Notes

</label>

<textarea

id="notes"

rows="6"

placeholder="Tell us anything you'd like us to know..."

class="w-full bg-black rounded-xl p-4 border border-gray-700">

</textarea>

</div>

<button

class="gold-bg w-full text-black font-bold py-5 rounded-full text-lg hover:scale-105 transition">

Book via WhatsApp

</button>

</form>

</div>

</section>

<!-- CONTACT -->

<section class="bg-black py-20">

<div class="max-w-6xl mx-auto px-6 grid md:grid-cols-3 gap-8">

<div class="glass rounded-3xl p-8">

<h3 class="gold text-3xl mb-4">

Opening Hours

</h3>

<p>

Monday – Sunday

</p>

<p class="mt-2">

10:00 AM – 9:00 PM

</p>

</div>

<div class="glass rounded-3xl p-8">

<h3 class="gold text-3xl mb-4">

Bookings

</h3>

<p>

Phone & WhatsApp

</p>

<p class="mt-2 text-yellow-400">

9820888113

</p>

</div>

<div class="glass rounded-3xl p-8">

<h3 class="gold text-3xl mb-4">

Location

</h3>

<p>

Déjà Do Hair & Beauty Salon

</p>

<p class="mt-2">

Mumbai, India

</p>

</div>

</div>

</section>
<!-- FOOTER -->

<footer class="bg-[#050505] border-t border-gray-800">

<div class="max-w-7xl mx-auto px-6 py-16">

<div class="grid md:grid-cols-3 gap-12">

<div>

<h2 class="text-4xl gold mb-5">

Déjà Do

</h2>

<p class="text-gray-400 leading-8">

Luxury Hair & Beauty Salon dedicated to creating beautiful transformations through premium hair, beauty and nail services.

Experience expert care, exceptional service and complete relaxation every time you visit.

</p>

</div>

<div>

<h3 class="text-2xl gold mb-5">

Quick Links

</h3>

<div class="space-y-3">

<a href="#about" class="block hover:text-yellow-400">About Us</a>

<a href="#services" class="block hover:text-yellow-400">Services</a>

<a href="#gallery" class="block hover:text-yellow-400">Gallery</a>

<a href="#reviews" class="block hover:text-yellow-400">Reviews</a>

<a href="#booking" class="block hover:text-yellow-400">Book Appointment</a>

</div>

</div>

<div>

<h3 class="text-2xl gold mb-5">

Contact

</h3>

<p class="mb-3">

📞 9820888113

</p>

<p class="mb-3">

🕙 Open Daily

</p>

<p>

10:00 AM – 9:00 PM

</p>

</div>

</div>

<div class="border-t border-gray-800 mt-12 pt-8 text-center text-gray-500">

© 2026 Déjà Do Hair & Beauty Salon • All Rights Reserved

</div>

</div>

</footer>

<!-- FLOATING WHATSAPP -->

<a

href="https://wa.me/919820888113"

target="_blank"

class="fixed bottom-6 right-6 bg-green-500 w-16 h-16 rounded-full flex items-center justify-center shadow-2xl hover:scale-110 transition text-3xl z-50">

💬

</a>

<!-- SCROLL TO TOP -->

<button

id="topBtn"

class="fixed bottom-28 right-6 hidden gold-bg text-black w-14 h-14 rounded-full text-2xl shadow-xl">

↑

</button>

<script>

const topBtn=document.getElementById("topBtn");

window.onscroll=function(){

if(document.documentElement.scrollTop>300){

topBtn.style.display="flex";

topBtn.style.alignItems="center";

topBtn.style.justifyContent="center";

}else{

topBtn.style.display="none";

}

};

topBtn.onclick=function(){

window.scrollTo({

top:0,

behavior:"smooth"

});

};

document.getElementById("bookingForm").addEventListener("submit",function(e){

e.preventDefault();

const name=document.getElementById("name").value;

const service=document.getElementById("service").value;

const date=document.getElementById("date").value;

const time=document.getElementById("time").value;

const notes=document.getElementById("notes").value;

/*

Owner WhatsApp Number

Replace below if needed

919820888113

*/

const message=`✨ *NEW APPOINTMENT REQUEST* ✨

👤 Name:
${name}

💇 Service:
${service}

📅 Date:
${date}

🕒 Time:
${time}

📝 Special Requests:
${notes}

Thank you.`;

window.open(

"https://wa.me/919820888113?text="+encodeURIComponent(message),

"_blank"

);

});

</script>
<!-- ================= PREMIUM EXPERIENCE SECTION ================= -->

<section class="section-padding bg-gradient-to-b from-black via-[#111] to-black">

<div class="max-w-7xl mx-auto px-6">

<div class="text-center mb-16">

<p class="uppercase tracking-[6px] gold">
Luxury Experience
</p>

<h2 class="text-6xl mt-4">
Why Clients Choose Déjà Do
</h2>

<p class="text-gray-400 mt-5 max-w-3xl mx-auto">
Every appointment is more than just a salon visit. We combine premium products, experienced professionals and exceptional customer care to create a luxurious beauty experience.
</p>

</div>

<div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">

<div class="glass rounded-3xl p-8 text-center">

<div class="text-6xl mb-5">
💇🏻‍♀️
</div>

<h3 class="text-2xl gold mb-3">
Expert Stylists
</h3>

<p class="text-gray-400">
Professionally trained experts delivering precision haircuts, colouring and styling.
</p>

</div>

<div class="glass rounded-3xl p-8 text-center">

<div class="text-6xl mb-5">
✨
</div>

<h3 class="text-2xl gold mb-3">
Premium Products
</h3>

<p class="text-gray-400">
Only trusted professional salon brands are used for every service.
</p>

</div>

<div class="glass rounded-3xl p-8 text-center">

<div class="text-6xl mb-5">
💆🏻
</div>

<h3 class="text-2xl gold mb-3">
Relaxing Experience
</h3>

<p class="text-gray-400">
Enjoy calming head massages, soothing treatments and complete pampering.
</p>

</div>

<div class="glass rounded-3xl p-8 text-center">

<div class="text-6xl mb-5">
⭐
</div>

<h3 class="text-2xl gold mb-3">
4.9 Google Rating
</h3>

<p class="text-gray-400">
Trusted by hundreds of happy clients who return again and again.
</p>

</div>

</div>

</div>

</section>

<!-- ================= COUNTERS ================= -->

<section class="py-20 bg-black">

<div class="max-w-6xl mx-auto px-6">

<div class="grid md:grid-cols-4 gap-8 text-center">

<div>

<h2 class="text-6xl gold counter" data-target="72">
0
</h2>

<p class="text-gray-400 mt-3">
Google Reviews
</p>

</div>

<div>

<h2 class="text-6xl gold counter" data-target="36">
0
</h2>

<p class="text-gray-400 mt-3">
Years of Experience
</p>

</div>

<div>

<h2 class="text-6xl gold counter" data-target="5000">
0
</h2>

<p class="text-gray-400 mt-3">
Happy Clients
</p>

</div>

<div>

<h2 class="text-6xl gold counter" data-target="15">
0
</h2>

<p class="text-gray-400 mt-3">
Luxury Services
</p>

</div>

</div>

</div>

</section>

<!-- ================= FAQ ================= -->

<section class="section-padding">

<div class="max-w-5xl mx-auto px-6">

<div class="text-center">

<p class="gold uppercase tracking-[5px]">
FAQ
</p>

<h2 class="text-6xl mt-4">
Frequently Asked Questions
</h2>

</div>

<div class="mt-16 space-y-6">

<details class="glass rounded-2xl p-6">

<summary class="cursor-pointer text-xl font-semibold">
Do I need an appointment?
</summary>

<p class="text-gray-400 mt-4">
Appointments are recommended to ensure your preferred stylist and time slot are available. Walk-ins are welcome subject to availability.
</p>

</details>

<details class="glass rounded-2xl p-6">

<summary class="cursor-pointer text-xl font-semibold">
What are your opening hours?
</summary>

<p class="text-gray-400 mt-4">
We are open every day from 10:00 AM until 9:00 PM.
</p>

</details>

<details class="glass rounded-2xl p-6">

<summary class="cursor-pointer text-xl font-semibold">
Can I book through WhatsApp?
</summary>

<p class="text-gray-400 mt-4">
Yes. Simply fill in the booking form and we'll automatically prepare a WhatsApp booking request.
</p>

</details>

<details class="glass rounded-2xl p-6">

<summary class="cursor-pointer text-xl font-semibold">
Do you offer nail services?
</summary>

<p class="text-gray-400 mt-4">
Yes. We offer Nail Bar services, Acrylic Nails, Manicure and Pedicure.
</p>

</details>

</div>

</div>

</section>

<script>

/* Animated Counters */

const counters=document.querySelectorAll(".counter");

const observer=new IntersectionObserver(entries=>{

entries.forEach(entry=>{

if(entry.isIntersecting){

const counter=entry.target;

const target=+counter.dataset.target;

let count=0;

const speed=target/120;

const update=()=>{

count+=speed;

if(count<target){

counter.innerText=Math.floor(count);

requestAnimationFrame(update);

}else{

counter.innerText=target+"+";

}

};

update();

observer.unobserve(counter);

}

});

});

counters.forEach(c=>observer.observe(c));

</script>
<!-- ================= FEATURED OFFERS ================= -->

<section class="section-padding bg-[#0b0b0b]">

<div class="max-w-7xl mx-auto px-6">

<div class="text-center mb-16">

<p class="uppercase tracking-[6px] gold">
Special Offers
</p>

<h2 class="text-6xl mt-4">
Luxury Packages
</h2>

<p class="text-gray-400 mt-6">
Treat yourself to our premium beauty experiences.
</p>

</div>

<div class="grid lg:grid-cols-3 gap-8">

<div class="glass rounded-3xl p-10 border border-yellow-700">

<h3 class="text-3xl gold mb-5">
Hair Makeover
</h3>

<ul class="space-y-4 text-gray-300">

<li>✔ Haircut</li>
<li>✔ Hair Spa</li>
<li>✔ Blow Dry</li>
<li>✔ Styling Consultation</li>

</ul>

<a href="#booking">

<button class="gold-bg mt-10 text-black px-8 py-4 rounded-full w-full font-semibold">
Book Now
</button>

</a>

</div>

<div class="rounded-3xl p-10 bg-yellow-500 text-black scale-105 shadow-2xl">

<p class="uppercase font-bold">
Most Popular
</p>

<h3 class="text-4xl mt-4 font-bold">
Luxury Glow
</h3>

<ul class="space-y-4 mt-8">

<li>✔ Facial</li>
<li>✔ Hair Spa</li>
<li>✔ Manicure</li>
<li>✔ Pedicure</li>
<li>✔ Relaxation</li>

</ul>

<a href="#booking">

<button class="bg-black text-white mt-10 px-8 py-4 rounded-full w-full">
Reserve Package
</button>

</a>

</div>

<div class="glass rounded-3xl p-10 border border-yellow-700">

<h3 class="text-3xl gold mb-5">
Bridal Consultation
</h3>

<ul class="space-y-4 text-gray-300">

<li>✔ Hair Styling</li>
<li>✔ Trial Consultation</li>
<li>✔ Skin Care Advice</li>
<li>✔ Nail Consultation</li>

</ul>

<a href="#booking">

<button class="gold-bg mt-10 text-black px-8 py-4 rounded-full w-full font-semibold">
Book Consultation
</button>

</a>

</div>

</div>

</div>

</section>

<!-- ================= NEWSLETTER ================= -->

<section class="py-20 bg-black">

<div class="max-w-4xl mx-auto px-6">

<div class="glass rounded-3xl p-12 text-center">

<h2 class="text-5xl">
Stay Beautiful
</h2>

<p class="text-gray-400 mt-6">
Receive updates on seasonal offers, beauty tips and new services.
</p>

<div class="flex flex-col md:flex-row gap-4 mt-10">

<input
type="email"
placeholder="Enter your email"
class="flex-1 rounded-full bg-[#111] border border-gray-700 px-6 py-4">

<button
class="gold-bg text-black px-10 py-4 rounded-full font-semibold hover:scale-105 transition">

Subscribe

</button>

</div>

</div>

</div>

</section>

<!-- ================= INSTAGRAM SECTION ================= -->

<section class="section-padding">

<div class="max-w-7xl mx-auto px-6 text-center">

<p class="gold uppercase tracking-[6px]">
Instagram
</p>

<h2 class="text-6xl mt-4">
Follow Our Journey
</h2>

<p class="text-gray-400 mt-5">
Share your new look and tag Déjà Do.
</p>

<div class="grid md:grid-cols-3 gap-8 mt-16">

<div class="glass rounded-3xl p-16">
📸 Instagram Post
</div>

<div class="glass rounded-3xl p-16">
📸 Instagram Reel
</div>

<div class="glass rounded-3xl p-16">
📸 Client Transformation
</div>

</div>

</div>

</section><!-- ================= TEAM SECTION ================= -->

<section class="section-padding bg-[#080808]">

<div class="max-w-7xl mx-auto px-6">

<div class="text-center mb-16">

<p class="uppercase tracking-[6px] gold">
Meet Our Experts
</p>

<h2 class="text-6xl mt-4">
Beauty Professionals
</h2>

<p class="text-gray-400 mt-6 max-w-3xl mx-auto">
Our experienced team is passionate about creating beautiful transformations while ensuring every guest enjoys a relaxing luxury salon experience.
</p>

</div>

<div class="grid md:grid-cols-3 gap-8">

<div class="glass rounded-3xl overflow-hidden text-center">

<img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?auto=format&fit=crop&w=800&q=80"
class="w-full h-80 object-cover">

<div class="p-8">

<h3 class="text-3xl gold">
Senior Hair Stylist
</h3>

<p class="text-gray-400 mt-3">
Haircuts • Hair Colour • Highlights • Styling
</p>

</div>

</div>

<div class="glass rounded-3xl overflow-hidden text-center">

<img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=800&q=80"
class="w-full h-80 object-cover">

<div class="p-8">

<h3 class="text-3xl gold">
Beauty Specialist
</h3>

<p class="text-gray-400 mt-3">
Facials • Waxing • Relaxation • Skin Care
</p>

</div>

</div>

<div class="glass rounded-3xl overflow-hidden text-center">

<img src="https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=crop&w=800&q=80"
class="w-full h-80 object-cover">

<div class="p-8">

<h3 class="text-3xl gold">
Nail Artist
</h3>

<p class="text-gray-400 mt-3">
Nail Bar • Acrylic Nails • Manicure • Pedicure
</p>

</div>

</div>

</div>

</div>

</section>

<!-- ================= CALL TO ACTION ================= -->

<section class="py-24 bg-gradient-to-r from-yellow-600 via-yellow-500 to-yellow-600 text-black">

<div class="max-w-5xl mx-auto px-6 text-center">

<h2 class="text-6xl font-bold">

Ready For Your Next Makeover?

</h2>

<p class="text-xl mt-8">

Book your appointment today and let our experts help you look and feel your absolute best.

</p>

<div class="flex flex-wrap justify-center gap-6 mt-12">

<a href="#booking">

<button class="bg-black text-white px-10 py-5 rounded-full hover:scale-105 transition font-semibold">

Book Appointment

</button>

</a>

<a href="tel:+919820888113">

<button class="border-2 border-black px-10 py-5 rounded-full hover:bg-black hover:text-white transition font-semibold">

Call Now

</button>

</a>

</div>

</div>

</section>

<!-- ================= GOOGLE MAP ================= -->

<section class="section-padding bg-black">

<div class="max-w-6xl mx-auto px-6">

<div class="text-center mb-12">

<p class="gold uppercase tracking-[6px]">

Visit Us

</p>

<h2 class="text-6xl mt-4">

Find Déjà Do

</h2>

<p class="text-gray-400 mt-6">

Replace the map below with your Google Maps embed code.

</p>

</div>

<div class="glass rounded-3xl overflow-hidden h-[450px] flex items-center justify-center">

<!-- Replace with your Google Maps Embed -->

<p class="text-2xl text-gray-500">

📍 Google Maps Embed Goes Here

</p>

</div>

</div>

</section>

<script>

/* Fade-in Animation */

const revealElements = document.querySelectorAll("section,.card,.glass");

const revealObserver = new IntersectionObserver((entries)=>{

entries.forEach(entry=>{

if(entry.isIntersecting){

entry.target.classList.add("fade");

}

});

},{threshold:0.15});

revealElements.forEach(el=>revealObserver.observe(el));

</script>
<!-- ================= LUXURY PRELOADER ================= -->

<div id="loader"
class="fixed inset-0 bg-black z-[9999] flex flex-col items-center justify-center">

<div class="w-24 h-24 border-4 border-yellow-500 border-t-transparent rounded-full animate-spin"></div>

<h2 class="text-4xl gold mt-8">
Déjà Do
</h2>

<p class="text-gray-400 mt-2">
Preparing Your Luxury Experience...
</p>

</div>

<!-- ================= MOBILE MENU BUTTON ================= -->

<button
id="menuBtn"
class="fixed top-5 right-5 md:hidden z-50 bg-yellow-500 text-black p-3 rounded-xl">

☰

</button>

<div
id="mobileMenu"
class="fixed top-0 right-[-100%] w-72 h-screen bg-black border-l border-gray-800 transition-all duration-500 z-40">

<div class="p-8 space-y-8 mt-20">

<a href="#about" class="block text-xl">About</a>

<a href="#services" class="block text-xl">Services</a>

<a href="#gallery" class="block text-xl">Gallery</a>

<a href="#reviews" class="block text-xl">Reviews</a>

<a href="#booking" class="block text-xl">Book Appointment</a>

</div>

</div>

<!-- ================= BOOKING SUCCESS POPUP ================= -->

<div
id="successPopup"
class="fixed inset-0 hidden bg-black/70 z-[9998] flex items-center justify-center">

<div class="glass rounded-3xl p-12 text-center max-w-md">

<div class="text-6xl mb-6">
🎉
</div>

<h2 class="text-4xl gold">
Thank You!
</h2>

<p class="text-gray-300 mt-6 leading-8">

Your booking request is ready to be sent through WhatsApp.

</p>

<button

onclick="closePopup()"

class="gold-bg mt-10 px-8 py-4 rounded-full text-black font-semibold">

Continue

</button>

</div>

</div>

<!-- ================= LIGHTBOX ================= -->

<div
id="lightbox"
class="fixed inset-0 hidden bg-black/90 z-[9999] items-center justify-center p-8">

<img
id="lightboxImg"
class="max-h-[90vh] rounded-3xl shadow-2xl">

</div>

<script>

/* PRELOADER */

window.addEventListener("load",()=>{

setTimeout(()=>{

document.getElementById("loader").style.opacity="0";

setTimeout(()=>{

document.getElementById("loader").style.display="none";

},600);

},1200);

});

/* MOBILE MENU */

const menuBtn=document.getElementById("menuBtn");

const mobile=document.getElementById("mobileMenu");

let open=false;

menuBtn.onclick=function(){

if(!open){

mobile.style.right="0";

menuBtn.innerHTML="✕";

}else{

mobile.style.right="-100%";

menuBtn.innerHTML="☰";

}

open=!open;

};

/* SUCCESS POPUP */

const booking=document.getElementById("bookingForm");

booking.addEventListener("submit",function(){

setTimeout(()=>{

document.getElementById("successPopup").style.display="flex";

},500);

});

function closePopup(){

document.getElementById("successPopup").style.display="none";

}

/* LIGHTBOX */

const galleryImages=document.querySelectorAll(".gallery img");

const lightbox=document.getElementById("lightbox");

const lightboxImg=document.getElementById("lightboxImg");

galleryImages.forEach(img=>{

img.style.cursor="pointer";

img.onclick=function(){

lightbox.style.display="flex";

lightboxImg.src=this.src;

};

});

lightbox.onclick=function(){

lightbox.style.display="none";

};

/* CURRENT YEAR */

const year=document.getElementById("year");

if(year){

year.textContent=new Date().getFullYear();

}

</script>
<!-- ================= STICKY BOOK NOW BAR (MOBILE) ================= -->

<div class="fixed bottom-0 left-0 right-0 md:hidden bg-black/95 backdrop-blur-lg border-t border-yellow-600 z-40">

<div class="flex">

<a href="#booking"
class="w-1/2 bg-yellow-500 text-center py-4 font-bold text-black">

Book Appointment

</a>

<a href="https://wa.me/919820888113"
target="_blank"
class="w-1/2 bg-green-600 text-center py-4 font-bold">

WhatsApp

</a>

</div>

</div>

<!-- ================= BACKGROUND MUSIC (OPTIONAL) ================= -->

<!--
<audio autoplay loop>
<source src="music/lounge.mp3" type="audio/mpeg">
</audio>
-->

<!-- ================= ANNOUNCEMENT BAR ================= -->

<div id="offerBar"
class="bg-yellow-500 text-black text-center py-3 font-semibold">

🎉 Welcome to Déjà Do • Luxury Hair & Beauty Salon • Walk-ins Welcome • Open Daily 10AM–9PM

</div>

<!-- ================= LIVE CLOCK ================= -->

<div class="fixed left-6 bottom-6 hidden lg:block glass rounded-full px-5 py-3 z-40">

<span id="clock"></span>

</div>

<script>

/* LIVE CLOCK */

function updateClock(){

const now=new Date();

document.getElementById("clock").innerHTML=

now.toLocaleTimeString([],{

hour:"2-digit",

minute:"2-digit"

});

}

setInterval(updateClock,1000);

updateClock();

/* NAVBAR SHADOW */

window.addEventListener("scroll",()=>{

const nav=document.querySelector("nav");

if(window.scrollY>50){

nav.classList.add("shadow-2xl");

}else{

nav.classList.remove("shadow-2xl");

}

});

/* BUTTON RIPPLE EFFECT */

document.querySelectorAll("button").forEach(btn=>{

btn.addEventListener("click",function(e){

const circle=document.createElement("span");

const d=Math.max(btn.clientWidth,btn.clientHeight);

circle.style.width=d+"px";

circle.style.height=d+"px";

circle.style.left=e.offsetX-d/2+"px";

circle.style.top=e.offsetY-d/2+"px";

circle.style.position="absolute";

circle.style.background="rgba(255,255,255,.4)";

circle.style.borderRadius="50%";

circle.style.transform="scale(0)";

circle.style.animation="ripple .6s linear";

btn.appendChild(circle);

setTimeout(()=>circle.remove(),600);

});

});

</script>

<style>

button{

position:relative;

overflow:hidden;

}

@keyframes ripple{

to{

transform:scale(4);

opacity:0;

}

}

</style>
<!-- ================= CURSOR GLOW ================= -->

<div id="cursorGlow"></div>

<style>

#cursorGlow{
position:fixed;
width:28px;
height:28px;
border-radius:50%;
background:#d4af37;
pointer-events:none;
opacity:.35;
filter:blur(12px);
z-index:99999;
transition:transform .08s linear;
}

.hero-title{
background:linear-gradient(90deg,#fff,#d4af37,#fff);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
background-size:300%;
animation:shine 8s linear infinite;
}

@keyframes shine{

0%{
background-position:0%;
}

100%{
background-position:300%;
}

}

.service-card{

transition:.4s;

}

.service-card:hover{

box-shadow:0 0 35px rgba(212,175,55,.35);

border-color:#d4af37;

transform:translateY(-10px);

}

.review-card:hover{

transform:scale(1.03);

transition:.35s;

}

::-webkit-scrollbar{

width:10px;

}

::-webkit-scrollbar-track{

background:#111;

}

::-webkit-scrollbar-thumb{

background:#d4af37;

border-radius:30px;

}

.selection{

background:#d4af37;

color:black;

}

::selection{

background:#d4af37;

color:black;

}

</style>

<script>

/* CURSOR GLOW */

const glow=document.getElementById("cursorGlow");

document.addEventListener("mousemove",(e)=>{

glow.style.left=e.clientX-14+"px";

glow.style.top=e.clientY-14+"px";

});

/* SMOOTH REVEAL */

const reveal=document.querySelectorAll("section");

const io=new IntersectionObserver((entries)=>{

entries.forEach(entry=>{

if(entry.isIntersecting){

entry.target.animate([

{

opacity:0,

transform:"translateY(60px)"

},

{

opacity:1,

transform:"translateY(0)"

}

],{

duration:900,

fill:"forwards"

});

}

});

});

reveal.forEach(sec=>io.observe(sec));

/* CURRENT DATE */

const today=new Date().toISOString().split("T")[0];

const dateInput=document.getElementById("date");

if(dateInput){

dateInput.min=today;

}

</script>

<!-- ================= END OF WEBSITE ================= -->
</body>

</html>
