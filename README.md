/* ===== VARIABLES ===== */
:root {
    --crb-primary: #5B9BD5;
    --crb-primary-hover: #4A8AC4;
    --crb-bg-light: #E8F4F8;
    --crb-sidebar-width: 260px;
    --crb-text-dark: #2C3E50;
    --crb-text-muted: #7F8C8D;
}

body {
    font-family: 'Segoe UI', Roboto, sans-serif;
    color: var(--crb-text-dark);
    background-color: #f5f7fa;
    margin: 0;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

/* ===== HEADER ===== */
.crb-header {
    z-index: 1030;
    background: white;
    border-bottom: 1px solid #eee;
}
.crb-header__logo span { font-size: 0.9rem; line-height: 1.2; }

/* ===== LAYOUT ===== */
.crb-layout { display: flex; flex: 1; position: relative; }

/* ===== SIDEBAR ===== */
.crb-sidebar {
    width: var(--crb-sidebar-width);
    flex-shrink: 0;
    background: white;
    border-right: 1px solid #eee;
    height: calc(100vh - 64px); /* Высота экрана минус хедер */
    position: sticky;
    top: 64px;
    overflow-y: auto;
    padding: 1.5rem 1rem;
    transition: transform 0.3s ease;
    z-index: 1020;
}

.crb-sidebar__nav { display: flex; flex-direction: column; gap: 0.5rem; }

.crb-sidebar__link {
    display: flex; align-items: center; gap: 1rem;
    padding: 0.8rem 1rem; border-radius: 10px;
    color: var(--crb-text-dark); text-decoration: none;
    font-weight: 500; transition: all 0.2s;
}

.crb-sidebar__link:hover { background-color: var(--crb-bg-light); color: var(--crb-primary); }

.crb-sidebar__link.active {
    background-color: var(--crb-primary); color: white;
    box-shadow: 0 4px 12px rgba(91, 155, 213, 0.3);
}
.crb-sidebar__link.active i { color: white; }
.crb-sidebar__link i { font-size: 1.2rem; color: var(--crb-primary); width: 24px; text-align: center; }

.crb-sidebar__divider { height: 1px; background: #eee; margin: 1rem 0; }
.crb-sidebar__link--muted { color: var(--crb-text-muted) !important; font-size: 0.85rem; }
.crb-sidebar__link--muted i { color: var(--crb-text-muted) !important; }

/* ===== MAIN CONTENT ===== */
.crb-main { flex: 1; padding: 2rem; overflow-x: hidden; }
.page-title { font-size: 1.75rem; font-weight: 700; margin-bottom: 1.5rem; color: var(--crb-text-dark); }

/* ===== CARDS & COMPONENTS ===== */
.crb-card { background: white; border-radius: 12px; border: none; box-shadow: 0 2px 10px rgba(0,0,0,0.03); }
.crb-info-box { background: var(--crb-bg-light); border-radius: 10px; padding: 1.5rem; height: 100%; }

/* Ссылки-кнопки внутри карточек */
.crb-links-list { display: flex; flex-direction: column; gap: 0.5rem; margin-top: 1rem; }
.crb-links-list__item {
    display: flex; justify-content: space-between; align-items: center;
    padding: 0.7rem 1rem; background: #f8f9fa; border-radius: 8px;
    text-decoration: none; color: var(--crb-text-dark); font-weight: 500; transition: 0.2s;
}
.crb-links-list__item:hover { background: var(--crb-bg-light); color: var(--crb-primary); transform: translateX(3px); }

/* Карусель */
.crb-carousel { height: 400px; border-radius: 16px; overflow: hidden; }
.crb-carousel img { width: 100%; height: 100%; object-fit: cover; }
.carousel-caption { background: rgba(0,0,0,0.6); border-radius: 10px; padding: 1rem; bottom: 20px; left: 20px; right: 20px; text-align: left; }

/* Быстрые ссылки */
.crb-quick-link { transition: 0.2s; border: 1px solid transparent; }
.crb-quick-link:hover { transform: translateY(-3px); box-shadow: 0 5px 15px rgba(91,155,213,0.15); border-color: var(--crb-primary); }

/* Фото здания */
.crb-hospital-photo-wrapper { height: 100%; min-height: 300px; position: relative; border-radius: 12px; overflow: hidden; }
.crb-hospital-photo { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }

/* Footer */
.crb-footer { background: white; border-top: 1px solid #eee; padding: 3rem 0; margin-top: auto; }
.crb-footer h6 { font-weight: 700; margin-bottom: 1rem; }
.crb-footer a { color: var(--crb-text-muted); text-decoration: none; display: block; margin-bottom: 0.5rem; transition: 0.2s; }
.crb-footer a:hover { color: var(--crb-primary); }

/* Mobile Burger */
.crb-burger-btn {
    display: none; position: fixed; top: 80px; left: 15px; z-index: 1025;
    width: 48px; height: 48px; border-radius: 50%; background: var(--crb-primary);
    color: white; border: none; box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    align-items: center; justify-content: center; font-size: 1.5rem;
}
.crb-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 1015; backdrop-filter: blur(3px); }
.crb-overlay.active { display: block; }

@media (max-width: 991px) {
    .crb-sidebar { position: fixed; left: -100%; top: 0; height: 100vh; padding-top: 80px; box-shadow: 5px 0 20px rgba(0,0,0,0.1); }
    .crb-sidebar.open { left: 0; }
    .crb-burger-btn { display: flex; }
    .crb-main { padding: 1.5rem; }
    .crb-carousel { height: 250px; }
}
