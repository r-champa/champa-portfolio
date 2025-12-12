<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Bootstrap demo</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet"
        integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
</head>

<body>
    <h4 class="text-center bg-danger-subtle">COFFEE SHIPS FREE - 3-5 BUSINESS DAYS <br>

Free shipping on all other orders when you spend $50+</h4>
<!-- navber -->
    <nav class="navbar navbar-expand-lg bg-body-tertiary bg-danger-subtle">
        <div class="container-fluid">
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarTogglerDemo01"
                aria-controls="navbarTogglerDemo01" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarTogglerDemo01">
                <a class="navbar-brand" href="#">Coffee Sky House</a>
                <ul class="navbar-nav me-auto mb-2 mb-lg-0">
                    <li>Home</li>
                    <li>Coffee</li>
                  
                    <li>About Us</li>
                    <li>Contact</li>
                </ul>
                <form class="d-flex" role="search">
                    <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search" />
                    <button class="btn btn-outline-success" type="submit">Search</button>
                </form>
            </div>
        </div>
    </nav>

<div class="fs-1 text-center">
    <p>FRESH SPECIALTY COFFEE<br>

Your self-care routine starts with <br>
 cafe meggo coffee</p>
</div>
<!-- Cards -->
<section class="d-flex mt-4 p-4 gap-4 bg-danger-subtle">
    <div class="card" style="width: 18rem;">
  <div class="card-body">
    <h1 class="card-title">Holiday gifts for <br>
         coffee lovers</h1>

    <a href="#" class="btn btn-primary bg-primary">Explore gifts</a>
  </div>
</div>
<div class="card" style="width: 18rem;">
  <img src="images/Cafe_Meggo_Espresso_Martini_Gift_Lovers_Set_300x300.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <p class="card-text"> <b>Espresso martini lovers gift sets <br>
    74.99$</b></p>
  </div>
</div>
<div class="card" style="width: 18rem;">
  <img src="images/DSC09547_300x300.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <p class="card-text"> <b>Coffee sampler pack <br>
    $12.95</b></p>
  </div>
</div>

</section>

<!--Testimonials-->
<section class="py-5 bg-light">
  <div class="container">
    <h2 class="text-center mb-5 fw-bold">What Our Customers Say</h2>

    <div class="row g-4">

      <!-- Review 1 -->
      <div class="col-md-4">
        <div class="card p-4 text-center">
          <img src="https://i.pravatar.cc/100?img=12" class="rounded-circle mx-auto mb-3" alt="client">
          <h5 class="fw-bold">Emily Carter</h5>
          <p class="text-muted">"The best coffee in town! The latte was creamy and perfect."</p>
        </div>
      </div>

      <!-- Review 2 -->
      <div class="col-md-4">
        <div class="card p-4 text-center">
          <img src="https://i.pravatar.cc/100?img=32" class="rounded-circle mx-auto mb-3" alt="client">
          <h5 class="fw-bold">James Wilson</h5>
          <p class="text-muted">"Amazing ambiance. A perfect place to work and relax."</p>
        </div>
      </div>

     
  <!-- Contact Form -->
      <div class="col-md-6">
        <div class="card p-4">
          <form>
            <div class="mb-3">
              <label class="form-label">Your Name</label>
              <input type="text" class="form-control" placeholder="Enter your name">
            </div>

            <div class="mb-3">
              <label class="form-label">Email Address</label>
              <input type="email" class="form-control" placeholder="Enter your email">
            </div>

            <div class="mb-3">
              <label class="form-label">Message</label>
              <textarea class="form-control" rows="5" placeholder="Write your message..."></textarea>
            </div>

            <button class="btn btn-dark w-100">Send Message</button>
          </form>
        </div>
      </div>

<!-- Hero Section -->
<section class="bg-dark text-white d-flex align-items-center" style="height: 100vh;">
  <div class="container text-center">
    <h1 class="display-3 fw-bold">Welcome to Coffee Sky House</h1>
    <p class="lead mt-3">
      Freshly brewed coffee, cozy vibes & the perfect place to relax.
    </p>

    <a href="#menu" class="btn btn-warning btn-lg mt-4">Explore Menu</a>
  </div>
</section>

<!-- Footer Section -->
<footer class="bg-dark text-white pt-5 pb-3">
  <div class="container">
    <div class="row">

      <!-- About -->
      <div class="col-md-4 mb-4">
        <h5 class="fw-bold">Coffee Sky</h5>
        <p class="mt-2">
          Freshly brewed coffee & cozy vibes. Your perfect hangout spot!
        </p>
      </div>

      <!-- Quick Links -->
      <div class="col-md-4 mb-4">
        <h5 class="fw-bold">Quick Links</h5>
        <ul class="list-unstyled mt-2">
          <li><a href="#" class="text-white text-decoration-none d-block mb-1">Home</a></li>
          <li><a href="#" class="text-white text-decoration-none d-block mb-1">Menu</a></li>
          <li><a href="#" class="text-white text-decoration-none d-block mb-1">About Us</a></li>
          <li><a href="#" class="text-white text-decoration-none d-block mb-1">Contact</a></li>
        </ul>
      </div>

      <!-- Contact Info -->
      <div class="col-md-4 mb-4">
        <h5 class="fw-bold">Contact Info</h5>
        <p class="mt-2 mb-1">📍 123 Coffee Street, Dhaka, Bangladesh</p>
        <p class="mb-1">📞 +880 1234 567 890</p>
        <p class="mb-1">📧 info@coffeesky.com</p>
      </div>

    </div>

    <hr class="border-light">
    <p class="text-center mb-0">© 2025 Coffee Haven. All Rights Reserved.</p>
  </div>
</footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
        integrity="sha384-FKyoEForCGlyvwx9Hj09JcYn3nv7wiPVlz7YYwJrWVcXK/BmnVDxM+D2scQbITxI"
        crossorigin="anonymous"></script>
</body>

</html>
