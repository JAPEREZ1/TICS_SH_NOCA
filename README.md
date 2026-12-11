# TICS_SH_NOCA
Carpetas de estudiantes de Software Aplicativo con informes y demas Nocturno.
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Git Flow Academy — Estudio & Juego Interactivo</title>
<style>
  :root {
    --bg: #0d1117;
    --panel: #161b22;
    --panel-hover: #1f242c;
    --border: #30363d;
    --text: #e6edf3;
    --muted: #8b949e;
    --main: #3fb950;
    --develop: #58a6ff;
    --feature: #bc8cff;
    --release: #d29922;
    --hotfix: #f85149;
    --accent: #2f81f7;
  }
* { box-sizing: border-box; margin: 0; padding: 0; }
 body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.5;
    min-height: 100vh;
    display: flex;
    flex-direction: column; }
 /* HEADER & TABS */
  header {
    background: var(--panel);
    border-bottom: 1px solid var(--border);
    padding: 0.9rem 1.5rem;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
  }
 .brand {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    font-weight: 700;
    font-size: 1.15rem;
  }
.brand span {
    background: linear-gradient(90deg, var(--develop), var(--feature));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }
 .nav-tabs {
    display: flex;
    gap: 0.5rem;
    background: var(--bg);
    padding: 0.25rem;
    border-radius: 8px;
    border: 1px solid var(--border);
  }
.tab-btn {
    background: transparent;
    color: var(--muted);
    border: none;
    padding: 0.5rem 1.1rem;
    border-radius: 6px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
    font-size: 0.9rem;
  }
 .tab-btn.active {
    background: var(--accent);
    color: #fff;
  }
.tab-btn:hover:not(.active) {
    color: var(--text);
    background: var(--panel);
  }
 .xp-badge {
    background: rgba(56, 139, 253, 0.15);
    border: 1px solid var(--develop);
    color: var(--develop);
    padding: 0.35rem 0.8rem;
    border-radius: 999px;
    font-size: 0.85rem;
    font-weight: 600;
  }
 /* VIEWS */
  .view { display: none; flex: 1; }
  .view.active { display: block; }
 /* ==================== SECCIÓN 1: ESTUDIO ==================== */
  .study-container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 2rem 1.5rem;
  }
 .study-hero {
    text-align: center;
    margin-bottom: 2.5rem;
  }
 .study-hero h1 { font-size: 2rem; margin-bottom: 0.5rem; }
  .study-hero p { color: var(--muted); max-width: 680px; margin: 0 auto; }
 .branch-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.2rem;
    margin-bottom: 2.5rem;
  }
 .branch-card {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 1.3rem;
    border-top: 4px solid var(--border);
    transition: transform 0.2s;
  }
.branch-card:hover { transform: translateY(-3px); }
  .branch-card.main { border-top-color: var(--main); }
  .branch-card.develop { border-top-color: var(--develop); }
  .branch-card.feature { border-top-color: var(--feature); }
  .branch-card.release { border-top-color: var(--release); }
  .branch-card.hotfix { border-top-color: var(--hotfix); }
 .branch-tag {
    display: inline-block;
    font-family: monospace;
    font-size: 0.85rem;
    padding: 0.2rem 0.55rem;
    border-radius: 5px;
    font-weight: 700;
    margin-bottom: 0.6rem;
  }
 .main .branch-tag { background: rgba(63, 185, 80, 0.15); color: var(--main); }
  .develop .branch-tag { background: rgba(88, 166, 255, 0.15); color: var(--develop); }
  .feature .branch-tag { background: rgba(188, 140, 255, 0.15); color: var(--feature); }
  .release .branch-tag { background: rgba(210, 153, 34, 0.15); color: var(--release); }
  .hotfix .branch-tag { background: rgba(248, 81, 73, 0.15); color: var(--hotfix); }
 .branch-card h3 { font-size: 1.05rem; margin-bottom: 0.4rem; }
  .branch-card p { font-size: 0.9rem; color: var(--muted); margin-bottom: 0.8rem; }
 .meta-list {
    list-style: none;
    font-size: 0.84rem;
    border-top: 1px solid var(--border);
    padding-top: 0.7rem;
  }
.meta-list li { margin