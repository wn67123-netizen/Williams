<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Williams Auto — Premium Pre-Owned Vehicles</title>
  <style>
    /* === Base Styles === */
    :root {
      --primary: #1e3a8a; /* Deep blue */
      --light-blue: #dbeafe;
      --white: #ffffff;
      --light-gray: #f9fafb;
      --text: #1f2937;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: var(--white);
      color: var(--text);
    }

    .container {
      width: 90%;
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 1rem;
    }

    /* === Header === */
    header {
      background-color: var(--primary);
      color: var(--white);
      padding: 1rem 0;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .header-content {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-size: 1.8rem;
      font-weight: bold;
    }

    .logo span {
      color: #60a5fa;
    }

    nav a {
      color: var(--white);
      text-decoration: none;
      margin-left: 1.5rem;
      font-weight: 500;
    }

    /* === Hero Section === */
    .hero {
      background: linear-gradient(rgba(30, 58, 138, 0.85), rgba(30, 58, 138, 0.9)), url('https://images.unsplash.com/photo-1494976388531-d1058494cdd8?ixlib=rb-4.0.3') no-repeat center center/cover;
      height: 70vh;
      display: flex;
      align-items: center;
      color: var(--white);
      text-align: center;
    }

    .hero h1 {
      font-size: 3rem;
      margin-bottom: 1rem;
    }

    .hero p {
      font-size: 1.2rem;
      max-width: 700px;
      margin: 0 auto 2rem;
    }

    .btn {
      display: inline-block;
      background-color: var(--white);
      color: var(--primary);
      padding: 0.75rem 1.5rem;
      border-radius: 4px;
      text-decoration: none;
      font-weight: bold;
      transition: background 0.3s;
    }

    .btn:hover {
      background-color: #f1f5f9;
    }

    /* === Inventory Section === */
    .section {
      padding: 4rem 0;
    }

    .section-title {
      text-align: center;
      margin-bottom: 2.5rem;
      font-size: 2.2rem;
      color: var(--primary);
    }

    .filters {
      display: flex;
      justify-content: center;
      gap: 1rem;
      margin-bottom: 2rem;
      flex-wrap: wrap;
    }

    .filter-btn {
      padding: 0.5rem 1rem;
      background: var(--light-blue);
      border: none;
      border-radius: 4px;
      cursor: pointer;
      font-weight: 500;
      transition: background 0.2s;
    }

    .filter-btn:hover, .filter-btn.active {
      background: var(--primary);
      color: white;
    }

    .cars-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 2rem;
    }

    .car-card {
      background: var(--white);
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }

    .car-card:hover {
      transform: translateY(-5px);
    }

    .car-img {
      width: 100%;
      height: 180px;
      object-fit: cover;
    }

    .car-info {
      padding: 1.25rem;
    }

    .car-title {
      font-size: 1.25rem;
      margin-bottom: 0.5rem;
      color: var(--primary);
    }

    .car-price {
      font-size: 1.4rem;
      font-weight: bold;
      color: #0d9488;
      margin: 0.5rem 0;
    }

    .car-specs {
      display: flex;
      justify-content: space-between;
      color: #6b7280;
      font-size: 0.9rem;
      margin-top: 0.5rem;
    }

    /* === Contact Section === */
    .contact {
      background-color: var(--light-gray);
    }

    .contact-form {
      max-width: 600px;
      margin: 0 auto;
    }

    .form-group {
      margin-bottom: 1.25rem;
    }

    .form-group label {
      display: block;
      margin-bottom: 0.5rem;
      font-weight: 500;
    }

    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 0.75rem;
      border: 1px solid #d1d5db;
      border-radius: 4px;
      font-size: 1rem;
    }

    textarea {
      height: 120px;
      resize: vertical;
    }

    /* === Footer === */
    footer {
      background: var(--primary);
      color: var(--white);
      text-align: center;
      padding: 2rem 0;
    }

    /* === Responsive === */
    @media (max-width: 768px) {
      .header-content {
        flex-direction: column;
        gap: 1rem;
      }

      nav a {
        margin: 0 0.75rem;
      }

      .hero h1 {
        font-size: 2.2rem;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="container header-content">
      <div class="logo">Williams<span>Auto</span></div>
      <nav>
        <a href="#inventory">Inventory</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <div class="container">
      <h1>Find Your Dream Car Today</h1>
      <p>Williams Auto offers premium pre-owned vehicles with transparent pricing, quality inspections, and unbeatable service.</p>
      <a href="#inventory" class="btn">Browse Inventory</a>
    </div>
  </section>

  <!-- Inventory Section -->
  <section id="inventory" class="section">
    <div class="container">
      <h2 class="section-title">Our Inventory</h2>

      <div class="filters">
        <button class="filter-btn active" data-filter="all">All Cars</button>
        <button class="filter-btn" data-filter="sedan">Sedan</button>
        <button class="filter-btn" data-filter="suv">SUV</button>
        <button class="filter-btn" data-filter="truck">Truck</button>
        <button class="filter-btn" data-filter="luxury">Luxury</button>
      </div>

      <div class="cars-grid" id="cars-container">
        <!-- Cars will be inserted here by JavaScript -->
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="section contact">
    <div class="container">
      <h2 class="section-title">Contact Us</h2>
      <form class="contact-form" id="contactForm">
        <div class="form-group">
          <label for="name">Full Name</label>
          <input type="text" id="name" required />
        </div>
        <div class="form-group">
          <label for="email">Email</label>
          <input type="email" id="email" required />
        </div>
        <div class="form-group">
          <label for="phone">Phone (Optional)</label>
          <input type="tel" id="phone" />
        </div>
        <div class="form-group">
          <label for="message">Message (e.g., car interest, question)</label>
          <textarea id="message" required></textarea>
        </div>
        <button type="submit" class="btn">Send Message</button>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <div class="container">
      <p>&copy; 2026 Williams Auto. All rights reserved.</p>
      <p>Quality Cars • Honest Prices • Trusted Service</p>
    </div>
  </footer>

  <script>
    // Sample car data (in a real app, this would come from a database/API)
    const cars = [
      { id: 1, make: "Toyota", model: "Camry", year: 2023, price: 24999, type: "sedan", img: "https://images.unsplash.com/photo-1542362567-b07e54358753?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" },
      { id: 2, make: "Ford", model: "F-150", year: 2022, price: 38500, type: "truck", img: "https://images.unsplash.com/photo-1593692909680-56814be4f9d6?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" },
      { id: 3, make: "Honda", model: "CR-V", year: 2024, price: 31999, type: "suv", img: "https://images.unsplash.com/photo-1503376780353-7e6692767b70?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" },
      { id: 4, make: "BMW", model: "X5", year: 2023, price: 58999, type: "luxury", img: "https://images.unsplash.com/photo-1552519507-da3b142c6e3d?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" },
      { id: 5, make: "Chevrolet", model: "Malibu", year: 2022, price: 21500, type: "sedan", img: "https://images.unsplash.com/photo-1549391008-c7d9396aa3d0?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" },
      { id: 6, make: "Jeep", model: "Grand Cherokee", year: 2023, price: 42999, type: "suv", img: "https://images.unsplash.com/photo-1580273916550-e323be2ae537?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" }
    ];

    // Render cars
    function renderCars(carList) {
      const container = document.getElementById('cars-container');
      container.innerHTML = '';
      carList.forEach(car => {
        const card = document.createElement('div');
        card.className = 'car-card';
        card.innerHTML = `
          <img src="${car.img}" alt="${car.make} ${car.model}" class="car-img">
          <div class="car-info">
            <h3 class="car-title">${car.year} ${car.make} ${car.model}</h3>
            <p class="car-price">$${car.price.toLocaleString()}</p>
            <div class="car-specs">
              <span>Type: ${car.type.charAt(0).toUpperCase() + car.type.slice(1)}</span>
            </div>
          </div>
        `;
        container.appendChild(card);
      });
    }

    // Filter cars
    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        // Update active button
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');

        const filter = btn.dataset.filter;
        if (filter === 'all') {
          renderCars(cars);
        } else {
          renderCars(cars.filter(car => car.type === filter));
        }
      });
    });

    // Handle form submission
    document.getElementById('contactForm').addEventListener('submit', function(e) {
      e.preventDefault();
      alert('Thank you! We’ll contact you soon about your inquiry.');
      this.reset();
    });

    // Initial render
    renderCars(cars);
  </script>

</body>
</html>

