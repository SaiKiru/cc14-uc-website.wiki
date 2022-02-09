__Note__:
This is not yet finished.


# Navigation Bar
```html
<nav class="navbar navbar-expand-lg navbar-light bg-primary">
    <div class="container-fluid">
      <a class="navbar-brand" href="/index.html"><img src="/img/uc-logo.png" height="90"></a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navBar"
        aria-expanded="false" aria-controls="#navBar">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navBar">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item px-3"><a class="nav-link active" href="">About</a></li>
          <li class="nav-item px-3"><a class="nav-link active" href="">Enrollment</a></li>
          <li class="nav-item px-3"><a class="nav-link active" href="">Academics</a></li>
          <li class="nav-item px-3"><a class="nav-link active" href="">Research</a></li>
          <li class="nav-item px-3"><a class="nav-link active" href="">International</a></li>
          <li class="nav-item px-3"><a class="nav-link active" href="">Alumni</a></li>
          <li class="nav-item px-3"><a class="nav-link active" href="">Campus Life</a></li>
        </ul>
      </div>
    </div>
  </nav>
```

# Full-width Navigation Dropdowns
```html
<li class="nav-item dropdown px-3 position-static">
  <a class="nav-link text-light active" href="#" data-bs-toggle="dropdown">
    <!-- Navigation Item Label -->
  </a>

  <div class="dropdown-menu w-100 m-0 p-4 bg-light border-0 rounded-0 rounded-bottom shadow">
    <!-- Dropdown Contents -->
  </div>
</li>
```