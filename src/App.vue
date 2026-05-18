<script setup>
import ProjectProgressBanner from './components/ProjectProgressBanner.vue'
const BUILD = 'v0.3 — concept'
</script>

<template>
  <div class="app-shell">

    <!-- Simulated ROM left sidebar -->
    <aside class="sidebar">
      <div class="sidebar-brand">
        <div class="sidebar-brand-text">
          <div class="sidebar-name">Cost Estimate Tool</div>
          <div class="sidebar-build">Build #42</div>
        </div>
      </div>
      <nav class="sidebar-nav">
        <button class="sidebar-tab active"><i class="ti ti-cpu"></i><span>Engineering</span></button>
        <button class="sidebar-tab"><i class="ti ti-plane"></i><span>Travel</span></button>
        <button class="sidebar-tab"><i class="ti ti-package"></i><span>Material &amp; Shipping</span></button>
        <button class="sidebar-tab"><i class="ti ti-calculator"></i><span>Overhead</span></button>
        <button class="sidebar-tab"><i class="ti ti-chart-bar"></i><span>Summary</span></button>
      </nav>
    </aside>

    <!-- Right column: topbar + content -->
    <div class="main-col">
      <header class="topbar topbar--light">

        <!-- Row 1: hamburger · scope chip · actions -->
        <div class="topbar-row topbar-row--main">
          <button class="btn btn-icon"><i class="ti ti-menu-2"></i></button>

          <!-- Scope chip — matches CoaSelector trigger exactly -->
          <button class="coa-trigger">
            <i class="ti ti-list-check" style="font-size:13px;color:#7dd3fc;"></i>
            <span style="font-weight:700;color:#fff;">Scope A</span>
            <span class="coa-count">1/1 in quote</span>
            <i class="ti ti-chevron-down" style="font-size:12px;color:#7dd3fc;"></i>
          </button>

          <div class="topbar-actions">
            <button class="btn btn-icon" title="Toggle theme"><i class="ti ti-moon"></i></button>
            <button class="btn btn-icon" title="Undo"><i class="ti ti-arrow-back-up"></i></button>
            <button class="btn btn-icon" title="Redo"><i class="ti ti-arrow-forward-up"></i></button>
            <button class="btn btn-save"><i class="ti ti-device-floppy"></i> Save</button>
            <button class="btn btn-export"><i class="ti ti-download"></i> Export</button>
            <button class="btn btn-secondary"><i class="ti ti-file-plus"></i></button>
            <button class="btn btn-danger"><i class="ti ti-trash"></i></button>
          </div>
        </div>

        <!-- Row 2: project progress banner (replaces info-pill row) -->
        <ProjectProgressBanner />

      </header>

      <!-- Build badge -->
      <div class="build-badge">{{ BUILD }}</div>

      <!-- Simulated body -->
      <div class="body-hint">
        <i class="ti ti-arrow-up" style="font-size:12px;"></i>
        New project progress banner — replaces the info-pill row.
        Click <strong>Details</strong> to expand phase cards.
        On the <strong>Engineering / Buy</strong> card, click <strong>↓ Pull into ROM</strong> to open the import panel.
      </div>
    </div>

  </div>
</template>

<style>
@import './style.css';

/* ── App shell ── */
.app-shell {
  display: grid;
  grid-template-columns: 220px 1fr;
  height: 100vh;
}

/* ── Sidebar (matches ROM sidebar) ── */
.sidebar {
  background: var(--rom-header-bg);
  color: var(--rom-header-text);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.sidebar-brand {
  padding: 14px 16px;
  border-bottom: 1px solid rgba(255,255,255,0.1);
}
.sidebar-name { font-size: 13px; font-weight: 600; color: #fff; }
.sidebar-build { font-size: 10px; color: rgba(255,255,255,0.45); margin-top: 2px; }

.sidebar-nav { display: flex; flex-direction: column; padding: 8px 0; gap: 1px; }
.sidebar-tab {
  display: flex; align-items: center; gap: 10px;
  padding: 9px 16px;
  background: none; border: none; color: rgba(255,255,255,0.6);
  font-size: 13px; font-family: inherit; cursor: pointer;
  text-align: left;
  transition: background 0.12s, color 0.12s;
  border-radius: 0;
}
.sidebar-tab:hover { background: rgba(255,255,255,0.07); color: rgba(255,255,255,0.9); }
.sidebar-tab.active { background: rgba(255,255,255,0.12); color: #fff; font-weight: 600; }
.sidebar-tab .ti { font-size: 16px; flex-shrink: 0; }

/* ── Main column ── */
.main-col { display: flex; flex-direction: column; min-height: 0; overflow: hidden; }

/* ── Topbar (matches .topbar.topbar--light) ── */
.topbar {
  flex-shrink: 0;
}
.topbar--light {
  background: var(--rom-surface);
  border-bottom: 1px solid var(--rom-border);
  color: var(--rom-text);
}
.topbar-row {
  display: flex; align-items: center; gap: 10px;
  padding: 7px 18px;
  min-height: 36px;
  width: 100%;
}
.topbar-row--main {
  border-bottom: 2px solid var(--rom-accent);
}

/* ── Scope chip (matches .coa-trigger) ── */
.coa-trigger {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 6px 14px;
  border-radius: 14px;
  background: var(--rom-header-bg);
  border: 1px solid var(--rom-accent-dark);
  color: #fff;
  font-size: 11px; font-family: inherit;
  cursor: pointer;
}
.coa-count {
  font-size: 10px; padding: 1px 8px; border-radius: 8px;
  background: rgba(125,211,252,0.25);
  color: #fff;
  border: 1px solid rgba(125,211,252,0.4);
}

/* ── Topbar buttons ── */
.topbar-actions { display: flex; align-items: center; gap: 4px; flex-shrink: 0; margin-left: auto; }
.btn {
  display: inline-flex; align-items: center; gap: 5px;
  padding: 6px 12px; font-size: 12px; font-weight: 500;
  border-radius: var(--rom-radius);
  border: 1px solid var(--rom-border);
  background: var(--rom-surface); color: var(--rom-text);
  cursor: pointer; font-family: inherit;
  transition: background .15s, border-color .15s;
}
.btn:hover { background: var(--rom-accent-bg); }
.btn-icon { padding: 5px 7px; }
.btn-save {
  background: var(--rom-accent); color: #fff;
  border-color: var(--rom-accent);
}
.btn-save:hover { background: var(--rom-accent-dark); border-color: var(--rom-accent-dark); }
.btn-export {
  background: var(--rom-header-bg); color: #fff;
  border-color: var(--rom-header-bg);
}
.btn-secondary { background: var(--rom-surface); }
.btn-danger {
  background: transparent; color: var(--rom-danger);
  border-color: var(--rom-border);
}
.btn-danger:hover { background: #fde8e8; border-color: var(--rom-danger); }

/* ── Body hint ── */
.body-hint {
  padding: 32px 24px;
  color: var(--rom-text-muted);
  font-size: 12px;
  line-height: 1.8;
}
.body-hint strong { color: var(--rom-text); }

/* ── Build badge ── */
.build-badge {
  position: fixed;
  bottom: 14px;
  right: 16px;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.05em;
  background: var(--rom-header-bg);
  color: rgba(255,255,255,0.7);
  padding: 4px 10px;
  border-radius: 20px;
  z-index: 9999;
  pointer-events: none;
  font-family: ui-monospace, Consolas, monospace;
}
</style>
