# Restaurant-THEME-






<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Discover India • Tourist Guide</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: 'Georgia', serif;
            background-color: #fdfaf0;
            color: #2c2c2c;
            line-height: 1.6;
        }
        
        header {
            background: linear-gradient(135deg, #1e3a5f, #3b7a9e);
            color: white;
            padding: 90px 20px 60px;
            text-align: center;
            position: relative;
        }
        header::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 80px;
            background: linear-gradient(transparent, #fdfaf0);
        }
        
        h1 { font-size: 3.2rem; margin-bottom: 10px; letter-spacing: 2px; }
        .tagline { font-size: 1.4rem; font-style: italic; opacity: 0.95; }
        
        nav {
            background: #fff;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 10;
        }
        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: center;
            gap: 40px;
            flex-wrap: wrap;
        }
        .nav-container a {
            color: #1e3a5f;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1rem;
            padding: 8px 20px;
        }
        .nav-container a:hover {
            color: #e07a5f;
            background: #fff3e0;
            border-radius: 30px;
        }
        
        .container {
            max-width: 1200px;
            margin: 40px auto;
            padding: 0 20px;
        }
        
        .hero {
            background: url('https://images.unsplash.com/photo-1540979388789-6cee28a1cdc9') center/cover no-repeat;
            height: 420px;
            border-radius: 20px;
            display: flex;
            align-items: flex-end;
            color: white;
            padding: 40px;
            margin-bottom: 50px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        .hero-content {
            background: rgba(0,0,0,0.4);
            padding: 20px 30px;
            border-radius: 12px;
            max-width: 500px;
        }
        
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }
        
        .card {
            background: white;
            border-radius: 18px;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(0,0,0,0.08);
            transition: transform 0.3s;
            cursor: pointer;
        }
        .card:hover { transform: translateY(-10px); }
        .card img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }
        .card-body {
            padding: 20px;
        }
        .card h3 { color: #1e3a5f; margin-bottom: 8px; }
        .price { color: #e07a5f; font-size: 1.5rem; font-weight: bold; margin: 12px 0; }
        
        .info-section {
            background: #fff9f0;
            padding: 40px;
            border-radius: 20px;
            margin: 50px 0;
            text-align: center;
        }
        
        /* Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.75);
            z-index: 1000;
            align-items: center;
            justify-content: center;
        }
        .modal-content {
            background: white;
            max-width: 720px;
            width: 95%;
            border-radius: 20px;
            max-height: 90vh;
            overflow-y: auto;
        }
        .modal-header {
            background: #1e3a5f;
            color: white;
            padding: 20px;
            position: relative;
        }
        .close {
            position: absolute;
            right: 20px;
            font-size: 2.2rem;
            cursor: pointer;
            top: 10px;
        }
        .modal-body {
            padding: 25px;
        }
        .modal-body img {
            width: 100%;
            border-radius: 15px;
            margin: 15px 0;
        }
        
        footer {
            background: #1e3a5f;
            color: #ddd;
            text-align: center;
            padding: 40px 20px;
            margin-top: 60px;
        }
    </style>
</head>
<body>

    <header>
        <h1>DISCOVER INDIA</h1>
        <p class="tagline">Where Every Journey Becomes a Memory</p>
    </header>

    <nav>
        <div class="nav-container">
            <a href="#home">Home</a>
            <a href="#destinations">Destinations</a>
            <a href="#culture">Culture & Food</a>
            <a href="#tips">Travel Tips</a>
        </div>
    </nav>

    <div class="container">

        <!-- HERO -->
        <div id="home" class="hero">
            <div class="hero-content">
                <h2 style="font-size:2.4rem; margin-bottom:10px;">Welcome to Incredible India</h2>
                <p>From the Himalayas to the Indian Ocean — explore the diversity of our beautiful country.</p>
            </div>
        </div>

        <!-- DESTINATIONS -->
        <div id="destinations">
            <h2 style="text-align:center; color:#1e3a5f; margin-bottom:30px; font-size:2.2rem;">Popular Destinations</h2>
            
            <div class="grid">
                <!-- Agra First -->
                <div class="card" onclick="showDetails(0)">
                    <img src="https://images.unsplash.com/photo-1564507592333-c60657eea523" alt="Agra">
                    <div class="card-body">
                        <h3>Agra</h3>
                        <p>The home of the breathtaking Taj Mahal.</p>
                        <div class="price">From ₹6,999</div>
                    </div>
                </div>
                
                <div class="card" onclick="showDetails(1)">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS8zBjv-8yW4gp5v5I2Vs-_WzQhHmTljuxuUZHXQOLKxw&s=10" alt="Manali">
                    <div class="card-body">
                        <h3>Manali</h3>
                        <p>Mountains, adventure & apple orchards.</p>
                        <div class="price">From ₹8,499</div>
                    </div>
                </div>
                
                <div class="card" onclick="showDetails(2)">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRTR-sTiyeWsmbh8Qpswpzq9i7klPWKJ07goyQK8dHZrA&s=10" alt="Jaipur">
                    <div class="card-body">
                        <h3>Jaipur</h3>
                        <p>The royal Pink City of Rajasthan.</p>
                        <div class="price">From ₹4,999</div>
                    </div>
                </div>
                
                <div class="card" onclick="showDetails(3)">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQvC9wyOFb_nV-fWcsq1tI7Dog99lmFi7-HdEYRRJcsPQ&s=10" alt="Dharamshala">
                    <div class="card-body">
                        <h3>Dharamshala</h3>
                        <p>Home of Dalai Lama & beautiful hills.</p>
                        <div class="price">From ₹7,999</div>
                    </div>
                </div>
                
                <div class="card" onclick="showDetails(4)">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSnsTULNq9mxs3mDaxuNXXBhW-fxpH_Ols7zcDAO9tlZg&s=10" alt="Goa">
                    <div class="card-body">
                        <h3>Goa</h3>
                        <p>Sunny beaches and Portuguese charm.</p>
                        <div class="price">From ₹7,499</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- CULTURE -->
        <div id="culture" class="info-section">
            <span style="font-size:2.5rem;">🇮🇳</span>
            <h2>Rich Culture & Heritage</h2>
            <p>Experience colorful festivals, delicious food, classical dances, and warm hospitality.</p>
            <p style="margin-top:20px; font-size:1.1rem;"><strong>Must Try:</strong> Butter Chicken, Dosa, Chai, and Street Food!</p>
        </div>

        <!-- TRAVEL TIPS -->
        <div id="tips" class="container" style="background:#f8f1e3; padding:40px; border-radius:20px;">
            <h2 style="text-align:center; color:#1e3a5f; margin-bottom:25px;">Travel Tips</h2>
            <ul style="max-width:700px; margin:0 auto; font-size:1.1rem; line-height:2;">
                <li>Best time to visit: October to March</li>
                <li>Carry comfortable shoes for walking</li>
                <li>Respect local customs and traditions</li>
                <li>Try local food but drink bottled water</li>
                <li>Book trains and flights in advance</li>
            </ul>
        </div>

    </div>

    <!-- DETAIL MODAL -->
    <div id="detailModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <span class="close" onclick="closeModal()">×</span>
                <h2 id="modalTitle" style="margin:0;"></h2>
            </div>
            <div class="modal-body" id="modalBody"></div>
        </div>
    </div>

    <footer>
        <p style="font-size:1.3rem;">Thank you for exploring India ❤️</p>
        <p>Student Tourist Guide Project • 2026</p>
    </footer>

    <script>
        const destinations = [
            {
                name: "Agra",
                img: "https://images.unsplash.com/photo-1564507592333-c60657eea523",
                details: `
                    <p><strong>Location:</strong> Uttar Pradesh</p>
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTbb8OLwawdODmUOTnjeoRhBZPYGA8X7jpgaHYm3tIR7Q&s=10" alt="Agra">
                    <p>Home of the iconic Taj Mahal, one of the Seven Wonders of the World.</p>
                    <p><strong>Must Visit:</strong> Taj Mahal, Agra Fort, Fatehpur Sikri</p>
                    <p><strong>Best Time:</strong> October to March</p>
                    <p><strong>Package:</strong> Starting from ₹6,999 per person</p>
                `
            },
            {
                name: "Manali",
                img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS8zBjv-8yW4gp5v5I2Vs-_WzQhHmTljuxuUZHXQOLKxw&s=10",
                details: `
                    <p><strong>Location:</strong> Himachal Pradesh</p>
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTz_AGK0ERMXZAaCNtFWe8gTMpyEJWMBv5uNODdnTlJnQ&s=10" alt="Manali">
                    <p>Beautiful hill station known for adventure, snow and nature.</p>
                    <p><strong>Must Visit:</strong> Rohtang Pass, Solang Valley, Hadimba Temple</p>
                    <p><strong>Best Time:</strong> April to June & December to February</p>
                    <p><strong>Package:</strong> Starting from ₹8,499 per person</p>
                `
            },
            {
                name: "Jaipur",
                img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRTR-sTiyeWsmbh8Qpswpzq9i7klPWKJ07goyQK8dHZrA&s=10",
                details: `
                    <p><strong>Location:</strong> Rajasthan</p>
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQhpaMn4KGWKzbmjacfqMcOMmSWGQfnTqjERnE_dNgusw&s=10" alt="Jaipur">
                    <p>The Pink City famous for forts and palaces.</p>
                    <p><strong>Must Visit:</strong> Amber Fort, City Palace, Hawa Mahal</p>
                    <p><strong>Best Time:</strong> October to March</p>
                    <p><strong>Package:</strong> Starting from ₹4,999 per person</p>
                `
            },
            {
                name: "Dharamshala",
                img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSt8Tme70pragwNHy3tFc3xuf2A69GND0QvbGKNdekMAg&s=10",
                details: `
                    <p><strong>Location:</strong> Himachal Pradesh</p>
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQYzicwXl4G7r4pom8yfVTgIv2U3MTWJe4ZymxEvrKLxg&s=10" alt="Dharamshala">
                    <p>Home of the Dalai Lama and Tibetan culture.</p>
                    <p><strong>Must Visit:</strong> Tsuglakhang Temple, McLeod Ganj, Bhagsunag Waterfall</p>
                    <p><strong>Best Time:</strong> March to June & September to November</p>
                    <p><strong>Package:</strong> Starting from ₹7,999 per person</p>
                `
            },
            {
                name: "Goa",
                img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSnsTULNq9mxs3mDaxuNXXBhW-fxpH_Ols7zcDAO9tlZg&s=10",
                details: `
                    <p><strong>Location:</strong> West Coast of India</p>
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcReUY24hLQKC0H1AisDx5l5J6tJTEF1hCC51l56IvXkZg&s=10" alt="Goa">
                    <p>Famous for beaches, churches and vibrant life.</p>
                    <p><strong>Must Visit:</strong> Calangute Beach, Basilica of Bom Jesus, Dudhsagar Falls</p>
                    <p><strong>Best Time:</strong> November to February</p>
                    <p><strong>Package:</strong> Starting from ₹7,499 per person</p>
                `
            }
        ];

        function showDetails(index) {
            const place = destinations[index];
            document.getElementById("modalTitle").textContent = place.name;
            document.getElementById("modalBody").innerHTML = place.details;
            document.getElementById("detailModal").style.display = "flex";
        }

        function closeModal() {
            document.getElementById("detailModal").style.display = "none";
        }

        window.onclick = function(e) {
            if (e.target.id === "detailModal") closeModal();
        }
    </script>

</body>
</html>








