import React, { useState, useEffect } from 'react';

function App() {
  const [activeTab, setActiveTab] = useState('home');

  // JavaScript: Mushakbozlik effekti (Fireworks)
  useEffect(() => {
    const createFirework = () => {
      const firework = document.createElement('div');
      firework.className = 'firework';
      firework.style.left = Math.random() * 100 + 'vw';
      firework.style.top = Math.random() * 60 + 'vh';
      firework.style.backgroundColor = `hsl(${Math.random() * 360}, 100%, 60%)`;
      document.getElementById('fireworks-container').appendChild(firework);

      setTimeout(() => {
        firework.remove();
      }, 1500);
    };

    const interval = setInterval(createFirework, 800);
    return () => clearInterval(interval);
  }, []);

  // Smooth scroll funksiyasi
  const scrollToSection = (id) => {
    setActiveTab(id);
    const element = document.getElementById(id);
    if (element) {
      element.scrollIntoView({ behavior: 'smooth' });
    }
  };

  return (
    <div className="app-wrapper">
      {/* Mushaklar uchun konteyner */}
      <div id="fireworks-container" className="fireworks-bg"></div>

      {/* Navigatsiya paneli (Header) */}
      <header className="navbar">
        <div className="container nav-container">
          <div className="logo" onClick={() => scrollToSection('home')}>
            Uzbekistan <span className="logo-badge">35</span>
          </div>
          <nav>
            <ul>
              {['home', 'history', 'achievements', 'congrats'].map((tab) => (
                <li key={tab}>
                  <button
                    className={`nav-link ${activeTab === tab ? 'active' : ''}`}
                    onClick={() => scrollToSection(tab)}
                  >
                    {tab === 'home' && 'Asosiy'}
                    {tab === 'history' && 'Tarix'}
                    {tab === 'achievements' && 'Yutuqlar'}
                    {tab === 'congrats' && 'Tabrik'}
                  </button>
                </li>
              ))}
            </ul>
          </nav>
        </div>
      </header>

      {/* Asosiy Banner (Hero Section) */}
      <section id="home" className="hero-section">
        <div className="hero-overlay"></div>
        <div className="hero-content">
          <h1 className="animate-fade-in">
            Mustaqilligimizning <span className="highlight">35 Yilligi</span> Muborak!
          </h1>
          <p className="animate-slide-up">Yangi O‘zbekiston: Erkin, farovon va qudratli yurt!</p>
          <button className="cta-btn" onClick={() => scrollToSection('history')}>
            Batafsil ma'lumot
          </button>
        </div>
      </section>

      {/* Tarix bo'limi */}
      <section id="history" className="section section-white">
        <div className="container">
          <h2 className="section-title">Tarix Sahifalari</h2>
          <div className="content-box">
            <p>
              1991-yil 31-avgust kuni O‘zbekiston o‘zining davlat mustaqilligini e'lon qildi. 
              1-sentabr esa xalqimizning eng ulug‘, eng aziz bayrami – Mustaqillik kuni deb belgilandi. 
              Mana bugun jonajon Vatanimiz mustaqil taraqqiyot yo‘lida <strong>35 yillik</strong> dovonni zabt etdi. 
              O‘tgan yillar davomida yurtimiz ulkan yangilanishlar, iqtisodiy barqarorlik va madaniy yuksalish yo‘lini bosib o‘tdi.
            </p>
          </div>
        </div>
      </section>

      {/* Yutuqlar bo'limi */}
      <section id="achievements" className="section section-gray">
        <div className="container">
          <h2 className="section-title">35 Yillik Yutuqlarimiz</h2>
          <div className="cards-grid">
            <div className="card blue-top">
              <div className="card-icon">📈</div>
              <h3>Iqtisodiy O‘sish</h3>
              <p>Sanoat, klaster tizimi va tadbirkorlikni rivojlantirish orqali mamlakatimiz yalpi ichki mahsuloti barqaror o‘sib bormoqda.</p>
            </div>
            <div className="card green-top">
              <div className="card-icon">🎓</div>
              <h3>Yangi Ta'lim Tizimi</h3>
              <p>Prezident maktablari, oliy ta'lim qamrovining kengayishi va raqamli texnologiyalar yoshlar kelajagiga xizmat qilmoqda.</p>
            </div>
            <div className="card gold-top">
              <div className="card-icon">🌍</div>
              <h3>Xalqaro Obro‘</h3>
              <p>O‘zbekiston jahon hamjamiyatida ochiq, konstruktiv va faol tashqi siyosat olib boruvchi ishonchli hamkorga aylandi.</p>
            </div>
          </div>
        </div>
      </section>

      {/* Tabrik bo'limi */}
      <section id="congrats" className="section section-white text-center">
        <div className="container">
          <h2 className="section-title">Xalqqa Bayram Tabrigi</h2>
          <div className="congrats-card">
            <p className="congrats-text">
              "Barcha yurtdoshlarimizni O‘zbekiston Respublikasi Mustaqilligining 35 yillik shonli bayrami bilan chin qalbimizdan muborakbod etamiz! Xonadonlaringizga tinchlik-totuvlik, fayz-u baraka va sihat-salomatlik tilaymiz!"
            </p>
            <div className="flag-line"></div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="footer">
        <div className="container">
          <p>&copy; 2026 O‘zbekiston Mustaqilligi - 35 yil. Barcha huquqlar himoyalangan.</p>
        </div>
      </footer>
    </div>
  );
}

export default App;
