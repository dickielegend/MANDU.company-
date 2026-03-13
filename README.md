
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dickie Uganda Technologies | Digital Transformation Solutions</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@9/swiper-bundle.min.css" />
    <style>
        /* Modern Color Scheme */
        :root {
            --primary: #2962FF;
            --primary-dark: #0039CB;
            --primary-light: #768FFF;
            --secondary: #FF6D00;
            --secondary-dark: #C43C00;
            --secondary-light: #FF9E40;
            --accent: #00C853;
            --dark: #263238;
            --dark-80: rgba(38, 50, 56, 0.8);
            --dark-60: rgba(38, 50, 56, 0.6);
            --dark-40: rgba(38, 50, 56, 0.4);
            --dark-20: rgba(38, 50, 56, 0.2);
            --light: #F5F7FA;
            --light-80: rgba(245, 247, 250, 0.8);
            --light-60: rgba(245, 247, 250, 0.6);
            --light-40: rgba(245, 247, 250, 0.4);
            --light-20: rgba(245, 247, 250, 0.2);
            --white: #FFFFFF;
            --black: #000000;
            --success: #00C853;
            --warning: #FFAB00;
            --error: #D50000;
            --info: #00B8D4;
            
            /* Gradients */
            --gradient-primary: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            --gradient-secondary: linear-gradient(135deg, var(--secondary) 0%, var(--secondary-light) 100%);
            --gradient-accent: linear-gradient(135deg, var(--accent) 0%, #64DD17 100%);
            
            /* Typography */
            --font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
            --font-secondary: 'Manrope', var(--font-primary);
            
            /* Shadows */
            --shadow-xs: 0 1px 3px rgba(0, 0, 0, 0.05), 0 1px 2px rgba(0, 0, 0, 0.1);
            --shadow-sm: 0 4px 6px rgba(0, 0, 0, 0.05), 0 1px 3px rgba(0, 0, 0, 0.1);
            --shadow-md: 0 10px 15px rgba(0, 0, 0, 0.1), 0 4px 6px rgba(0, 0, 0, 0.05);
            --shadow-lg: 0 20px 25px rgba(0, 0, 0, 0.1), 0 10px 10px rgba(0, 0, 0, 0.04);
            --shadow-xl: 0 25px 50px rgba(0, 0, 0, 0.15);
            
            /* Border radius */
            --radius-sm: 4px;
            --radius-md: 8px;
            --radius-lg: 12px;
            --radius-xl: 16px;
            --radius-full: 9999px;
            
            /* Transitions */
            --transition-fast: all 0.15s ease;
            --transition-normal: all 0.3s ease;
            --transition-slow: all 0.5s ease;
            --transition-bounce: all 0.5s cubic-bezier(0.68, -0.6, 0.32, 1.6);
        }

        /* Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: var(--font-primary);
            color: var(--dark);
            background-color: var(--white);
            line-height: 1.6;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            padding: 100px 0;
        }

        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-label {
            display: inline-block;
            font-size: 0.875rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--primary);
            margin-bottom: 15px;
            position: relative;
            padding-left: 20px;
        }

        .section-label::before {
            content: '';
            position: absolute;
            left: 0;
            top: 50%;
            transform: translateY(-50%);
            width: 10px;
            height: 2px;
            background-color: var(--primary);
        }

        .section-title {
            font-size: 2.5rem;
            font-weight: 700;
            line-height: 1.2;
            margin-bottom: 1rem;
            color: var(--dark);
        }

        .section-subtitle {
            font-size: 1.125rem;
            color: var(--dark-60);
            max-width: 700px;
            margin: 0 auto;
        }

        .text-gradient {
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        /* Buttons */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 24px;
            border-radius: var(--radius-md);
            font-family: var(--font-primary);
            font-size: 1rem;
            font-weight: 600;
            line-height: 1;
            text-decoration: none;
            cursor: pointer;
            transition: var(--transition-normal);
            border: none;
            outline: none;
            position: relative;
            overflow: hidden;
        }

        .btn-sm {
            padding: 10px 20px;
            font-size: 0.875rem;
        }

        .btn-lg {
            padding: 16px 32px;
            font-size: 1.125rem;
        }

        .btn-block {
            display: flex;
            width: 100%;
        }

        .btn-primary {
            background: var(--gradient-primary);
            color: var(--white);
            box-shadow: var(--shadow-sm);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-md);
        }

        .btn-primary:active {
            transform: translateY(0);
            box-shadow: var(--shadow-sm);
        }

        .btn-outline {
            background: transparent;
            color: var(--primary);
            border: 1px solid var(--primary);
        }

        .btn-outline:hover {
            background: var(--primary);
            color: var(--white);
            transform: translateY(-2px);
            box-shadow: var(--shadow-sm);
        }

        .btn-light {
            background: var(--white);
            color: var(--primary);
            box-shadow: var(--shadow-sm);
        }

        .btn-light:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-md);
        }

        .btn-text {
            background: transparent;
            color: var(--primary);
            padding: 0;
            gap: 4px;
        }

        .btn-text:hover {
            gap: 8px;
        }

        /* Header */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            background-color: var(--white);
            box-shadow: var(--shadow-xs);
            transition: var(--transition-normal);
        }

        .header.scrolled {
            box-shadow: var(--shadow-md);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }

        .logo {
            display: flex;
            align-items: center;
        }

        .logo a {
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            border-radius: var(--radius-md);
            background: var(--gradient-primary);
            color: var(--white);
            font-weight: 700;
            font-size: 1rem;
        }

        .logo-text {
            font-weight: 700;
            color: var(--dark);
            font-size: 1.125rem;
        }

        .nav-list {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        .nav-link {
            text-decoration: none;
            color: var(--dark-80);
            font-weight: 500;
            transition: var(--transition-fast);
            position: relative;
            padding: 5px 0;
        }

        .nav-link:hover {
            color: var(--primary);
        }

        .nav-link::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gradient-primary);
            transition: var(--transition-normal);
        }

        .nav-link:hover::after {
            width: 100%;
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .mobile-menu-toggle {
            display: none;
            background: none;
            border: none;
            cursor: pointer;
            padding: 5px;
            flex-direction: column;
            gap: 5px;
            z-index: 1001;
        }

        .menu-bar {
            display: block;
            width: 25px;
            height: 2px;
            background-color: var(--dark);
            transition: var(--transition-normal);
        }

        .mobile-menu-toggle.active .menu-bar:nth-child(1) {
            transform: translateY(7px) rotate(45deg);
        }

        .mobile-menu-toggle.active .menu-bar:nth-child(2) {
            opacity: 0;
        }

        .mobile-menu-toggle.active .menu-bar:nth-child(3) {
            transform: translateY(-7px) rotate(-45deg);
        }

        /* Hero Section */
        .hero {
            padding-top: 150px;
            background-color: var(--light);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 100%;
            height: 200%;
            background: radial-gradient(circle, rgba(41, 98, 255, 0.1) 0%, rgba(255, 255, 255, 0) 70%);
            z-index: 0;
        }

        .hero-content {
            display: flex;
            align-items: center;
            gap: 50px;
            position: relative;
            z-index: 1;
        }

        .hero-text {
            flex: 1;
        }

        .hero-image {
            flex: 1;
            position: relative;
        }

        .hero-title {
            font-size: 3.5rem;
            font-weight: 800;
            line-height: 1.2;
            margin-bottom: 1.5rem;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .hero-subtitle {
            font-size: 1.25rem;
            color: var(--dark-60);
            margin-bottom: 2.5rem;
            max-width: 600px;
        }

        .hero-actions {
            display: flex;
            gap: 20px;
            margin-bottom: 40px;
        }

        .hero-stats {
            display: flex;
            gap: 30px;
        }

        .stat-item {
            display: flex;
            flex-direction: column;
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--primary);
            line-height: 1;
        }

        .stat-label {
            font-size: 0.875rem;
            color: var(--dark-60);
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }

        .image-wrapper {
            position: relative;
            border-radius: var(--radius-xl);
            overflow: hidden;
            box-shadow: var(--shadow-xl);
            transform: perspective(1000px) rotateY(-10deg);
            transition: var(--transition-normal);
        }

        .image-wrapper:hover {
            transform: perspective(1000px) rotateY(-5deg);
        }

        .main-image {
            width: 100%;
            height: auto;
            display: block;
        }

        .image-card {
            position: absolute;
            background: var(--white);
            border-radius: var(--radius-md);
            padding: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
            box-shadow: var(--shadow-md);
            transition: var(--transition-normal);
        }

        .image-card i {
            font-size: 1.5rem;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .card-text {
            font-size: 0.875rem;
            line-height: 1.3;
        }

        .card-text div:first-child {
            font-weight: 700;
        }

        .card-1 {
            top: 20px;
            left: 20px;
            animation: float 6s ease-in-out infinite;
        }

        .card-2 {
            bottom: 20px;
            right: 20px;
            animation: float 6s ease-in-out infinite 1s;
        }

        @keyframes float {
            0% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0); }
        }

        /* Clients Section */
        .clients-section {
            padding: 60px 0;
            background-color: var(--white);
        }

        .section-label {
            text-align: center;
        }

        .clients-slider {
            padding: 20px 0;
            margin-top: 30px;
        }

        .client-logo {
            display: flex;
            align-items: center;
            justify-content: center;
            height: 60px;
            padding: 0 20px;
        }

        .client-logo img {
            max-width: 100%;
            max-height: 40px;
            width: auto;
            height: auto;
            filter: grayscale(100%) brightness(0.8);
            opacity: 0.7;
            transition: var(--transition-normal);
        }

        .client-logo:hover img {
            filter: grayscale(0%) brightness(1);
            opacity: 1;
        }

        /* Products Section */
        .products-section {
            background-color: var(--light);
        }

        .products-tabs {
            background-color: var(--white);
            border-radius: var(--radius-xl);
            padding: 40px;
            box-shadow: var(--shadow-sm);
        }

        .tabs-header {
            display: flex;
            gap: 10px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }

        .tab-btn {
            padding: 10px 20px;
            background: transparent;
            border: none;
            border-radius: var(--radius-md);
            font-family: var(--font-primary);
            font-weight: 600;
            color: var(--dark-60);
            cursor: pointer;
            transition: var(--transition-fast);
        }

        .tab-btn.active {
            background: var(--light);
            color: var(--primary);
        }

        .tab-btn:hover:not(.active) {
            color: var(--dark);
        }

        .tabs-content {
            position: relative;
            min-height: 400px;
        }

        .tab-pane {
            display: none;
        }

        .tab-pane.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .product-card {
            background-color: var(--white);
            border-radius: var(--radius-lg);
            padding: 30px;
            box-shadow: var(--shadow-sm);
            transition: var(--transition-normal);
            position: relative;
            border: 1px solid var(--light-60);
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-lg);
            border-color: var(--primary-light);
        }

        .product-badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: var(--gradient-accent);
            color: var(--white);
            font-size: 0.75rem;
            font-weight: 600;
            padding: 4px 10px;
            border-radius: var(--radius-sm);
        }

        .product-icon {
            font-size: 2.5rem;
            margin-bottom: 20px;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: var(--radius-md);
            background-color: var(--light);
        }

        .product-title {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 15px;
            color: var(--dark);
        }

        .product-description {
            color: var(--dark-60);
            margin-bottom: 20px;
        }

        .product-features {
            list-style: none;
            margin-bottom: 25px;
        }

        .product-features li {
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
            color: var(--dark-80);
        }

        .product-features i {
            color: var(--accent);
            font-size: 0.875rem;
        }

        .section-cta {
            text-align: center;
            margin-top: 50px;
        }

        /* Solutions Section */
        .solutions-section {
            background-color: var(--white);
        }

        .solutions-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .solution-card {
            background-color: var(--white);
            border-radius: var(--radius-lg);
            padding: 30px;
            box-shadow: var(--shadow-sm);
            transition: var(--transition-normal);
            border: 1px solid var(--light-60);
        }

        .solution-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-md);
            border-color: var(--primary-light);
        }

        .solution-icon {
            font-size: 2rem;
            margin-bottom: 20px;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            width: 50px;
            height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: var(--radius-md);
            background-color: var(--light);
        }

        .solution-title {
            font-size: 1.25rem;
            font-weight: 700;
            margin-bottom: 15px;
            color: var(--dark);
        }

        .solution-description {
            color: var(--dark-60);
            margin-bottom: 20px;
        }

        /* Industries Section */
        .industries-section {
            background-color: var(--light);
        }

        .industries-slider {
            padding: 20px;
            margin: -20px;
        }

        .industry-card {
            background-color: var(--white);
            border-radius: var(--radius-lg);
            padding: 30px;
            height: 100%;
            box-shadow: var(--shadow-sm);
            transition: var(--transition-normal);
            border: 1px solid var(--light-60);
        }

        .industry-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-md);
            border-color: var(--primary-light);
        }

        .industry-icon {
            font-size: 2rem;
            margin-bottom: 20px;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            width: 50px;
            height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: var(--radius-md);
            background-color: var(--light);
        }

        .industry-title {
            font-size: 1.25rem;
            font-weight: 700;
            margin-bottom: 15px;
            color: var(--dark);
        }

        .industry-description {
            color: var(--dark-60);
            margin-bottom: 20px;
        }

        .swiper-pagination {
            position: relative;
            margin-top: 30px;
        }

        .swiper-pagination-bullet {
            width: 10px;
            height: 10px;
            background-color: var(--dark-40);
            opacity: 1;
        }

        .swiper-pagination-bullet-active {
            background: var(--gradient-primary);
            transform: scale(1.2);
        }

        /* Testimonials Section */
        .testimonials-section {
            background-color: var(--white);
        }

        .testimonials-slider {
            padding: 20px;
            margin: -20px;
        }

        .testimonial-card {
            background-color: var(--white);
            border-radius: var(--radius-lg);
            padding: 40px;
            height: 100%;
            box-shadow: var(--shadow-sm);
            transition: var(--transition-normal);
            border: 1px solid var(--light-60);
        }

        .testimonial-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-md);
            border-color: var(--primary-light);
        }

        .testimonial-rating {
            color: var(--warning);
            margin-bottom: 20px;
            font-size: 1rem;
        }

        .testimonial-text {
            font-size: 1.125rem;
            font-style: italic;
            color: var(--dark-80);
            margin-bottom: 30px;
            position: relative;
        }

        .testimonial-text::before,
        .testimonial-text::after {
            content: '"';
            font-size: 3rem;
            color: var(--primary-light);
            position: absolute;
            opacity: 0.2;
            line-height: 1;
        }

        .testimonial-text::before {
            top: -20px;
            left: -15px;
        }

        .testimonial-text::after {
            bottom: -40px;
            right: -15px;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .author-avatar {
            width: 60px;
            height: 60px;
            border-radius: var(--radius-full);
            object-fit: cover;
        }

        .author-name {
            font-weight: 700;
            color: var(--dark);
            margin-bottom: 5px;
        }

        .author-title {
            font-size: 0.875rem;
            color: var(--dark-60);
        }

        /* CTA Section */
        .cta-section {
            padding: 80px 0;
            background: var(--gradient-primary);
            color: var(--white);
            position: relative;
            overflow: hidden;
        }

        .cta-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: radial-gradient(circle at 20% 50%, rgba(255, 255, 255, 0.1) 0%, transparent 50%);
        }

        .cta-card {
            display: flex;
            background-color: var(--white);
            border-radius: var(--radius-xl);
            overflow: hidden;
            box-shadow: var(--shadow-xl);
            position: relative;
            z-index: 1;
        }

        .cta-content {
            flex: 1;
            padding: 60px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .cta-image {
            flex: 1;
        }

        .cta-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .cta-title {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 1rem;
            color: var(--dark);
        }

        .cta-subtitle {
            font-size: 1.125rem;
            color: var(--dark-60);
            margin-bottom: 2rem;
        }

        /* Contact Section */
        .contact-section {
            background-color: var(--light);
        }

        .contact-content {
            display: flex;
            gap: 50px;
        }

        .contact-info {
            flex: 1;
        }

        .info-card {
            display: flex;
            gap: 20px;
            margin-bottom: 30px;
        }

        .info-icon {
            width: 50px;
            height: 50px;
            border-radius: var(--radius-md);
            background-color: var(--white);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 1.25rem;
            box-shadow: var(--shadow-sm);
            flex-shrink: 0;
        }

        .info-title {
            font-size: 1.125rem;
            font-weight: 700;
            margin-bottom: 5px;
            color: var(--dark);
        }

        .info-text {
            color: var(--dark-60);
            line-height: 1.6;
        }

        .contact-social {
            margin-top: 50px;
        }

        .social-title {
            font-size: 1.125rem;
            font-weight: 700;
            margin-bottom: 15px;
            color: var(--dark);
        }

        .social-links {
            display: flex;
            gap: 15px;
        }

        .social-link {
            width: 40px;
            height: 40px;
            border-radius: var(--radius-full);
            background-color: var(--white);
            color: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1rem;
            box-shadow: var(--shadow-sm);
            transition: var(--transition-normal);
        }

        .social-link:hover {
            transform: translateY(-3px);
            box-shadow: var(--shadow-md);
            color: var(--white);
            background: var(--gradient-primary);
        }

        .contact-form {
            flex: 1;
            background-color: var(--white);
            border-radius: var(--radius-xl);
            padding: 40px;
            box-shadow: var(--shadow-sm);
        }

        .modern-form {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .form-group label {
            font-size: 0.875rem;
            font-weight: 600;
            color: var(--dark-80);
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            padding: 12px 16px;
            border: 1px solid var(--light-60);
            border-radius: var(--radius-md);
            font-family: var(--font-primary);
            font-size: 1rem;
            transition: var(--transition-fast);
            background-color: var(--light-20);
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(41, 98, 255, 0.2);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 150px;
        }

        /* Footer */
        .footer {
            background-color: var(--dark);
            color: var(--light-80);
            padding: 80px 0 0;
        }

        .footer-content {
            display: flex;
            flex-wrap: wrap;
            gap: 50px;
            margin-bottom: 60px;
        }

        .footer-brand {
            flex: 2;
            min-width: 300px;
        }

        .footer-text {
            margin: 20px 0;
            color: var(--light-60);
        }

        .footer-social {
            display: flex;
            gap: 15px;
        }

        .footer-social .social-link {
            background-color: var(--dark-80);
            color: var(--light-80);
        }

        .footer-social .social-link:hover {
            background: var(--gradient-primary);
            color: var(--white);
        }

        .footer-links {
            flex: 3;
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
        }

        .footer-column {
            flex: 1;
            min-width: 150px;
        }

        .footer-title {
            font-size: 1.125rem;
            font-weight: 700;
            margin-bottom: 20px;
            color: var(--white);
        }

        .footer-list {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .footer-list a {
            color: var(--light-60);
            text-decoration: none;
            transition: var(--transition-fast);
        }

        .footer-list a:hover {
            color: var(--white);
            padding-left: 5px;
        }

        .footer-bottom {
            border-top: 1px solid var(--dark-80);
            padding: 20px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: var(--light-40);
            font-size: 0.875rem;
        }

        .footer-actions {
            display: flex;
            gap: 20px;
        }

        .footer-link {
            color: var(--light-40);
            text-decoration: none;
            transition: var(--transition-fast);
        }

        .footer-link:hover {
            color: var(--white);
        }

        /* Preloader */
        .preloader {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: var(--white);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            transition: opacity 0.5s ease;
        }

        .preloader.fade-out {
            opacity: 0;
        }

        .loader {
            display: flex;
            justify-content: center;
            align-items: center;
            width: 100px;
            height: 100px;
            position: relative;
        }

        .loader-square {
            position: absolute;
            width: 20px;
            height: 20px;
            border-radius: var(--radius-sm);
            background: var(--gradient-primary);
            animation: loaderAnimation 2s infinite ease-in-out;
        }

        .loader-square:nth-child(1) {
            top: 0;
            left: 0;
            animation-delay: 0s;
        }

        .loader-square:nth-child(2) {
            top: 0;
            right: 0;
            animation-delay: 0.25s;
        }

        .loader-square:nth-child(3) {
            bottom: 0;
            right: 0;
            animation-delay: 0.5s;
        }

        .loader-square:nth-child(4) {
            bottom: 0;
            left: 0;
            animation-delay: 0.75s;
        }

        .loader-square:nth-child(5) {
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            animation-delay: 1s;
        }

        @keyframes loaderAnimation {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(0.5); opacity: 0.5; }
        }

        /* Back to Top Button */
        .back-to-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 50px;
            height: 50px;
            border-radius: var(--radius-full);
            background: var(--gradient-primary);
            color: var(--white);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.25rem;
            box-shadow: var(--shadow-md);
            border: none;
            cursor: pointer;
            opacity: 0;
            visibility: hidden;
            transform: translateY(20px);
            transition: var(--transition-normal);
            z-index: 999;
        }

        .back-to-top.visible {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .back-to-top:hover {
            transform: translateY(-5px) scale(1.1);
            box-shadow: var(--shadow-lg);
        }

        /* Responsive Styles */
        @media (max-width: 1024px) {
            .hero-content {
                flex-direction: column;
                gap: 40px;
            }
            
            .hero-text {
                text-align: center;
                display: flex;
                flex-direction: column;
                align-items: center;
            }
            
            .hero-actions {
                justify-content: center;
            }
            
            .hero-stats {
                justify-content: center;
            }
            
            .image-wrapper {
                max-width: 600px;
                margin: 0 auto;
            }
            
            .contact-content {
                flex-direction: column;
            }
        }

        @media (max-width: 768px) {
            .section-title {
                font-size: 2rem;
            }
            
            .hero-title {
                font-size: 2.5rem;
            }
            
            .hero-actions {
                flex-direction: column;
                gap: 15px;
            }
            
            .nav {
                position: fixed;
                top: 0;
                left: 0;
                width: 100%;
                height: 100vh;
                background-color: var(--white);
                z-index: 1000;
                display: flex;
                align-items: center;
                justify-content: center;
                transform: translateX(100%);
                transition: var(--transition-normal);
            }
            
            .nav.active {
                transform: translateX(0);
            }
            
            .nav-list {
                flex-direction: column;
                align-items: center;
                gap: 30px;
            }
            
            .mobile-menu-toggle {
                display: flex;
            }
            
            .header-actions .btn-text {
                display: none;
            }
            
            .cta-card {
                flex-direction: column;
            }
            
            .cta-content {
                padding: 40px;
            }
            
            .products-tabs {
                padding: 30px 20px;
            }
        }

        @media (max-width: 480px) {
            section {
                padding: 60px 0;
            }
            
            .section-title {
                font-size: 1.75rem;
            }
            
            .hero-title {
                font-size: 2rem;
            }
            
            .hero-subtitle {
                font-size: 1.1rem;
            }
            
            .logo-text {
                display: none;
            }
            
            .footer-content {
                flex-direction: column;
                gap: 40px;
            }
            
            .footer-column {
                min-width: 100%;
            }
            
            .footer-bottom {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }
        }
    </style>
</head>
<body>
    <!-- Preloader -->
    <div class="preloader">
        <div class="loader">
            <div class="loader-square"></div>
            <div class="loader-square"></div>
            <div class="loader-square"></div>
            <div class="loader-square"></div>
            <div class="loader-square"></div>
        </div>
    </div>

    <!-- Back to Top Button -->
    <button class="back-to-top">
        <i class="fas fa-arrow-up"></i>
    </button>

    <!-- Header -->
    <header class="header">
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <a href="index.html">
                        <div class="logo-icon">DUT</div>
                        <span class="logo-text">Dickie Uganda Technologies</span>
                    </a>
                </div>
                <nav class="nav">
                    <ul class="nav-list">
                        <li class="nav-item"><a href="#products" class="nav-link">Products</a></li>
                        <li class="nav-item"><a href="#solutions" class="nav-link">Solutions</a></li>
                        <li class="nav-item"><a href="#industries" class="nav-link">Industries</a></li>
                        <li class="nav-item"><a href="#about" class="nav-link">About</a></li>
                        <li class="nav-item"><a href="#contact" class="nav-link">Contact</a></li>
                    </ul>
                </nav>
                <div class="header-actions">
                    <a href="#login" class="btn btn-text">Login</a>
                    <a href="#demo" class="btn btn-primary btn-sm">Get Demo</a>
                    <button class="mobile-menu-toggle">
                        <span class="menu-bar"></span>
                        <span class="menu-bar"></span>
                        <span class="menu-bar"></span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1 class="hero-title">
                        <span class="text-gradient">Digital Transformation</span>
                        <span>for Africa's Future</span>
                    </h1>
                    <p class="hero-subtitle">We build enterprise-grade software solutions that drive efficiency, innovation and growth for businesses across Africa.</p>
                    <div class="hero-actions">
                        <a href="#products" class="btn btn-primary btn-lg">
                            <span>Explore Solutions</span>
                            <i class="fas fa-arrow-right"></i>
                        </a>
                        <a href="#contact" class="btn btn-outline btn-lg">
                            <span>Talk to Experts</span>
                            <i class="fas fa-phone-alt"></i>
                        </a>
                    </div>
                    <div class="hero-stats">
                        <div class="stat-item">
                            <div class="stat-number" data-count="200">0</div>
                            <div class="stat-label">Clients</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-number" data-count="50">0</div>
                            <div class="stat-label">Team Members</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-number" data-count="15">0</div>
                            <div class="stat-label">Countries</div>
                        </div>
                    </div>
                </div>
                <div class="hero-image">
                    <div class="image-wrapper">
                        <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="African tech professionals" class="main-image">
                        <div class="image-card card-1">
                            <i class="fas fa-trophy"></i>
                            <div class="card-text">
                                <div>Top 10</div>
                                <div>Tech Company 2023</div>
                            </div>
                        </div>
                        <div class="image-card card-2">
                            <i class="fas fa-star"></i>
                            <div class="card-text">
                                <div>4.9/5</div>
                                <div>Customer Rating</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Clients Section -->
    <section class="clients-section">
        <div class="container">
            <p class="section-label">TRUSTED BY INNOVATORS</p>
            <div class="clients-slider swiper">
                <div class="swiper-wrapper">
                    <div class="client-logo swiper-slide">
                        <img src="https://via.placeholder.com/180x60/2962ff/ffffff?text=MTN" alt="MTN">
                    </div>
                    <div class="client-logo swiper-slide">
                        <img src="https://via.placeholder.com/180x60/ff6d00/ffffff?text=Airtel" alt="Airtel">
                    </div>
                    <div class="client-logo swiper-slide">
                        <img src="https://via.placeholder.com/180x60/00c853/ffffff?text=Stanbic" alt="Stanbic Bank">
                    </div>
                    <div class="client-logo swiper-slide">
                        <img src="https://via.placeholder.com/180x60/d50000/ffffff?text=UMEME" alt="UMEME">
                    </div>
                    <div class="client-logo swiper-slide">
                        <img src="https://via.placeholder.com/180x60/6200ea/ffffff?text=NSSF" alt="NSSF">
                    </div>
                    <div class="client-logo swiper-slide">
                        <img src="https://via.placeholder.com/180x60/2962ff/ffffff?text=Centenary" alt="Centenary Bank">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="products" class="products-section">
        <div class="container">
            <div class="section-header">
                <p class="section-label">OUR PRODUCTS</p>
                <h2 class="section-title">Comprehensive Software Solutions</h2>
                <p class="section-subtitle">Tailored platforms designed to address Africa's unique business challenges</p>
            </div>
            
            <div class="products-tabs">
                <div class="tabs-header">
                    <button class="tab-btn active" data-tab="business">Business</button>
                    <button class="tab-btn" data-tab="finance">Finance</button>
                    <button class="tab-btn" data-tab="healthcare">Healthcare</button>
                    <button class="tab-btn" data-tab="education">Education</button>
                </div>
                <div class="tabs-content">
                    <div class="tab-pane active" id="business">
                        <div class="products-grid">
                            <div class="product-card">
                                <div class="product-badge">Popular</div>
                                <div class="product-icon">
                                    <i class="fas fa-chart-network"></i>
                                </div>
                                <h3 class="product-title">Enterprise ERP</h3>
                                <p class="product-description">End-to-end business management with inventory, accounting, HR and CRM modules.</p>
                                <ul class="product-features">
                                    <li><i class="fas fa-check"></i> Real-time analytics</li>
                                    <li><i class="fas fa-check"></i> Multi-branch support</li>
                                    <li><i class="fas fa-check"></i> Mobile access</li>
                                </ul>
                                <a href="#" class="btn btn-outline btn-block">Explore Features</a>
                            </div>
                            
                            <div class="product-card">
                                <div class="product-icon">
                                    <i class="fas fa-warehouse"></i>
                                </div>
                                <h3 class="product-title">Supply Chain Pro</h3>
                                <p class="product-description">Optimize your logistics with intelligent inventory and distribution management.</p>
                                <ul class="product-features">
                                    <li><i class="fas fa-check"></i> Demand forecasting</li>
                                    <li><i class="fas fa-check"></i> Route optimization</li>
                                    <li><i class="fas fa-check"></i> Vendor portal</li>
                                </ul>
                                <a href="#" class="btn btn-outline btn-block">Explore Features</a>
                            </div>
                            
                            <div class="product-card">
                                <div class="product-icon">
                                    <i class="fas fa-users"></i>
                                </div>
                                <h3 class="product-title">HR Nexus</h3>
                                <p class="product-description">Complete human capital management with payroll, benefits and performance tools.</p>
                                <ul class="product-features">
                                    <li><i class="fas fa-check"></i> Automated payroll</li>
                                    <li><i class="fas fa-check"></i> Talent management</li>
                                    <li><i class="fas fa-check"></i> Compliance tracking</li>
                                </ul>
                                <a href="#" class="btn btn-outline btn-block">Explore Features</a>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Other tab panes would go here -->
                </div>
            </div>
            
            <div class="section-cta">
                <a href="#contact" class="btn btn-primary btn-lg">
                    <span>Request Custom Solution</span>
                    <i class="fas fa-arrow-right"></i>
                </a>
            </div>
        </div>
    </section>

    <!-- Solutions Section -->
    <section id="solutions" class="solutions-section">
        <div class="container">
            <div class="section-header">
                <p class="section-label">OUR EXPERTISE</p>
                <h2 class="section-title">Digital Transformation Services</h2>
                <p class="section-subtitle">We help businesses leverage technology to achieve their strategic goals</p>
            </div>
            
            <div class="solutions-grid">
                <div class="solution-card">
                    <div class="solution-icon">
                        <i class="fas fa-laptop-code"></i>
                    </div>
                    <h3 class="solution-title">Custom Software Development</h3>
                    <p class="solution-description">Tailored applications built to your exact specifications and business processes.</p>
                    <a href="#" class="btn btn-text">
                        <span>Learn more</span>
                        <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                
                <div class="solution-card">
                    <div class="solution-icon">
                        <i class="fas fa-mobile-alt"></i>
                    </div>
                    <h3 class="solution-title">Mobile App Development</h3>
                    <p class="solution-description">Cross-platform mobile solutions for iOS, Android and progressive web apps.</p>
                    <a href="#" class="btn btn-text">
                        <span>Learn more</span>
                        <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                
                <div class="solution-card">
                    <div class="solution-icon">
                        <i class="fas fa-cloud"></i>
                    </div>
                    <h3 class="solution-title">Cloud Solutions</h3>
                    <p class="solution-description">Secure, scalable cloud infrastructure and migration services.</p>
                    <a href="#" class="btn btn-text">
                        <span>Learn more</span>
                        <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                
                <div class="solution-card">
                    <div class="solution-icon">
                        <i class="fas fa-brain"></i>
                    </div>
                    <h3 class="solution-title">AI & Machine Learning</h3>
                    <p class="solution-description">Intelligent systems that learn from your data to drive better decisions.</p>
                    <a href="#" class="btn btn-text">
                        <span>Learn more</span>
                        <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                
                <div class="solution-card">
                    <div class="solution-icon">
                        <i class="fas fa-shield-alt"></i>
                    </div>
                    <h3 class="solution-title">Cybersecurity</h3>
                    <p class="solution-description">Comprehensive protection for your systems, data and infrastructure.</p>
                    <a href="#" class="btn btn-text">
                        <span>Learn more</span>
                        <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                
                <div class="solution-card">
                    <div class="solution-icon">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <h3 class="solution-title">Data Analytics</h3>
                    <p class="solution-description">Turn your data into actionable insights with powerful BI tools.</p>
                    <a href="#" class="btn btn-text">
                        <span>Learn more</span>
                        <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Industries Section -->
    <section id="industries" class="industries-section">
        <div class="container">
            <div class="section-header">
                <p class="section-label">INDUSTRY FOCUS</p>
                <h2 class="section-title">Specialized Solutions for Key Sectors</h2>
            </div>
            
            <div class="industries-slider swiper">
                <div class="swiper-wrapper">
                    <div class="industry-card swiper-slide">
                        <div class="industry-icon">
                            <i class="fas fa-university"></i>
                        </div>
                        <h3 class="industry-title">Banking & Finance</h3>
                        <p class="industry-description">Core banking, mobile money, agency banking and financial inclusion solutions.</p>
                        <a href="#" class="btn btn-text">
                            <span>View solutions</span>
                            <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>
                    
                    <div class="industry-card swiper-slide">
                        <div class="industry-icon">
                            <i class="fas fa-hospital"></i>
                        </div>
                        <h3 class="industry-title">Healthcare</h3>
                        <p class="industry-description">Hospital management, telemedicine, and health information systems.</p>
                        <a href="#" class="btn btn-text">
                            <span>View solutions</span>
                            <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>
                    
                    <div class="industry-card swiper-slide">
                        <div class="industry-icon">
                            <i class="fas fa-graduation-cap"></i>
                        </div>
                        <h3 class="industry-title">Education</h3>
                        <p class="industry-description">School management, e-learning platforms and education analytics.</p>
                        <a href="#" class="btn btn-text">
                            <span>View solutions</span>
                            <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>
                    
                    <div class="industry-card swiper-slide">
                        <div class="industry-icon">
                            <i class="fas fa-truck"></i>
                        </div>
                        <h3 class="industry-title">Logistics</h3>
                        <p class="industry-description">Fleet management, route optimization and supply chain visibility.</p>
                        <a href="#" class="btn btn-text">
                            <span>View solutions</span>
                            <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>
                    
                    <div class="industry-card swiper-slide">
                        <div class="industry-icon">
                            <i class="fas fa-shopping-bag"></i>
                        </div>
                        <h3 class="industry-title">Retail</h3>
                        <p class="industry-description">POS systems, inventory management and customer engagement.</p>
                        <a href="#" class="btn btn-text">
                            <span>View solutions</span>
                            <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>
                </div>
                <div class="swiper-pagination"></div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="testimonials-section">
        <div class="container">
            <div class="section-header">
                <p class="section-label">CLIENT SUCCESS</p>
                <h2 class="section-title">Trusted by Industry Leaders</h2>
            </div>
            
            <div class="testimonials-slider swiper">
                <div class="swiper-wrapper">
                    <div class="testimonial-card swiper-slide">
                        <div class="testimonial-content">
                            <div class="testimonial-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                            <p class="testimonial-text">"Dickie Uganda Technologies transformed our operations with their custom ERP solution. Our efficiency improved by 40% in just three months of implementation."</p>
                            <div class="testimonial-author">
                                <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Sarah K." class="author-avatar">
                                <div class="author-info">
                                    <h4 class="author-name">Sarah K.</h4>
                                    <p class="author-title">CEO, AgroFarm Uganda</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="testimonial-card swiper-slide">
                        <div class="testimonial-content">
                            <div class="testimonial-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                            <p class="testimonial-text">"The mobile banking platform developed by DUT has helped us reach unbanked populations in rural areas. Customer adoption exceeded our expectations by 35%."</p>
                            <div class="testimonial-author">
                                <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="John M." class="author-avatar">
                                <div class="author-info">
                                    <h4 class="author-name">John M.</h4>
                                    <p class="author-title">Head of Digital, Regional Bank</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="testimonial-card swiper-slide">
                        <div class="testimonial-content">
                            <div class="testimonial-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                            <p class="testimonial-text">"DUT HealthPro has streamlined our hospital operations, reducing patient wait times by 50% and improving record accuracy to nearly 100%."</p>
                            <div class="testimonial-author">
                                <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Dr. Amina N." class="author-avatar">
                                <div class="author-info">
                                    <h4 class="author-name">Dr. Amina N.</h4>
                                    <p class="author-title">Medical Director, City Hospital</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="swiper-pagination"></div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
        <div class="container">
            <div class="cta-card">
                <div class="cta-content">
                    <h2 class="cta-title">Ready to Transform Your Business?</h2>
                    <p class="cta-subtitle">Schedule a free consultation with our technology experts today.</p>
                    <a href="#contact" class="btn btn-light btn-lg">
                        <span>Get Started</span>
                        <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                <div class="cta-image">
                    <img src="https://images.unsplash.com/photo-1600880292203-757bb62b4baf?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Team meeting">
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact-section">
        <div class="container">
            <div class="section-header">
                <p class="section-label">CONTACT US</p>
                <h2 class="section-title">Let's Build Something Great</h2>
                <p class="section-subtitle">Get in touch with our team to discuss your digital transformation needs.</p>
            </div>
            
            <div class="contact-content">
                <div class="contact-info">
                    <div class="info-card">
                        <div class="info-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <h3 class="info-title">Our Headquarters</h3>
                        <p class="info-text">Plot 24, Nakasero Road<br>Kampala, Uganda</p>
                    </div>
                    
                    <div class="info-card">
                        <div class="info-icon">
                            <i class="fas fa-phone-alt"></i>
                        </div>
                        <h3 class="info-title">Phone</h3>
                        <p class="info-text">+256 700 123456<br>+256 312 123456</p>
                    </div>
                    
                    <div class="info-card">
                        <div class="info-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <h3 class="info-title">Email</h3>
                        <p class="info-text">info@dickieugtech.com<br>sales@dickieugtech.com</p>
                    </div>
                    
                    <div class="contact-social">
                        <h3 class="social-title">Follow Us</h3>
                        <div class="social-links">
                            <a href="#" class="social-link">
                                <i class="fab fa-twitter"></i>
                            </a>
                            <a href="#" class="social-link">
                                <i class="fab fa-linkedin-in"></i>
                            </a>
                            <a href="#" class="social-link">
                                <i class="fab fa-facebook-f"></i>
                            </a>
                            <a href="#" class="social-link">
                                <i class="fab fa-instagram"></i>
                            </a>
                        </div>
                    </div>
                </div>
                
                <div class="contact-form">
                    <form id="contactForm" class="modern-form">
                        <div class="form-group">
                            <label for="name">Full Name</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="email">Email Address</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="company">Company</label>
                            <input type="text" id="company" name="company">
                        </div>
                        
                        <div class="form-group">
                            <label for="service">Service Interest</label>
                            <select id="service" name="service">
                                <option value="">Select a service</option>
                                <option value="custom-software">Custom Software</option>
                                <option value="mobile-apps">Mobile Apps</option>
                                <option value="cloud-solutions">Cloud Solutions</option>
                                <option value="consulting">IT Consulting</option>
                                <option value="other">Other</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="message">How can we help?</label>
                            <textarea id="message" name="message" rows="5" required></textarea>
                        </div>
                        
                        <button type="submit" class="btn btn-primary btn-block">
                            <span>Send Message</span>
                            <i class="fas fa-paper-plane"></i>
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-brand">
                    <div class="logo">
                        <a href="index.html">
                            <div class="logo-icon">DUT</div>
                            <span class="logo-text">Dickie Uganda Technologies</span>
                        </a>
                    </div>
                    <p class="footer-text">Innovative software solutions powering Africa's digital transformation.</p>
                    <div class="footer-social">
                        <a href="#" class="social-link">
                            <i class="fab fa-twitter"></i>
                        </a>
                        <a href="#" class="social-link">
                            <i class="fab fa-linkedin-in"></i>
                        </a>
                        <a href="#" class="social-link">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="social-link">
                            <i class="fab fa-instagram"></i>
                        </a>
                    </div>
                </div>
                
                <div class="footer-links">
                    <div class="footer-column">
                        <h3 class="footer-title">Products</h3>
                        <ul class="footer-list">
                            <li><a href="#">Enterprise ERP</a></li>
                            <li><a href="#">Mobile Banking</a></li>
                            <li><a href="#">HealthPro</a></li>
                            <li><a href="#">EduTrack</a></li>
                            <li><a href="#">All Products</a></li>
                        </ul>
                    </div>
                    
                    <div class="footer-column">
                        <h3 class="footer-title">Services</h3>
                        <ul class="footer-list">
                            <li><a href="#">Custom Development</a></li>
                            <li><a href="#">Cloud Solutions</a></li>
                            <li><a href="#">Digital Transformation</a></li>
                            <li><a href="#">IT Consulting</a></li>
                            <li><a href="#">Support & Maintenance</a></li>
                        </ul>
                    </div>
                    
                    <div class="footer-column">
                        <h3 class="footer-title">Company</h3>
                        <ul class="footer-list">
                            <li><a href="#about">About Us</a></li>
                            <li><a href="#">Careers</a></li>
                            <li><a href="#">Case Studies</a></li>
                            <li><a href="#">Blog</a></li>
                            <li><a href="#contact">Contact</a></li>
                        </ul>
                    </div>
                    
                    <div class="footer-column">
                        <h3 class="footer-title">Legal</h3>
                        <ul class="footer-list">
                            <li><a href="#">Privacy Policy</a></li>
                            <li><a href="#">Terms of Service</a></li>
                            <li><a href="#">Security</a></li>
                            <li><a href="#">GDPR Compliance</a></li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p class="copyright">&copy; 2023 Dickie Uganda Technologies. All rights reserved.</p>
                <div class="footer-actions">
                    <a href="#" class="footer-link">Sitemap</a>
                    <a href="#" class="footer-link">Accessibility</a>
                </div>
            </div>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/swiper@9/swiper-bundle.min.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Preloader
            const preloader = document.querySelector('.preloader');
            if (preloader) {
                setTimeout(() => {
                    preloader.classList.add('fade-out');
                    setTimeout(() => {
                        preloader.style.display = 'none';
                    }, 500);
                }, 1000);
            }

            // Mobile Menu Toggle
            const mobileMenuToggle = document.querySelector('.mobile-menu-toggle');
            const nav = document.querySelector('.nav');
            if (mobileMenuToggle && nav) {
                mobileMenuToggle.addEventListener('click', function() {
                    this.classList.toggle('active');
                    nav.classList.toggle('active');
                    document.body.classList.toggle('no-scroll');
                });
            }

            // Close mobile menu when clicking on a link
            const navLinks = document.querySelectorAll('.nav-link');
            navLinks.forEach(link => {
                link.addEventListener('click', function() {
                    if (nav.classList.contains('active')) {
                        mobileMenuToggle.classList.remove('active');
                        nav.classList.remove('active');
                        document.body.classList.remove('no-scroll');
                    }
                });
            });

            // Header scroll effect
            const header = document.querySelector('.header');
            if (header) {
                window.addEventListener('scroll', function() {
                    if (window.scrollY > 50) {
                        header.classList.add('scrolled');
                    } else {
                        header.classList.remove('scrolled');
                    }
                });
            }

            // Back to top button
            const backToTopBtn = document.querySelector('.back-to-top');
            if (backToTopBtn) {
                window.addEventListener('scroll', function() {
                    if (window.scrollY > 300) {
                        backToTopBtn.classList.add('visible');
                    } else {
                        backToTopBtn.classList.remove('visible');
                    }
                });

                backToTopBtn.addEventListener('click', function() {
                    window.scrollTo({
                        top: 0,
                        behavior: 'smooth'
                    });
                });
            }

            // Animate numbers in hero stats
            const statNumbers = document.querySelectorAll('.stat-number');
            if (statNumbers.length > 0) {
                const observer = new IntersectionObserver((entries) => {
                    entries.forEach(entry => {
                        if (entry.isIntersecting) {
                            animateValue(entry.target, 0, parseInt(entry.target.getAttribute('data-count')), 1500);
                            observer.unobserve(entry.target);
                        }
                    });
                }, { threshold: 0.5 });

                statNumbers.forEach(number => {
                    observer.observe(number);
                });

                function animateValue(obj, start, end, duration) {
                    let startTimestamp = null;
                    const step = (timestamp) => {
                        if (!startTimestamp) startTimestamp = timestamp;
                        const progress = Math.min((timestamp - startTimestamp) / duration, 1);
                        obj.innerHTML = Math.floor(progress * (end - start) + start);
                        if (progress < 1) {
                            window.requestAnimationFrame(step);
                        }
                    };
                    window.requestAnimationFrame(step);
                }
            }

            // Initialize Swiper sliders
            const clientsSlider = new Swiper('.clients-slider', {
                slidesPerView: 2,
                spaceBetween: 30,
                loop: true,
                autoplay: {
                    delay: 2500,
                    disableOnInteraction: false,
                },
                breakpoints: {
                    640: {
                        slidesPerView: 3,
                    },
                    768: {
                        slidesPerView: 4,
                    },
                    1024: {
                        slidesPerView: 5,
                    },
                }
            });

            const industriesSlider = new Swiper('.industries-slider', {
                slidesPerView: 1,
                spaceBetween: 20,
                pagination: {
                    el: '.swiper-pagination',
                    clickable: true,
                },
                breakpoints: {
                    640: {
                        slidesPerView: 2,
                    },
                    1024: {
                        slidesPerView: 3,
                    },
                }
            });

            const testimonialsSlider = new Swiper('.testimonials-slider', {
                slidesPerView: 1,
                spaceBetween: 30,
                pagination: {
                    el: '.swiper-pagination',
                    clickable: true,
                },
                breakpoints: {
                    768: {
                        slidesPerView: 2,
                    },
                }
            });

            // Product tabs
            const tabBtns = document.querySelectorAll('.tab-btn');
            const tabPanes = document.querySelectorAll('.tab-pane');
            if (tabBtns.length > 0 && tabPanes.length > 0) {
                tabBtns.forEach(btn => {
                    btn.addEventListener('click', function() {
                        const tabId = this.getAttribute('data-tab');
                        
                        // Update active tab button
                        tabBtns.forEach(btn => btn.classList.remove('active'));
                        this.classList.add('active');
                        
                        // Update active tab pane
                        tabPanes.forEach(pane => pane.classList.remove('active'));
                        document.getElementById(tabId).classList.add('active');
                    });
                });
            }

            // Form submission
            const contactForm = document.getElementById('contactForm');
            if (contactForm) {
                contactForm.addEventListener('submit', function(e) {
                    e.preventDefault();
                    
                    // Get form values
                    const formData = new FormData(this);
                    const data = Object.fromEntries(formData);
                    
                    // Here you would typically send the data to your server
                    console.log('Form submitted:', data);
                    
                    // Show success message
                    alert('Thank you for your message! We will get back to you soon.');
                    this.reset();
                });
            }

            // Smooth scrolling for anchor links
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    if (targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if (targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 80,
                            behavior: 'smooth'
                        });
                    }
                });
            });

            // Add animation to elements when they come into view
            const animateOnScroll = function() {
                const elements = document.querySelectorAll('.product-card, .solution-card, .industry-card, .testimonial-card');
                
                elements.forEach(element => {
                    const elementPosition = element.getBoundingClientRect().top;
                    const windowHeight = window.innerHeight;
                    
                    if (elementPosition < windowHeight - 100) {
                        element.classList.add('animate');
                    }
                });
            };

            window.addEventListener('scroll', animateOnScroll);
            animateOnScroll(); // Run once on page load
        });
    </script>
</body>
</html>      
