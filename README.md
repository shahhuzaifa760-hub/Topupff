<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Modern Website</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: system-ui, -apple-system, sans-serif;
            line-height: 1.6;
            color: #1a1a1a;
            background: #f9fafb;
        }

        header {
            background: linear-gradient(135deg, #6366f1, #8b5cf6);
            color: white;
            padding: 4rem 2rem;
            text-align: center;
        }

        header h1 {
            font-size: 3rem;
            margin-bottom: 0.5rem;
        }

        header p {
            font-size: 1.25rem;
            opacity: 0.9;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 2rem;
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin: 3rem 0;
        }

        .card {
            background: white;
            padding: 2rem;
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            transition: transform 0.2s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card h3 {
            color: #6366f1;
            margin-bottom: 0.5rem;
        }

        .cta {
            text-align: center;
            background: white;
            padding: 3rem;
            border-radius: 12px;
            margin: 3rem 0;
        }

        .btn {
            display: inline-block;
            background: #6366f1;
            color: white;
            padding: 0.75rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: background 0.3s;
        }

        .btn:hover {
            background: #4f46e5;
        }

        footer {
            text-align: center;
            padding: 2rem;
            color: #6b7280;
            border-top: 1px solid #e5e7eb;
        }

        @media (max-width: 640px) {
            header h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>🚀 Welcome to My Site</h1>
        <p>Built with modern HTML &amp; CSS</p>
    </header>

    <div class="container">
        <section class="features">
            <div class="card">
                <h3>⚡ Fast</h3>
                <p>Lightweight and optimized for speed. No unnecessary bloat.</p>
            </div>
            <div class="card">
                <h3>📱 Responsive</h3>
                <p>Looks great on desktop, tablet, and mobile devices.</p>
            </div>
            <div class="card">
                <h3>🎨 Modern</h3>
                <p>Clean design with a beautiful color palette and smooth interactions.</p>
            </div>
        </section>

        <section class="cta">
            <h2>Ready to get started?</h2>
            <p style="margin: 1rem 0;">Customize this template or build something new.</p>
            <a href="#" class="btn">Learn More</a>
        </section>
    </div>

    <footer>
        &copy; 2026 My Website. All rights reserved.
    </footer>
</body>
</html>
