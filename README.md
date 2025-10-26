# eymen
pro-portfolio/
│
├── index.html
├── style.css
└── script.js
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Benim Portföyüm</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <div class="container">
      <h1>👋 Merhaba, Ben <span class="highlight">Senin Adın</span></h1>
      <p>Front-End Geliştirici • Web Tasarımcısı</p>
      <button id="theme-toggle">🌙 Tema Değiştir</button>
      <nav>
        <a href="#about">Hakkımda</a>
        <a href="#projects">Projeler</a>
        <a href="#contact">İletişim</a>
      </nav>
    </div>
  </header>

  <section id="about" class="fade-in">
    <h2>Hakkımda</h2>
    <p>Merhaba! Web geliştirme ve tasarım alanında tutkuluyum. Modern, hızlı ve kullanıcı dostu siteler yapmayı seviyorum. HTML, CSS, JavaScript ve React ile projeler geliştiriyorum.</p>
  </section>

  <section id="projects" class="fade-in">
    <h2>Projelerim</h2>
    <div class="project-grid">
      <div class="project">
        <h3>💼 Portföy Sitesi</h3>
        <p>Kişisel tanıtım sitesi (HTML, CSS, JS)</p>
        <a href="#">Projeye Git</a>
      </div>
      <div class="project">
        <h3>🛍️ Mini E-Ticaret</h3>
        <p>Basit alışveriş sepeti uygulaması (React)</p>
        <a href="#">Projeye Git</a>
      </div>
      <div class="project">
        <h3>📅 Takvim Uygulaması</h3>
        <p>JavaScript ile dinamik etkinlik planlayıcı</p>
        <a href="#">Projeye Git</a>
      </div>
    </div>
  </section>

  <section id="contact" class="fade-in">
    <h2>İletişim</h2>
    <p>Bana ulaşmak istersen <a href="mailto:ornekmail@gmail.com">e-posta gönder</a> veya formu doldur:</p>
    <form action="https://formspree.io/f/your-form-id" method="POST">
      <input type="text" name="name" placeholder="Adın" required>
      <input type="email" name="email" placeholder="E-posta" required>
      <textarea name="message" placeholder="Mesajın" required></textarea>
      <button type="submit">Gönder</button>
    </form>
  </section>

  <footer>
    <p>© 2025 Senin Adın | Geliştirildi 💙 ile</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
:root {
  --bg-color: #f4f4f4;
  --text-color: #222;
  --accent: #00bcd4;
  --header-bg: #1e1e2f;
}

body.dark {
  --bg-color: #121212;
  --text-color: #eee;
  --header-bg: #222;
  --accent: #00e5ff;
}

body {
  font-family: 'Segoe UI', sans-serif;
  margin: 0;
  background: var(--bg-color);
  color: var(--text-color);
  transition: background 0.3s, color 0.3s;
}

header {
  background: var(--header-bg);
  color: white;
  text-align: center;
  padding: 60px 20px;
}

header .highlight {
  color: var(--accent);
}

#theme-toggle {
  margin-top: 15px;
  padding: 8px 15px;
  border: none;
  background: var(--accent);
  color: white;
  border-radius: 5px;
  cursor: pointer;
}

nav a {
  color: white;
  margin: 0 12px;
  text-decoration: none;
  font-weight: 500;
}

section {
  padding: 60px 20px;
  max-width: 900px;
  margin: auto;
}

.project-grid {
  display: grid;
  gap: 20px;
}

.project {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

body.dark .project {
  background: #1e1e1e;
}

.project:hover {
  transform: translateY(-5px);
}

form input, form textarea {
  width: 100%;
  margin: 10px 0;
  padding: 10px;
  border-radius: 6px;
  border: 1px solid #ccc;
}

button {
  background: var(--accent);
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}

footer {
  text-align: center;
  padding: 30px;
  background: var(--header-bg);
  color: white;
  margin-top: 40px;
}

/* Fade-in animasyonu */
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  animation: fadeIn 1s forwards;
}

@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (min-width: 600px) {
  .project-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (min-width: 900px) {
  .project-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
// 🌗 Tema Değiştirici
const themeToggle = document.getElementById('theme-toggle');
themeToggle.addEventListener('click', () => {
  document.body.classList.toggle('dark');
  themeToggle.textContent = document.body.classList.contains('dark') ? '☀️ Işık Modu' : '🌙 Karanlık Mod';
});

// 💫 Fade-in animasyonu için
const faders = document.querySelectorAll('.fade-in');
const appearOptions = { threshold: 0.3 };
const appearOnScroll = new IntersectionObserver(function(entries, observer) {
  entries.forEach(entry => {
    if (!entry.isIntersecting) return;
    entry.target.classList.add('appear');
    observer.unobserve(entry.target);
  });
}, appearOptions);

faders.forEach(fader => appearOnScroll.observe(fader));
