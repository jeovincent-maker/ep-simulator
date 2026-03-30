<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Projet X - Application iPhone 17</title>
    <style>
        :root {
            --primary: #000000;
            --secondary: #ffffff;
            --accent: #0077ff;
            --bg: #f0f0f0;
            --dark: #1a1a1a;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        header {
            background: linear-gradient(135deg, #000000, #1a1a1a);
            color: var(--secondary);
            padding: 1.5rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--accent);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            color: var(--secondary);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease;
            position: relative;
        }

        .nav-links a:hover {
            color: var(--accent);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background-color: var(--accent);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .hero {
            margin-top: 80px;
            padding: 6rem 0;
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 3rem;
        }

        .hero-text {
            flex: 1;
        }

        .hero-text h1 {
            font-size: 3.5rem;
            font-weight: 800;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, #000000, #1a1a1a);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-text p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            color: #495057;
        }

        .btn {
            display: inline-block;
            padding: 1rem 2.5rem;
            background-color: var(--accent);
            color: var(--secondary);
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            text-decoration: none;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 119, 255, 0.3);
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 119, 255, 0.4);
        }

        .phone-demo {
            flex: 1;
            position: relative;
            display: flex;
            justify-content: center;
        }

        .iphone-frame {
            width: 320px;
            height: 640px;
            background: linear-gradient(145deg, #000000, #1a1a1a);
            border-radius: 40px;
            border: 20px solid #1a1a1a;
            position: relative;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        .screen {
            width: 100%;
            height: 100%;
            background: #ffffff;
            border-radius: 20px;
            overflow: hidden;
            position: relative;
        }

        .notch {
            width: 180px;
            height: 30px;
            background: #000000;
            border-radius: 15px 15px 0 0;
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            z-index: 2;
        }

        .controls {
            display: flex;
            gap: 1rem;
            margin: 1.5rem 0;
        }

        .control {
            height: 30px;
            width: 4px;
            background: #1a1a1a;
            border-radius: 2px;
            opacity: 0.3;
        }

        .control.active {
            opacity: 0.6;
        }

        .features {
            padding: 6rem 0;
            background-color: #ffffff;
        }

        .section-title {
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 3rem;
            color: var(--primary);
            font-weight: 700;
        }

        .section-title span {
            color: var(--accent);
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            background: #ffffff;
            border-radius: 20px;
            padding: 2rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
            border: 1px solid rgba(0,0,0,0.1);
        }

        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.1);
        }

        .feature-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #0077ff, #00bfff);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 1.5rem;
        }

        .feature-icon i {
            font-size: 24px;
            color: white;
        }

        .feature-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--primary);
        }

        .feature-card p {
            color: #6c757d;
            font-size: 1rem;
        }

        .demo-slider {
            padding: 6rem 0;
            background-color: #f8f9fa;
        }

        .slider-container {
            max-width: 900px;
            margin: 0 auto;
            position: relative;
            overflow: hidden;
            border-radius: 20px;
        }

        .slider-track {
            display: flex;
            transition: transform 0.5s ease;
        }

        .slide {
            min-width: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 2rem 0;
        }

        .slide img {
            max-width: 100%;
            border-radius: 15px;
            box-shadow: 0 15px 50px rgba(0,0,0,0.2);
            transform: perspective(1000px) rotateY(0);
        }

        .slider-nav {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 2rem;
        }

        .slider-nav button {
            width: 50px;
            height: 50px;
            background: rgba(255,255,255,0.9);
            border: none;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-size: 1.5rem;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
        }

        .slider-nav button:hover {
            background: var(--accent);
            color: white;
        }

        .technologies {
            padding: 6rem 0;
            background-color: #ffffff;
        }

        .tech-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .tech-item {
            background: #f8f9fa;
            border: 1px solid #e9ecef;
            border-radius: 12px;
            padding: 1.5rem;
            text-align: center;
            transition: all 0.3s ease;
        }

        .tech-item:hover {
            background: linear-gradient(135deg, #f8f9fa, #e9ecef);
            transform: translateY(-3px);
        }

        .tech-item i {
            font-size: 2rem;
            color: var(--accent);
            margin-bottom: 1rem;
        }

        .tech-item h4 {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }

        .tech-item p {
            font-size: 0.9rem;
            color: #6c757d;
        }

        .cta {
            padding: 6rem 0;
            background: linear-gradient(135deg, #000000, #1a1a1a);
            color: var(--secondary);
            text-align: center;
        }

        .cta h2 {
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
        }

        .cta p {
            font-size: 1.2rem;
            margin-bottom: 2.5rem;
            opacity: 0.9;
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--secondary);
            color: var(--secondary);
        }

        .btn-outline:hover {
            background: var(--secondary);
            color: var(--primary);
        }

        footer {
            background-color: #1a1a1a;
            color: #adb5bd;
            padding: 3rem 0 1.5rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
        }

        .footer-column h3 {
            font-size: 1.3rem;
            margin-bottom: 1.5rem;
            color: #ffffff;
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 0.8rem;
        }

        .footer-column ul li a {
            color: #adb5bd;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-column ul li a:hover {
            color: var(--accent);
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }

        .social-links a {
            width: 40px;
            height: 40px;
            background: #343a40;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #ffffff;
            text-decoration: none;
            transition: all 0.3s ease;
        }

        .social-links a:hover {
            background: var(--accent);
            transform: translateY(-3px);
        }

        .copyright {
            text-align: center;
            margin-top: 3rem;
            padding-top: 1.5rem;
            border-top: 1px solid #343a40;
            font-size: 0.9rem;
        }

        @media (max-width: 992px) {
            .hero-content {
                flex-direction: column;
                text-align: center;
            }

            .hero-text h1 {
                font-size: 2.8rem;
            }

            .controls {
                justify-content: center;
            }
        }

        @media (max-width: 768px) {
            header {
                padding: 1rem 0;
            }

            .nav-links {
                display: none;
            }

            .hero-text h1 {
                font-size: 2.3rem;
            }

            .hero {
                padding: 4rem 0;
            }

            .features, .demo-slider, .technologies, .cta {
                padding: 4rem 0;
            }
        }

        @media (max-width: 480px) {
            .hero-text h1 {
                font-size: 2rem;
            }

            .hero-text p {
                font-size: 1rem;
            }

            .btn {
                padding: 0.8rem 2rem;
                font-size: 0.9rem;
            }

            .iphone-frame {
                width: 280px;
                height: 560px;
                border: 15px solid #1a1a1a;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <header>
        <div class="container">
            <nav>
                <div class="logo">Projet <span>X</span></div>
                <div class="nav-links">
                    <a href="#features">Fonctionnalités</a>
                    <a href="#demo">Démo</a>
                    <a href="#technologies">Technologies</a>
                    <a href="#contact">Contact</a>
                </div>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>Projet X - Application iPhone 17</h1>
                    <p>Découvrez une application mobile innovante conçue spécialement pour l'iPhone 17, combinant interface intuitive, performances optimisées et fonctionnalités avancées pour une expérience utilisateur exceptionnelle.</p>
                    <div class="controls">
                        <div class="control active"></div>
                        <div class="control"></div>
                        <div class="control"></div>
                    </div>
                </div>
                <div class="phone-demo">
                    <div class="iphone-frame">
                        <div class="screen">
                            <div class="notch"></div>
                            <div style="padding: 1.5rem;">
                                <h2 style="font-size: 1.8rem; margin-bottom: 1rem; color: #000000;">Projet X</h2>
                                <p style="color: #6c757d; margin-bottom: 1.5rem; font-size: 0.9rem;">Application iPhone 17</p>
                                <div style="display: flex; gap: 1rem; margin: 1rem 0;">
                                    <div style="background: #f8f9fa; padding: 0.8rem; border-radius: 12px; text-align: center; width: 80px;">
 ep-simulator
simulator-ep
