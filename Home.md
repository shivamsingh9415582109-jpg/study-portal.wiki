<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sarkari Study Portal | Full Subject Wise</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root { --primary: #2563eb; --dark: #0f172a; --accent: #38bdf8; --bg: #f8fafc; --success: #16a34a; }
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
        body { background: var(--bg); color: var(--dark); line-height: 1.6; }
        header { background: var(--dark); color: white; padding: 15px 5%; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 1000; }
        .logo { font-size: 24px; font-weight: 700; color: var(--accent); }
        nav button { background: none; border: none; color: white; margin-left: 20px; cursor: pointer; font-size: 16px; font-weight: 500; }
        .page { display: none; padding: 40px 5%; min-height: 85vh; }
        .active-page { display: block; }
        .class-section { margin-bottom: 60px; background: white; padding: 30px; border-radius: 20px; box-shadow: 0 5px 20px rgba(0,0,0,0.05); border-top: 6px solid var(--primary); }
        .class-header { font-size: 32px; color: var(--primary); margin-bottom: 30px; text-transform: uppercase; border-bottom: 2px solid #eee; padding-bottom: 10px; }
        .subject-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; }
        .subject-card { background: #fdfdfd; padding: 15px; border-radius: 12px; border: 1px solid #e2e8f0; }
        .subject-card h3 { font-size: 18px; color: var(--dark); margin-bottom: 12px; border-left: 4px solid var(--accent); padding-left: 10px; }
        .link-group { display: flex; flex-direction: column; gap: 8px; }
        .dl-link { font-size: 13px; color: var(--primary); text-decoration: none; font-weight: 600; padding: 8px; background: #eff6ff; border-radius: 6px; border: 1px solid #dbeafe; transition: 0.2s; }
        .dl-link:hover { background: var(--primary); color: white; }
        .product-section { background: #fff; padding: 30px; border-radius: 20px; border: 3px dashed var(--accent); margin-top: 40px; }
        .product-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; }
        .product-card { border: 1px solid #eee; padding: 15px; border-radius: 15px; text-align: center; }
        .buy-btn { background: #ff9900; color: white; padding: 8px; border-radius: 5px; text-decoration: none; display: block; margin-top: 10px; font-weight: bold; }
        footer { background: var(--dark); color: #94a3b8; text-align: center; padding: 30px; margin-top: 50px; }
    </style>
</head>
<body>

<header>
    <div class="logo">STUDY HELP</div>
    <nav>
        <button onclick="changePage('home')">Home</button>
        <button onclick="changePage('study')">Study & Shop</button>
        <button onclick="changePage('feedback')">Feedback</button>
    </nav>
</header>

<main>
    <div id="home" class="page active-page">
        <div style="text-align:center; padding:100px 20px; background: linear-gradient(135deg, #1e3a8a, #2563eb); color:white; border-radius:0 0 50px 50px;">
            <h1>Sikhne Ka Digital Adda</h1>
            <p>9th se 12th tak ka har subject, har paper yahan hai.</p>
            <button onclick="changePage('study')" style="background:#38bdf8; padding:15px 30px; border:none; border-radius:50px; font-weight:bold; cursor:pointer; margin-top:20px;">Shuru Karein</button>
        </div>
    </div>

    <div id="study" class="page">
        
        <div class="class-section">
            <h2 class="class-header">Class 9th</h2>
            <div class="subject-grid">
                <div class="subject-card"><h3>Physics</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Chemistry</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Biology</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Maths</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>History</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Geography</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Civics</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Economics</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Hindi</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>English</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Computer</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a></div></div>
            </div>
        </div>

        <div class="class-section">
            <h2 class="class-header">Class 10th</h2>
            <div class="subject-grid">
                <div class="subject-card"><h3>Physics</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Chemistry</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Biology</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Maths</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>History</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Geography</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Civics</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Economics</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Hindi</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="https://drive.google.com/file/d/1PJ__LHsAAF4NbYw0OtA7sXRRf4zGLb8l/view?usp=sharing" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Computer</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a></div></div>
            </div>
        </div>

        <div class="class-section">
            <h2 class="class-header">Class 11th</h2>
            <div class="subject-grid">
                <div class="subject-card"><h3>Physics</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Organic Chemistry</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Inorganic Chemistry</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Maths</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>English</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Computer Science</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample paper</a></div></div>
            </div>
        </div>

        <div class="class-section">
            <h2 class="class-header">Class 12th</h2>
            <div class="subject-grid">
                <div class="subject-card"><h3>Physics</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Previous Year Papers</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Organic Chemistry</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Previous Year Papers</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Inorganic Chemistry</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Previous Year Papers</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Maths</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>English</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a><a href="#" class="dl-link">✅ NCERT Solution</a></div></div>
                <div class="subject-card"><h3>Computer Science</h3><div class="link-group"><a href="#" class="dl-link">📚 Notes</a><a href="#" class="dl-link">📝 Sample Paper</a></div></div>
            </div>
        </div>

        <div class="product-section">
            <h2>🛒 Student Shop (Shivam Collection)</h2>
            <div class="product-grid">
                <div class="product-card"><h4>Study Lamp</h4><span style="color:var(--success); font-weight:700;">₹499</span><a href="#" class="buy-btn">Buy Now</a></div>
                <div class="product-card"><h4>Scientific Calculator</h4><span style="color:var(--success); font-weight:700;">₹950</span><a href="#" class="buy-btn">Buy Now</a></div>
                <div class="product-card"><h4>Stationary Kit</h4><span style="color:var(--success); font-weight:700;">₹199</span><a href="#" class="buy-btn">Buy Now</a></div>
            </div>
        </div>
    </div>

    <div id="feedback" class="page">
        <div style="max-width:600px; margin:auto; background:white; padding:40px; border-radius:20px;">
            <h2>Contact & Feedback</h2>
            <form style="margin-top:20px;">
                <input type="text" placeholder="Aapka Naam" style="width:100%; padding:12px; margin-bottom:15px; border:1px solid #ddd; border-radius:8px;">
                <textarea rows="5" placeholder="Message/Sujhaav" style="width:100%; padding:12px; margin-bottom:15px; border:1px solid #ddd; border-radius:8px;"></textarea>
                <button type="submit" style="width:100%; background:var(--dark); color:white; padding:15px; border:none; border-radius:8px; font-weight:bold; cursor:pointer;">Bhejein</button>
            </form>
        </div>
    </div>
</main>

<footer>
    <p>&copy; 2026 Study Help Pro | Powered by Shivam_collection_z</p>
</footer>

<script>
    function changePage(pageId) {
        document.querySelectorAll('.page').forEach(p => p.classList.remove('active-page'));
        document.getElementById(pageId).classList.add('active-page');
        window.scrollTo(0,0);
    }
</script>
</body>
</html>
