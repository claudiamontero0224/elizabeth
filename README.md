
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Elizabeth's Home Daycare | Central Falls, RI | License #54003</title>
    <style>
        :root {
            --primary-blue: #002868;
            --bright-red: #bf0a30;
            --pure-white: #ffffff;
            --light-gray: #f4f4f4;
        }

        body { font-family: 'Helvetica Neue', Arial, sans-serif; margin: 0; line-height: 1.6; color: #333; background-color: var(--pure-white); scroll-behavior: smooth; }

        /* Navigation */
        nav { background: var(--primary-blue); padding: 1rem 5%; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 10px rgba(0,0,0,0.2); position: sticky; top: 0; z-index: 1000; }
        .logo { font-size: 1.4rem; font-weight: bold; color: var(--pure-white); letter-spacing: 1px; }
        nav a { text-decoration: none; color: var(--pure-white); margin-left: 20px; font-weight: 500; }

        /* Hero with Backyard Image */
        .hero {
            background: linear-gradient(rgba(0, 40, 104, 0.6), rgba(0, 40, 104, 0.6)), 
                        url('https://images.unsplash.com/photo-1603123853880-a92fafb7809f?auto=format&fit=crop&q=80&w=1200');
            background-size: cover; background-position: center; height: 60vh; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; color: white; padding: 20px;
        }
        .hero h1 { font-size: 3.5rem; margin-bottom: 10px; border-bottom: 5px solid var(--bright-red); padding-bottom: 10px; text-shadow: 2px 2px 4px rgba(0,0,0,0.5); }
        .hero p { font-size: 1.4rem; text-shadow: 1px 1px 3px rgba(0,0,0,0.5); }

        /* Credentials & Hours Bar */
        .credentials-bar { background: #eef2f7; padding: 20px 0; text-align: center; border-bottom: 2px solid #ccc; }
        .badge { display: inline-block; margin: 5px 25px; font-weight: bold; color: var(--primary-blue); font-size: 1rem; }
        .hours-highlight { color: var(--bright-red); font-size: 1.1rem; }
        .star-icon { color: #f1c40f; font-size: 1.3rem; }

        /* Content */
        .container { width: 85%; max-width: 1100px; margin: 50px auto; padding: 20px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
        .card { background: var(--light-gray); padding: 30px; border-radius: 8px; text-align: center; border-bottom: 5px solid var(--primary-blue); transition: 0.3s; }
        .card:hover { transform: translateY(-5px); }
        
        .schedule-box { background: var(--primary-blue); color: white; padding: 40px; border-radius: 10px; margin-top: 40px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        .btn { background: var(--bright-red); color: white; padding: 15px 35px; border-radius: 5px; text-decoration: none; font-weight: bold; text-transform: uppercase; display: inline-block; margin-top: 20px; border: none; cursor: pointer; transition: 0.3s; }
        .btn:hover { background: #8e0824; }

        footer { text-align: center; padding: 50px; background: #111; color: white; }
        .address-text { color: var(--bright-red); font-weight: bold; }

        @media (max-width: 768px) { .hero h1 { font-size: 2.2rem; } .badge { display: block; margin: 10px 0; } }
    </style>
</head>
<body>

<nav>
    <div class="logo">ELIZABETH'S DAYCARE</div>
    <div>
        <a href="#about">About</a>
        <a href="#schedule">Hours</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<section class="hero">
    <h1>Care You Can Trust</h1>
    <p>A Safe Haven for Little Explorers in Central Falls</p>
    <a href="#contact" class="btn">Enroll Today</a>
</section>

<div class="credentials-bar">
    <div class="badge">DHS LICENSE: <span style="color: var(--bright-red);">#54003</span></div>
    <div class="badge">OPEN: <span class="hours-highlight">6:00 AM — 6:00 PM</span></div>
    <div class="badge">BRIGHTSTARS: <span class="star-icon">★</span></div>
</div>

<div class="container" id="about">
    <h2 style="text-align: center; color: var(--primary-blue); font-size: 2.5rem;">Welcome to Our Home</h2>
    <div class="grid">
        <div class="card">
            <h3>Extended Hours</h3>
            <p>We understand the needs of working parents. That's why we offer reliable care from <strong>6:00 AM to 6:00 PM</strong>, Monday through Friday.</p>
        </div>
        <div class="card" style="border-bottom-color: var(--bright-red);">
            <h3>BrightStars Rated</h3>
            <p>Our 1-Star rating reflects our commitment to RI quality standards and providing a structured, beneficial environment for your child.</p>
        </div>
        <div class="card">
            <h3>Active Play</h3>
            <p>With a safe backyard for outdoor play, we ensure children get plenty of fresh air and physical activity every day.</p>
        </div>
    </div>

    <div class="schedule-box" id="schedule">
        <h2 style="color: white; border-left: 5px solid var(--bright-red); padding-left: 15px;">Our Daily Routine</h2>
        <p><strong>06:00 AM</strong> — Early Arrival & Quiet Play</p>
        <p><strong>08:30 AM</strong> — Breakfast & Morning Greetings</p>
        <p><strong>10:00 AM</strong> — Outdoor Backyard Play / Discovery Time</p>
        <p><strong>12:00 PM</strong> — Nutritious Lunch</p>
        <p><strong>01:00 PM</strong> — Nap & Rest Period</p>
        <p><strong>03:30 PM</strong> — Afternoon Snack & Learning Centers</p>
        <p><strong>06:00 PM</strong> — Final Departures</p>
    </div>
</div>

<section style="background: #f4f4f4; padding: 50px 0;" id="contact">
    <div class="container" style="max-width: 600px;">
        <h2 style="text-align: center; color: var(--primary-blue);">Contact Elizabeth</h2>
        <p style="text-align: center;" class="address-text">578 Hunt St, Central Falls, RI 02863</p>
        <form style="display: flex; flex-direction: column; gap: 15px;">
            <input type="text" placeholder="Parent Name" required style="padding: 12px; border: 1px solid #ccc;">
            <input type="claudiamontero0224@gmail.com" placeholder="Email Address" required style="padding: 12px; border: 1px solid #ccc;">
            <input type="text" placeholder="Child's Age" style="padding: 12px; border: 1px solid #ccc;">
            <textarea placeholder="Tell us about your childcare needs..." rows="4" style="padding: 12px; border: 1px solid #ccc;"></textarea>
            <button type="submit" class="btn">Send Message</button>
        </form>
    </div>
</section>

<footer>
    <p><strong>Elizabeth's Home Daycare</strong></p>
    <p>578 Hunt St, Central Falls, RI 02863 | (401) 288-7058</p>
    <p style="font-size: 0.8rem; margin-top: 20px; color: #888;">&copy; 2026 License #54003. DHS Licensed & BrightStars Participant.</p>
</footer>

</body>
</html>
