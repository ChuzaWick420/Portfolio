# Templates

## Head
```
  <meta charset="utf-8" />
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <link rel="shortcut icon" type="image/png" href="assets/favicon.png" />

  <!-- TODO: put here your site title -->
  <title>ChuzaWick420 | Software Engineer</title>
  <!-- TODO: add some coding keywords below - e.g: (javascript, yourusername, etc) -->
  <meta name="keywords" content="ChuzaWick420, Muhammad Zaid, skill, embedded, games, developer, mathematics" />
  <!-- TODO: improve your SEO by adding a small description of you -->
  <meta name="description"
    content="A Software Engineer, building tools to solve real world problems using mathematics and computers." />

  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/simple-icons-font@v16/font/simple-icons.min.css">
  <link rel="stylesheet" href="styles.scss" />
  <script defer src="https://unpkg.com/scrollreveal@4.0.0/dist/scrollreveal.min.js"></script>

  <!-- TODO: remove the below script once you finish your portfolio -->
  <script async defer src="https://buttons.github.io/buttons.js"></script>
```

## Hero
```
  <!-- NOTE: **** Hero Section **** -->
  <section id="hero" class="jumbotron">
    <div class="container">
      <h1 class="hero-title load-hidden">
        Need something technical, written, documented, or automated?
        <br />
        <span class="text-color-main"></span> can help.
      </h1>
      <p class="hero-cta load-hidden">
        <a rel="noreferrer" class="cta-btn cta-btn--hero" href="#about">Know more</a>
      </p>
    </div>
  </section>
  <!-- /END Hero Section -->
```


## About me
```
  <!-- NOTE: **** About Section **** -->
  <section id="about">
    <div class="container">
      <h2 class="section-title load-hidden">About me</h2>
      <div class="row about-wrapper">
        <div class="col-md-6 col-sm-12">
          <div class="about-wrapper__image load-hidden">
            <img alt="Profile Image" class="img-fluid rounded shadow-lg" height="auto" width="300px"
              src="" alt="Profile Image" />
          </div>
        </div>
        <div class="col-md-6 col-sm-12">
          <div class="about-wrapper__info load-hidden">
            <p class="about-wrapper__info-text">
            </p>
            <!-- <p class="about-wrapper__info-text"> -->
            <!--   I am a generalist who likes to delve into nerdy things and put them to use. -->
            <!-- </p> -->
            <span class="d-flex mt-3">
              <a rel="noreferrer" target="_blank" class="cta-btn cta-btn--resume" href="">
                View Resume
              </a>
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
  <!-- /END About Section -->
```

## Projects

```
        <!-- NOTE: each .row is a project -->
        <div class="row">
          <div class="col-lg-4 col-sm-12">
            <div class="project-wrapper__text load-hidden">
              <h3 class="project-wrapper__text-title"></h3>
              <div>
                <p class="mb-4">
                  Developed Tools
                </p>
              </div>
              <a rel="noreferrer" target="_self" class="cta-btn cta-btn--hero" href="">
                Take a look
              </a>
            </div>
          </div>
          <div class="col-lg-8 col-sm-12">
            <div class="project-wrapper__image load-hidden">
              <a rel="noreferrer" href="" target="_blank">
                <div data-tilt data-tilt-max="4" data-tilt-glare="true" data-tilt-max-glare="0.5"
                  class="thumbnail rounded js-tilt">
                  <img alt="Project Image" class="img-fluid" src="" />
                </div>
              </a>
            </div>
          </div>
        </div>
```


## Call to Action
## Footer

```
  <!-- NOTE: **** Footer Section **** -->
  <footer class="footer navbar-static-bottom">
    <div class="container">
      <a rel="noreferrer" href="#top" class="back-to-top">
        <i class="fa fa-angle-up fa-2x" aria-hidden="true"></i>
      </a>
      <div class="social-links">
        <a rel="noreferrer" href="" target="_blank">
          <i class=""></i>
        </a>
      </div>

      <hr />

      <!-- NOTE: if you want to give me some credit, it will be huge for me! if not, put your data on it -->
      <p class="footer__text">
        © 2021 - Template developed by
        <a rel="noreferrer" href="https://github.com/cobiwave" target="_blank">Jacobo Martínez</a>
      </p>

    </div>
  </footer>
  <!-- /END Footer Section -->
```

# Content

## Projects
- Notes Publisher
    - Content: An automated personal knowledge-base pipeline that converts Markdown notes written in Obsidian into a published static website using MkDocs, Python, YAML and LaTeX with an automated backup workflow using Google Drive, GitHub, and GitLab to provide redundant storage and reduce risk of data loss from hardware or power failures.
    - Title: Notes Publisher
    - Link: 
        - https://chuzawick420.github.io/notes_publisher/
        - https://github.com/ChuzaWick420/notes_publisher
- Memory Mazy
    - Content: A puzzle game engine in Python using a layered architecture, applying the Observer and Strategy design patterns to decouple game logic (event & input handling with time slicing) from the UI (made with Pygame), resources (data structures and algorithms to operate on them) and persistent data (a JSON and SQLite-backed database to store game state and user data).
    - Title: Memory Maze - Human vs AI Pathfinding Game
    - Link: https://github.com/ChuzaWick420/FYP_AI_Based_Puzzle_Game
- Ray Tracer
    - Content: A multi-threaded ray tracing renderer in C++ that distributes pixel computation across a configurable number of threads, shows the result on a SFML window and saves it in a PNG file. Renderer has a JSON-driven configuration system covering four parameter groups — scene objects (size, color, material, position), camera (position, orientation, focal length), image output (dimensions, samples per pixel), and thread count — so scenes can be re-rendered without touching code.
    - Title: Ray Tracing
    - Link: https://github.com/ChuzaWick420/rayTracing
- Resume Template
    - Content: A JSON driven ATS friendly resume template, written in typst with control over content, fonts and colors.
    - Title: ATS Friendly Resume Template
    - Link: https://github.com/ChuzaWick420/resume_template


## Links
- https://www.instagram.com/chuzawick420/
- https://devpost.com/ChuzaWick420
- https://monkeytype.com/profile/ChuzaWick420
- https://www.linkedin.com/in/MuhammadZaid1735/
- https://github.com/ChuzaWick420
- https://www.patreon.com/c/ChuzaWick420
- https://www.fiverr.com/chuzawick420
- https://www.freelancer.com/u/ChuzaWick420
- https://gitlab.com/ChuzaWick420
- https://www.facebook.com/profile.php?id=100087807815637
- https://www.pinterest.com/ChuzaWick420/
- https://www.artstation.com/chuzawick420
- https://www.curseforge.com/members/chuzawick420/projects
- https://modrinth.com/user/ChuzaWick420
- https://www.reddit.com/user/ChuzaWick420/
