<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TechSphere - Technology Blog</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:#0f172a;
    color:#f8fafc;
}

header{
    background:linear-gradient(135deg,#0f172a,#1e3a8a);
    padding:80px 20px;
    text-align:center;
}

header h1{
    font-size:3rem;
    margin-bottom:15px;
}

header p{
    max-width:700px;
    margin:auto;
    color:#cbd5e1;
}

nav{
    background:#111827;
    padding:15px;
    text-align:center;
    position:sticky;
    top:0;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 15px;
    font-weight:500;
}

.container{
    width:90%;
    max-width:1200px;
    margin:40px auto;
}

.section-title{
    text-align:center;
    margin-bottom:30px;
    color:#60a5fa;
}

.posts{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:25px;
}

.card{
    background:#1e293b;
    border-radius:12px;
    overflow:hidden;
    transition:0.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card-content{
    padding:20px;
}

.card-content h3{
    margin-bottom:10px;
}

.card-content p{
    color:#cbd5e1;
    margin-bottom:15px;
}

.btn{
    display:inline-block;
    padding:10px 18px;
    background:#2563eb;
    color:white;
    text-decoration:none;
    border-radius:6px;
}

.categories{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:15px;
    margin:50px 0;
}

.category{
    background:#1e40af;
    padding:12px 20px;
    border-radius:25px;
}

.newsletter{
    background:#1e293b;
    padding:40px;
    border-radius:12px;
    text-align:center;
}

.newsletter input{
    padding:12px;
    width:300px;
    max-width:90%;
    margin:10px;
    border:none;
    border-radius:5px;
}

.newsletter button{
    padding:12px 20px;
    border:none;
    background:#2563eb;
    color:white;
    cursor:pointer;
    border-radius:5px;
}

footer{
    text-align:center;
    background:#111827;
    padding:25px;
    margin-top:50px;
}

@media(max-width:768px){
    header h1{
        font-size:2rem;
    }
}
</style>
</head>

<body>

<header>
    <h1>TechSphere</h1>
    <p>
        Your daily source for technology news, AI innovations,
        programming tutorials, web development guides,
        cybersecurity tips, and software reviews.
    </p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">AI</a>
    <a href="#">Programming</a>
    <a href="#">Web Dev</a>
    <a href="#">Cybersecurity</a>
    <a href="#">Contact</a>
</nav>

<div class="container">

    <h2 class="section-title">Latest Technology Articles</h2>

    <div class="posts">

        <div class="card">
            <img src="https://picsum.photos/600/400?tech1" alt="">
            <div class="card-content">
                <h3>Top 10 AI Tools in 2026</h3>
                <p>Explore the most powerful AI tools changing productivity and software development.</p>
                <a href="#" class="btn">Read More</a>
            </div>
        </div>

        <div class="card">
            <img src="https://picsum.photos/600/400?tech2" alt="">
            <div class="card-content">
                <h3>Learn HTML & CSS From Scratch</h3>
                <p>A beginner-friendly guide to building modern websites.</p>
                <a href="#" class="btn">Read More</a>
            </div>
        </div>

        <div class="card">
            <img src="https://picsum.photos/600/400?tech3" alt="">
            <div class="card-content">
                <h3>Cybersecurity Basics</h3>
                <p>Protect your data and devices with these essential security practices.</p>
                <a href="#" class="btn">Read More</a>
            </div>
        </div>

        <div class="card">
            <img src="https://picsum.photos/600/400?tech4" alt="">
            <div class="card-content">
                <h3>JavaScript Roadmap 2026</h3>
                <p>Everything you need to learn to become a modern JavaScript developer.</p>
                <a href="#" class="btn">Read More</a>
            </div>
        </div>

        <div class="card">
            <img src="https://picsum.photos/600/400?tech5" alt="">
            <div class="card-content">
                <h3>Best Free Developer Tools</h3>
                <p>Boost your coding productivity with these essential tools.</p>
                <a href="#" class="btn">Read More</a>
            </div>
        </div>

        <div class="card">
            <img src="https://picsum.photos/600/400?tech6" alt="">
            <div class="card-content">
                <h3>The Future of Artificial Intelligence</h3>
                <p>Discover how AI is transforming industries around the world.</p>
                <a href="#" class="btn">Read More</a>
            </div>
        </div>

    </div>

    <div class="categories">
        <div class="category">Artificial Intelligence</div>
        <div class="category">Programming</div>
        <div class="category">Web Development</div>
        <div class="category">Cybersecurity</div>
        <div class="category">Software Reviews</div>
        <div class="category">Tech News</div>
    </div>

    <div class="newsletter">
        <h2>Subscribe to TechSphere</h2>
        <p>Get weekly technology updates directly in your inbox.</p>
        <input type="email" placeholder="Enter your email">
        <button>Subscribe</button>
    </div>

</div>

<footer>
    <p>© 2026 TechSphere. All Rights Reserved.</p>
</footer>

</body>
</html>
