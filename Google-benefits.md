<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Google Employee Benefits</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            overflow-x: hidden;
        }

        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            background: linear-gradient(135deg, #4285f4, #34a853);
            padding: 1rem 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: white;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: opacity 0.3s;
        }

        .nav-links a:hover {
            opacity: 0.8;
        }

        .hero, .page {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 120px 2rem 4rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            flex-direction: column;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            max-width: 600px;
            animation: fadeInUp 1s ease 0.2s both;
        }

        .page {
            background: white;
            min-height: 80vh;
            flex-direction: column;
            gap: 3rem;
            padding-top: 2rem;
        }

        .page-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .content {
            padding: 2rem;
        }

        .content h2 {
            font-size: 2.5rem;
            color: #4285f4;
            margin-bottom: 1.5rem;
        }

        .content h3 {
            font-size: 1.8rem;
            color: #34a853;
            margin: 2rem 0 1rem;
        }

        .content p, .content li {
            font-size: 1.1rem;
            margin-bottom: 1rem;
            line-height: 1.8;
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .feature-card {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-10px);
        }

        .feature-card img {
            width: 80px;
            height: 80px;
            margin-bottom: 1rem;
        }

        .image-container {
            text-align: center;
        }

        .image-container img {
            max-width: 100%;
            height: 400px;
            object-fit: cover;
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .stat {
            text-align: center;
            padding: 2rem;
            background: linear-gradient(135deg, #4285f4, #34a853);
            color: white;
            border-radius: 15px;
        }

        .stat-number {
            font-size: 3rem;
            font-weight: bold;
        }

        .cta {
            background: linear-gradient(135deg, #ff6b6b, #feca57);
            color: white;
            padding: 3rem;
            border-radius: 20px;
            text-align: center;
            margin-top: 3rem;
        }

        .cta h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .page.hidden {
            display: none;
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .page-content {
                grid-template-columns: 1fr;
                gap: 2rem;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="nav-container">
            <div class="logo">🏢 Google Benefits</div>
            <ul class="nav-links">
                <li><a href="#home" onclick="showPage('home')">Home</a></li>
                <li><a href="#salary" onclick="showPage('salary')">Salary</a></li>
                <li><a href="#health" onclick="showPage('health')">Health</a></li>
                <li><a href="#food" onclick="showPage('food')">Food</a></li>
                <li><a href="#gym" onclick="showPage('gym')">Fitness</a></li>
                <li><a href="#travel" onclick="showPage('travel')">Travel</a></li>
                <li><a href="#family" onclick="showPage('family')">Family</a></li>
                <li><a href="#learning" onclick="showPage('learning')">Learning</a></li>
                <li><a href="#office" onclick="showPage('office')">Office</a></li>
                <li><a href="#perks" onclick="showPage('perks')">Perks</a></li>
                <li><a href="#why-google" onclick="showPage('why-google')">Why Google</a></li>
            </ul>
        </div>
    </nav>

    <!-- Page 1: Home -->
    <section id="home" class="hero">
        <h1>Discover Google Benefits</h1>
        <p>Experience the world's best employee benefits package designed to support your health, happiness, and professional growth.</p>
        <div class="stats">
            <div class="stat">
                <div class="stat-number">$200K+</div>
                <div>Average Salary</div>
            </div>
            <div class="stat">
                <div class="stat-number">100%</div>
                <div>Health Coverage</div>
            </div>
            <div class="stat">
                <div class="stat-number">20%</div>
                <div>401k Match</div>
            </div>
        </div>
    </section>

    <!-- Page 2: Competitive Salary -->
    <section id="salary" class="page hidden">
        <div class="page-content">
            <div class="content">
                <h2>🏆 Competitive Salary</h2>
                <p>Google offers some of the highest salaries in the tech industry, with comprehensive compensation packages that include base salary, bonuses, and equity.</p>
                
                <div class="features">
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?w=400" alt="Salary">
                        <h3>$180K - $500K+</h3>
                        <p>Software Engineers</p>
                    </div>
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1560472354-b33ff0c44a43?w=400" alt="Bonus">
                        <h3>15-30% Bonus</h3>
                        <p>Performance Bonus</p>
                    </div>
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?w=400" alt="Equity">
                        <h3>RSU Grants</h3>
                        <p>Stock Options</p>
                    </div>
                </div>
            </div>
            <div class="image-container">
                <img src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?w=600" alt="Salary Growth">
            </div>
        </div>
    </section>

    <!-- Page 3: Health Insurance -->
    <section id="health" class="page hidden">
        <div class="page-content">
            <div class="image-container">
                <img src="https://images.unsplash.com/photo-1576091160399-112ba8d25d1f?w=600" alt="Health Insurance">
            </div>
            <div class="content">
                <h2>🩺 Comprehensive Health</h2>
                <p>100% coverage for employees and dependents with no copays or deductibles.</p>
                
                <ul>
                    <li>Medical, Dental, Vision - 100% covered</li>
                    <li>Fertility benefits & IVF coverage</li>
                    <li>Mental health support 24/7</li>
                    <li>On-site healthcare clinics</li>
                    <li>Prescription drug coverage</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Page 4: Free Food -->
    <section id="food" class="page hidden">
        <div class="page-content">
            <div class="content">
                <h2>🍱 Free Gourmet Food</h2>
                <p>Free meals three times a day from world-class chefs across 30+ cafes.</p>
                
                <div class="features">
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=400" alt="Breakfast">
                        <h3>Breakfast</h3>
                        <p>Fresh daily</p>
                    </div>
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=400" alt="Lunch">
                        <h3>Lunch & Dinner</h3>
                        <p>Gourmet meals</p>
                    </div>
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1574651351432-122c7e1e1e7f?w=400" alt="Snacks">
                        <h3>Snacks 24/7</h3>
                        <p>Micro-kitchens</p>
                    </div>
                </div>
            </div>
            <div class="image-container">
                <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=600" alt="Google Cafe">
            </div>
        </div>
    </section>

    <!-- Page 5: Fitness & Wellness -->
    <section id="gym" class="page hidden">
        <div class="page-content">
            <div class="image-container">
                <img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=600" alt="Gym">
            </div>
            <div class="content">
                <h2>💪 State-of-the-Art Gyms</h2>
                <p>Free access to premium fitness centers with personal trainers and classes.</p>
                
                <h3>Facilities Include:</h3>
                <ul>
                    <li>Full gym equipment</li>
                    <li>Yoga & Pilates studios</li>
                    <li>Swimming pools</li>
                    <li>Personal training</li>
                    <li>Spa & massage</li>
                    <li>$1,200 annual gym stipend</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Page 6: Travel Perks -->
    <section id="travel" class="page hidden">
        <div class="page-content">
            <div class="content">
                <h2>✈️ Generous Travel Perks</h2>
                <p>Extensive travel benefits for work and personal use.</p>
                
                <div class="features">
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=400" alt="Business Class">
                        <h3>Business Class</h3>
                        <p>>14 hours flights</p>
                    </div>
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1544620347-c4fd4a3d5957?w=400" alt="Mileage">
                        <h3>100% Mileage</h3>
                        <p>Personal travel</p>
                    </div>
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=400" alt="Hotels">
                        <h3>Hotel Perks</h3>
                        <p>Premium stays</p>
                    </div>
                </div>
            </div>
            <div class="image-container">
                <img src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=600" alt="Travel">
            </div>
        </div>
    </section>

    <!-- Page 7: Family Benefits -->
    <section id="family" class="page hidden">
        <div class="page-content">
            <div class="image-container">
                <img src="https://images.unsplash.com/photo-1505840717430-882ce147ef2d?w=600" alt="Family">
            </div>
            <div class="content">
                <h2>👨‍👩‍👧‍👦 Family First</h2>
                <p>Best-in-class parental and family benefits.</p>
                
                <h3>Parental Leave:</h3>
                <ul>
                    <li>22 weeks fully paid</li>
                    <li>Extended pumping rooms</li>
                    <li>On-site childcare</li>
                    <li>Adoption assistance</li>
                    <li>Back-up childcare</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Page 8: Learning & Development -->
    <section id="learning" class="page hidden">
        <div class="page-content">
            <div class="content">
                <h2>🎓 Continuous Learning</h2>
                <p>$12,000 annual learning stipend + internal programs.</p>
                
                <div class="features">
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1523050854058-8df90110c9f1?w=400" alt="Courses">
                        <h3>Googler-to-Googler</h3>
                        <p>Internal courses</p>
                    </div>
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1503676260728-1c00da094a0b?w=400" alt="Conferences">
                        <h3>Conference Budget</h3>
                        <p>3 per year</p>
                    </div>
                    <div class="feature-card">
                        <img src="https://images.unsplash.com/photo-1524178232363-933d65bceac9?w=400" alt="Degrees">
                        <h3>Tuition Reimbursement</h3>
                        <p>Full coverage</p>
                    </div>
                </div>
            </div>
            <div class="image-container">
                <img src="https://images.unsplash.com/photo-1523050854058-8df90110c9f1?w=600" alt="Learning">
            </div>
        </div>
    </section>

    <!-- Page 9: Amazing Offices -->
    <section id="office" class="page hidden">
        <div class="page-content">
            <div class="image-container">
                <img src="https://images.unsplash.com/photo-1563013544-824ae1b704d3?w=600" alt="Google Office">
            </div>
            <div class="content">
                <h2>🏢 World-Class Offices</h2>
                <p>Beautiful campuses designed for creativity and collaboration.</p>
                
                <ul>
                    <li>Googleplex (Mountain View)</li>
                    <li>New York, London, Tokyo</li>
                    <li>Free shuttles & bikes</li>
                    <li>Napping pods & slides</li>
                    <li>Game rooms & arcades</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Page 10: Additional Perks -->
    <section id="perks" class="page hidden">
        <div class="page-content">
            <div class="content">
                <h2>🎉 Additional Perks</h2>
                <p>Exclusive benefits that make life at Google special.</p>
                
                <div class="features">
                    <div class="feature-card">
                        <img src="https://images.unsplash
