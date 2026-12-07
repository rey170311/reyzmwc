# reyzmwc
reyzmwc
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Quiz Studio PSAS PJOK Fase E (2026/2027) - SMK Hasyim Asy'ari Bojong</title>
  <style>
    :root {
      --primary: #0f766e;
      --primary-dark: #115e59;
      --primary-light: #ccfbf1;
      --secondary: #2563eb;
      --bg: #f1f5f9;
      --surface: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --success: #16a34a;
      --danger: #dc2626;
      --warning: #d97706;
      --radius: 12px;
      --shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    header {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #fff;
      padding: 20px 24px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .header-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }
    header h1 { font-size: 1.35rem; font-weight: 700; }
    header p { font-size: 0.88rem; opacity: 0.9; }
    .badge-header {
      background: rgba(255,255,255,0.18);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
    }

    nav.tabs {
      max-width: 1200px;
      margin: 18px auto 0;
      padding: 0 16px;
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }
    .tab-btn {
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 10px 18px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.92rem;
      cursor: pointer;
      transition: all 0.2s;
    }
    .tab-btn:hover { border-color: var(--primary); color: var(--primary); }
    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    main {
      max-width: 1200px;
      margin: 18px auto 48px;
      padding: 0 16px;
    }
    .panel { display: none; }
    .panel.active { display: block; }

    .card {
      background: var(--surface);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      border: 1px solid var(--border);
      margin-bottom: 18px;
    }
    .card h2 {
      font-size: 1.15rem;
      margin-bottom: 12px;
      color: var(--primary-dark);
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
      margin-bottom: 18px;
    }
    .stat-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-left: 4px solid var(--primary);
      border-radius: var(--radius);
      padding: 14px 16px;
      box-shadow: var(--shadow);
    }
    .stat-box .label { font-size: 0.8rem; color: var(--muted); font-weight: 600; }
    .stat-box .val { font-size: 1.45rem; font-weight: 700; margin-top: 2px; }
    .stat-box .sub { font-size: 0.78rem; color: var(--muted); margin-top: 2px; }

    /* Forms & Inputs */
    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 14px;
      margin-bottom: 14px;
    }
    label.field-label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 5px;
      color: #334155;
    }
    input[type="text"], select, textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.92rem;
      font-family: inherit;
      background: #fff;
    }
    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(15, 118, 110, 0.12);
    }
    textarea { min-height: 86px; resize: vertical; }

    .option-row {
      display: grid;
      grid-template-columns: 38px 1fr 90px;
      gap: 10px;
      align-items: center;
      margin-bottom: 10px;
    }
    .opt-letter {
      width: 36px;
      height: 36px;
      border-radius: 8px;
      background: #e2e8f0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
    }
    .radio-correct {
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 9px 16px;
      border-radius: 8px;
      border: none;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      transition: 0.15s;
    }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-dark); }
    .btn-secondary { background: var(--secondary); color: #fff; }
    .btn-secondary:hover { background: #1d4ed8; }
    .btn-outline { background: #fff; border: 1px solid #cbd5e1; color: var(--text); }
    .btn-outline:hover { background: #f8fafc; border-color: #94a3b8; }
    .btn-danger { background: var(--danger); color: #fff; }
    .btn-warning { background: var(--warning); color: #fff; }
    .btn-sm { padding: 5px 10px; font-size: 0.8rem; }

    .btn-group { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }

    /* Quiz Player */
    .quiz-layout {
      display: grid;
      grid-template-columns: 1fr 270px;
      gap: 18px;
    }
    @media (max-width: 860px) {
      .quiz-layout { grid-template-columns: 1fr; }
    }
    .q-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 12px;
    }
    .pill {
      font-size: 0.78rem;
      font-weight: 600;
      padding: 4px 10px;
      border-radius: 999px;
      background: var(--primary-light);
      color: var(--primary-dark);
    }
    .pill.c-level { background: #dbeafe; color: #1e40af; }
    .pill.ind-pill { background: #f1f5f9; color: #475569; }

    .q-text {
      font-size: 1.05rem;
      font-weight: 600;
      margin-bottom: 16px;
      white-space: pre-line;
    }
    .choice-btn {
      width: 100%;
      text-align: left;
      padding: 12px 14px;
      margin-bottom: 10px;
      border: 2px solid var(--border);
      border-radius: 10px;
      background: #fff;
      cursor: pointer;
      display: flex;
      align-items: flex-start;
      gap: 12px;
      font-size: 0.95rem;
      transition: 0.15s;
    }
    .choice-btn:hover { border-color: var(--primary); background: #f0fdfa; }
    .choice-btn.selected { border-color: var(--primary); background: #ccfbf1; font-weight: 600; }
    .choice-btn.correct-ans { border-color: var(--success); background: #dcfce7; }
    .choice-btn.wrong-ans { border-color: var(--danger); background: #fee2e2; }
    .choice-key {
      min-width: 28px;
      height: 28px;
      border-radius: 6px;
      background: #e2e8f0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 0.85rem;
    }
    .selected .choice-key { background: var(--primary); color: #fff; }

    .nav-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
      margin-top: 10px;
    }
    .nav-num {
      padding: 8px 0;
      border-radius: 7px;
      border: 1px solid #cbd5e1;
      background: #fff;
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
      text-align: center;
    }
    .nav-num.current { outline: 2px solid var(--primary); }
    .nav-num.answered { background: var(--primary); color: #fff; border-color: var(--primary); }
    .nav-num.flagged { background: #fef3c7; border-color: var(--warning); color: #92400e; }

    .explanation-box {
      margin-top: 14px;
      padding: 12px 14px;
      background: #f8fafc;
      border-left: 4px solid var(--secondary);
      border-radius: 8px;
      font-size: 0.9rem;
    }

    /* Tables */
    .table-wrap { overflow-x: auto; }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
    }
    th, td {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      text-align: left;
      vertical-align: top;
    }
    th {
      background: #f8fafc;
      font-weight: 700;
      color: #334155;
      position: sticky;
      top: 0;
    }
    tr:hover td { background: #f8fafc; }

    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #0f172a;
      color: #fff;
      padding: 12px 18px;
      border-radius: 10px;
      font-size: 0.9rem;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      z-index: 999;
      display: none;
    }

    @media print {
      header, nav.tabs, .no-print { display: none !important; }
      body { background: #fff; }
      .card { box-shadow: none; border: none; padding: 0; }
      #panel-bank { display: block !important; }
    }
  </style>
</head>
<body>

<header>
  <div class="header-inner">
    <div>
      <h1>Quiz Studio & Bank Soal PSAS PJOK</h1>
      <p>SMK Hasyim Asy'ari Bojong &bull; Fase E / Kelas X TJKT 1–8 &bull; Semester Ganjil 2026/2027</p>
    </div>
    <div class="badge-header">50 Indikator Kisi-Kisi &bull; Pilihan Ganda (A–E)</div>
  </div>
</header>

<nav class="tabs">
  <button class="tab-btn active" onclick="switchTab('quiz', this)">🎯 Latihan Kuis</button>
  <button class="tab-btn" onclick="switchTab('builder', this)">✍️ Pembuat Soal</button>
  <button class="tab-btn" onclick="switchTab('bank', this)">📚 Bank Soal & Kisi-Kisi (50)</button>
  <button class="tab-btn" onclick="switchTab('generator', this)">⚡ Generator Kerangka C1–C4</button>
</nav>

<main>
  <!-- Ringkasan Sebaran Kisi-Kisi -->
  <div class="stats-grid no-print">
    <div class="stat-box">
      <div class="label">1. Pola Hidup Sehat</div>
      <div class="val">12 Soal <span style="font-size:0.9rem;color:var(--muted)">(24%)</span></div>
      <div class="sub">No. 1–12 &bull; NAPZA, Kespro, IMS</div>
    </div>
    <div class="stat-box" style="border-left-color:#2563eb">
      <div class="label">2. Kebugaran Jasmani</div>
      <div class="val">11 Soal <span style="font-size:0.9rem;color:var(--muted)">(22%)</span></div>
      <div class="sub">No. 13–23 &bull; Komponen & Latihan</div>
    </div>
    <div class="stat-box" style="border-left-color:#d97706">
      <div class="label">3. Permainan Bola Basket</div>
      <div class="val">13 Soal <span style="font-size:0.9rem;color:var(--muted)">(26%)</span></div>
      <div class="sub">No. 24–36 &bull; Sejarah, Teknik, FIBA/PERBASI</div>
    </div>
    <div class="stat-box" style="border-left-color:#16a34a">
      <div class="label">4. Permainan Bola Voli</div>
      <div class="val">14 Soal <span style="font-size:0.9rem;color:var(--muted)">(28%)</span></div>
      <div class="sub">No. 37–50 &bull; FIVB/PBVSI, Teknik, Rotasi</div>
    </div>
  </div>

  <!-- TAB 1: LATIHAN KUIS -->
  <section id="panel-quiz" class="panel active">
    <div class="card">
      <h2>
        <span>Mode Simulasi Kuis Interaktif</span>
        <span id="timer-display" style="font-size:0.95rem;color:var(--primary)">⏱️ 00:00</span>
      </h2>
      <div class="form-grid" style="margin-bottom:0">
        <div>
          <label class="field-label">Filter Materi Kuis</label>
          <select id="quiz-filter-materi" onchange="resetQuizSession()">
            <option value="ALL">Semua Materi (Semua Soal Tersedia)</option>
            <option value="Pola Hidup Sehat">1. Pola Hidup Sehat (No. 1–12)</option>
            <option value="Kebugaran Jasmani">2. Kebugaran Jasmani (No. 13–23)</option>
            <option value="Permainan Bola Basket">3. Permainan Bola Basket (No. 24–36)</option>
            <option value="Permainan Bola Voli">4. Permainan Bola Voli (No. 37–50)</option>
          </select>
        </div>
        <div>
          <label class="field-label">Mode Koreksi</label>
          <select id="quiz-mode" onchange="resetQuizSession()">
            <option value="exam">Mode Ujian (Nilai & Pembahasan di Akhir)</option>
            <option value="instant">Mode Latihan Langsung (Cek Jawaban Tiap Soal)</option>
          </select>
        </div>
        <div style="display:flex;align-items:flex-end;gap:8px">
          <button class="btn btn-outline" onclick="shuffleQuiz()">🔀 Acak Urutan</button>
          <button class="btn btn-outline" onclick="resetQuizSession()">🔄 Ulangi Kuis</button>
        </div>
      </div>
    </div>

    <div id="quiz-result-banner" class="card" style="display:none;border-left:5px solid var(--success)"></div>

    <div class="quiz-layout" id="quiz-workspace">
      <div class="card">
        <div class="q-meta" id="q-meta"></div>
        <div class="q-text" id="q-text">Memuat soal...</div>
        <div id="q-choices"></div>
        <div id="q-explanation" class="explanation-box" style="display:none"></div>

        <div class="btn-group" style="justify-content:space-between;margin-top:18px">
          <div style="display:flex;gap:8px">
            <button class="btn btn-outline" id="btn-prev" onclick="moveQuestion(-1)">⬅️ Sebelumnya</button>
            <button class="btn btn-warning" id="btn-flag" onclick="toggleFlag()">🚩 Ragu-ragu</button>
            <button class="btn btn-primary" id="btn-next" onclick="moveQuestion(1)">Selanjutnya ➡️</button>
          </div>
          <button class="btn btn-secondary" id="btn-finish" onclick="finishQuiz()">✅ Selesai & Nilai</button>
        </div>
      </div>

      <div class="card">
        <h2 style="font-size:1rem">Navigasi Nomor Soal</h2>
        <p style="font-size:0.8rem;color:var(--muted)">Hijau: Terjawab &bull; Kuning: Ragu-ragu</p>
        <div class="nav-grid" id="nav-grid"></div>
        <div style="margin-top:14px;font-size:0.85rem;color:var(--muted)" id="quiz-progress-text"></div>
      </div>
    </div>
  </section>

  <!-- TAB 2: PEMBUAT SOAL -->
  <section id="panel-builder" class="panel">
    <div class="card">
      <h2 id="builder-title">Tambah / Edit Soal Pilihan Ganda (A–E)</h2>
      <input type="hidden" id="edit-id" value="" />

      <div class="form-grid">
        <div>
          <label class="field-label">Pilih Nomor Indikator Kisi-Kisi (1–50)</label>
          <select id="b-indikator" onchange="syncFromIndikator()"></select>
        </div>
        <div>
          <label class="field-label">Materi Pokok</label>
          <select id="b-materi">
            <option value="Pola Hidup Sehat">Pola Hidup Sehat</option>
            <option value="Kebugaran Jasmani">Kebugaran Jasmani</option>
            <option value="Permainan Bola Basket">Permainan Bola Basket</option>
            <option value="Permainan Bola Voli">Permainan Bola Voli</option>
          </select>
        </div>
        <div>
          <label class="field-label">Level Kognitif</label>
          <select id="b-level">
            <option value="C1">C1 (Mengingat)</option>
            <option value="C2">C2 (Memahami)</option>
            <option value="C3">C3 (Menerapkan)</option>
            <option value="C4">C4 (Menganalisis)</option>
          </select>
        </div>
      </div>

      <div style="margin-bottom:14px">
        <label class="field-label">Pertanyaan / Stimulus Soal</label>
        <textarea id="b-question" placeholder="Tuliskan pertanyaan, studi kasus, atau ilustrasi gerakan di sini..."></textarea>
      </div>

      <label class="field-label">Pilihan Jawaban (A–E) & Pilih Kunci Jawaban</label>
      <div id="builder-options">
        <div class="option-row">
          <div class="opt-letter">A</div>
          <input type="text" id="opt-A" placeholder="Teks pilihan A" />
          <label class="radio-correct"><input type="radio" name="correct-opt" value="A" checked /> Kunci</label>
        </div>
        <div class="option-row">
          <div class="opt-letter">B</div>
          <input type="text" id="opt-B" placeholder="Teks pilihan B" />
          <label class="radio-correct"><input type="radio" name="correct-opt" value="B" /> Kunci</label>
        </div>
        <div class="option-row">
          <div class="opt-letter">C</div>
          <input type="text" id="opt-C" placeholder="Teks pilihan C" />
          <label class="radio-correct"><input type="radio" name="correct-opt" value="C" /> Kunci</label>
        </div>
        <div class="option-row">
          <div class="opt-letter">D</div>
          <input type="text" id="opt-D" placeholder="Teks pilihan D" />
          <label class="radio-correct"><input type="radio" name="correct-opt" value="D" /> Kunci</label>
        </div>
        <div class="option-row">
          <div class="opt-letter">E</div>
          <input type="text" id="opt-E" placeholder="Teks pilihan E" />
          <label class="radio-correct"><input type="radio" name="correct-opt" value="E" /> Kunci</label>
        </div>
      </div>

      <div style="margin-top:12px">
        <label class="field-label">Pembahasan / Alasan Kunci Jawaban</label>
        <textarea id="b-explanation" style="min-height:64px" placeholder="Jelaskan secara singkat mengapa jawaban tersebut benar..."></textarea>
      </div>

      <div class="btn-group">
        <button class="btn btn-primary" onclick="saveQuestion()">💾 Simpan ke Bank Soal</button>
        <button class="btn btn-outline" onclick="clearBuilder()">🧹 Bersihkan Form</button>
      </div>
    </div>
  </section>

  <!-- TAB 3: BANK SOAL & 50 KISI-KISI -->
  <section id="panel-bank" class="panel">
    <div class="card no-print">
      <h2>
        <span>Kelola Bank Soal & Ekspor</span>
        <div style="display:flex;gap:8px;flex-wrap:wrap">
          <button class="btn btn-outline btn-sm" onclick="exportJSON()">⬇️ Ekspor JSON</button>
          <label class="btn btn-outline btn-sm" style="cursor:pointer">
            ⬆️ Impor JSON <input type="file" accept=".json" style="display:none" onchange="importJSON(event)" />
          </label>
          <button class="btn btn-secondary btn-sm" onclick="window.print()">🖨️ Cetak Naskah Soal</button>
        </div>
      </h2>
      <div class="form-grid" style="margin-bottom:0">
        <div>
          <label class="field-label">Cari Kata Kunci</label>
          <input type="text" id="search-bank" placeholder="Cari soal atau indikator..." oninput="renderBankAndKisi()" />
        </div>
        <div>
          <label class="field-label">Filter Materi</label>
          <select id="filter-bank-materi" onchange="renderBankAndKisi()">
            <option value="ALL">Semua Materi</option>
            <option value="Pola Hidup Sehat">Pola Hidup Sehat</option>
            <option value="Kebugaran Jasmani">Kebugaran Jasmani</option>
            <option value="Permainan Bola Basket">Permainan Bola Basket</option>
            <option value="Permainan Bola Voli">Permainan Bola Voli</option>
          </select>
        </div>
        <div>
          <label class="field-label">Filter Level Kognitif</label>
          <select id="filter-bank-level" onchange="renderBankAndKisi()">
            <option value="ALL">Semua Level (C1–C4)</option>
            <option value="C1">C1</option>
            <option value="C2">C2</option>
            <option value="C3">C3</option>
            <option value="C4">C4</option>
          </select>
        </div>
      </div>
    </div>

    <div class="card">
      <h2>Daftar Soal Tersimpan (<span id="saved-count">0</span> Soal)</h2>
      <div id="saved-questions-list"></div>
    </div>

    <div class="card no-print">
      <h2>Pemetaan 50 Indikator Kisi-Kisi PSAS PJOK (Klik "+ Buat Soal" pada indikator)</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th style="width:50px">No</th>
              <th>Materi Pokok</th>
              <th>Submateri & Indikator Soal</th>
              <th style="width:70px">Level</th>
              <th style="width:110px">Status</th>
              <th style="width:120px">Aksi</th>
            </tr>
          </thead>
          <tbody id="kisi-table-body"></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- TAB 4: GENERATOR KERANGKA C1-C4 -->
  <section id="panel-generator" class="panel">
    <div class="card">
      <h2>Generator Kerangka Soal Otomatis Berdasarkan Kisi-Kisi</h2>
      <p style="font-size:0.9rem;color:var(--muted);margin-bottom:14px">
        Pilih salah satu dari 50 indikator kisi-kisi untuk menyusun kerangka stimulus soal sesuai tuntutan level kognitif (C1–C4), lalu kirim ke editor Pembuat Soal.
      </p>
      <div class="form-grid">
        <div>
          <label class="field-label">Pilih Indikator Kisi-Kisi (No. 1–50)</label>
          <select id="gen-indikator"></select>
        </div>
        <div style="display:flex;align-items:flex-end">
          <button class="btn btn-primary" onclick="generateDraft()">⚡ Buat Kerangka Soal</button>
        </div>
      </div>

      <div id="gen-preview" style="display:none;margin-top:16px;padding:16px;background:#f8fafc;border:1px solid var(--border);border-radius:10px">
        <div id="gen-meta" style="margin-bottom:8px;font-weight:700;color:var(--primary-dark)"></div>
        <pre id="gen-output" style="white-space:pre-wrap;font-family:inherit;font-size:0.92rem;margin-bottom:12px"></pre>
        <button class="btn btn-secondary" onclick="sendDraftToBuilder()">✍️ Kirim ke Form Pembuat Soal</button>
      </div>
    </div>
  </section>
</main>

<div id="toast" class="toast"></div>

<script>
  // 50 Indikator Asli dari Kisi-Kisi PSAS PJOK Fase E / X Ganjil 2026/2027
  const KISI_KISI = [
    { no: 1, materi: "Pola Hidup Sehat", sub: "Kepanjangan NAPZA", indikator: "Peserta didik dapat mengidentifikasi kepanjangan istilah NAPZA.", level: "C1" },
    { no: 2, materi: "Pola Hidup Sehat", sub: "Contoh zat psikotropika dan pengecualiannya", indikator: "Peserta didik dapat membedakan contoh zat psikotropika dengan zat lain pada pilihan jawaban.", level: "C2" },
    { no: 3, materi: "Pola Hidup Sehat", sub: "Dampak penyalahgunaan NAPZA bagi kesehatan fisik", indikator: "Peserta didik dapat menentukan dampak negatif penyalahgunaan NAPZA terhadap tubuh.", level: "C2" },
    { no: 4, materi: "Pola Hidup Sehat", sub: "Faktor kerentanan remaja terhadap NAPZA", indikator: "Peserta didik dapat mengidentifikasi faktor sosial yang dapat mendorong penyalahgunaan NAPZA.", level: "C2" },
    { no: 5, materi: "Pola Hidup Sehat", sub: "Pengertian seksualitas", indikator: "Peserta didik dapat mengenali ruang lingkup pengertian seksualitas.", level: "C1" },
    { no: 6, materi: "Pola Hidup Sehat", sub: "Risiko hubungan seksual sebelum menikah", indikator: "Peserta didik dapat menganalisis risiko kesehatan dari perilaku seksual berisiko.", level: "C4" },
    { no: 7, materi: "Pola Hidup Sehat", sub: "Tujuan pendidikan seks dan kesehatan reproduksi", indikator: "Peserta didik dapat menyimpulkan manfaat pendidikan seks bagi remaja.", level: "C4" },
    { no: 8, materi: "Pola Hidup Sehat", sub: "Pengaruh pergaulan dan tekanan teman sebaya", indikator: "Peserta didik dapat menganalisis faktor lingkungan yang memengaruhi perubahan perilaku remaja.", level: "C4" },
    { no: 9, materi: "Pola Hidup Sehat", sub: "Pengaruh media sosial dan literasi digital", indikator: "Peserta didik dapat menganalisis pengaruh paparan konten digital terhadap persepsi perilaku berisiko.", level: "C4" },
    { no: 10, materi: "Pola Hidup Sehat", sub: "Mengenali gejala gonore dalam ilustrasi", indikator: "Peserta didik dapat mengidentifikasi penyakit berdasarkan ilustrasi gejala yang disajikan.", level: "C3" },
    { no: 11, materi: "Pola Hidup Sehat", sub: "Mengenali gejala sifilis dalam ilustrasi", indikator: "Peserta didik dapat mengidentifikasi penyakit berdasarkan ilustrasi gejala yang disajikan.", level: "C3" },
    { no: 12, materi: "Pola Hidup Sehat", sub: "Identifikasi HIV/AIDS melalui gambar", indikator: "Peserta didik dapat mengenali penyakit yang ditunjukkan melalui gambar pada soal.", level: "C2" },
    { no: 13, materi: "Kebugaran Jasmani", sub: "Pengertian kebugaran jasmani menurut Sadoso Sumosardjuno", indikator: "Peserta didik dapat menentukan inti pengertian kebugaran jasmani.", level: "C2" },
    { no: 14, materi: "Kebugaran Jasmani", sub: "Latihan lari 12 menit dan daya tahan", indikator: "Peserta didik dapat menghubungkan bentuk latihan dengan komponen kebugaran yang dominan.", level: "C3" },
    { no: 15, materi: "Kebugaran Jasmani", sub: "Pengertian kekuatan otot (strength)", indikator: "Peserta didik dapat mengidentifikasi istilah komponen kebugaran berdasarkan definisinya.", level: "C1" },
    { no: 16, materi: "Kebugaran Jasmani", sub: "Manfaat latihan push up", indikator: "Peserta didik dapat menentukan kelompok otot yang terutama dilatih melalui push up.", level: "C2" },
    { no: 17, materi: "Kebugaran Jasmani", sub: "Manfaat latihan sit up", indikator: "Peserta didik dapat menentukan sasaran utama latihan sit up.", level: "C2" },
    { no: 18, materi: "Kebugaran Jasmani", sub: "Latihan lompat tangga satu kaki bergantian", indikator: "Peserta didik dapat menganalisis komponen kebugaran yang dilatih melalui aktivitas tersebut.", level: "C3" },
    { no: 19, materi: "Kebugaran Jasmani", sub: "Keteraturan latihan, gizi, dan istirahat", indikator: "Peserta didik dapat menentukan kebiasaan yang mendukung kebugaran jasmani.", level: "C3" },
    { no: 20, materi: "Kebugaran Jasmani", sub: "Aktivitas side to side touch", indikator: "Peserta didik dapat menghubungkan gerakan dengan komponen kelincahan dan koordinasi.", level: "C3" },
    { no: 21, materi: "Kebugaran Jasmani", sub: "Identifikasi aktivitas kebugaran melalui gambar", indikator: "Peserta didik dapat mengidentifikasi nama aktivitas berdasarkan gambar pada soal.", level: "C2" },
    { no: 22, materi: "Kebugaran Jasmani", sub: "Manfaat kebugaran dalam aktivitas jalan sehat", indikator: "Peserta didik dapat menyimpulkan manfaat kebugaran jasmani dari ilustrasi aktivitas.", level: "C4" },
    { no: 23, materi: "Kebugaran Jasmani", sub: "Manfaat latihan kebugaran secara rutin", indikator: "Peserta didik dapat menganalisis manfaat latihan terhadap stamina dan produktivitas.", level: "C4" },
    { no: 24, materi: "Permainan Bola Basket", sub: "Tokoh pencipta permainan bola basket", indikator: "Peserta didik dapat menyebutkan tokoh pencipta permainan bola basket.", level: "C1" },
    { no: 25, materi: "Permainan Bola Basket", sub: "Tahun penciptaan permainan bola basket", indikator: "Peserta didik dapat mengidentifikasi tahun awal penciptaan bola basket.", level: "C1" },
    { no: 26, materi: "Permainan Bola Basket", sub: "Tujuan utama permainan bola basket", indikator: "Peserta didik dapat menjelaskan tujuan utama permainan bola basket.", level: "C2" },
    { no: 27, materi: "Permainan Bola Basket", sub: "Jumlah pemain inti di lapangan", indikator: "Peserta didik dapat menyebutkan jumlah pemain inti satu tim di lapangan.", level: "C1" },
    { no: 28, materi: "Permainan Bola Basket", sub: "Teknik dasar dribbling", indikator: "Peserta didik dapat mengidentifikasi teknik menggiring bola.", level: "C1" },
    { no: 29, materi: "Permainan Bola Basket", sub: "Ukuran lapangan bola basket", indikator: "Peserta didik dapat menentukan ukuran panjang dan lebar lapangan sesuai opsi pada soal.", level: "C1" },
    { no: 30, materi: "Permainan Bola Basket", sub: "Ukuran keliling dan berat bola basket", indikator: "Peserta didik dapat mengidentifikasi ukuran bola basket berdasarkan pilihan jawaban.", level: "C1" },
    { no: 31, materi: "Permainan Bola Basket", sub: "Durasi dua quarter menurut FIBA", indikator: "Peserta didik dapat menghitung durasi dua quarter berdasarkan ketentuan yang dicantumkan dalam soal.", level: "C3" },
    { no: 32, materi: "Permainan Bola Basket", sub: "Sejarah pendirian PERBASI", indikator: "Peserta didik dapat mengidentifikasi tanggal pendirian organisasi bola basket nasional.", level: "C1" },
    { no: 33, materi: "Permainan Bola Basket", sub: "Teknik chest pass dalam situasi permainan", indikator: "Peserta didik dapat mengidentifikasi teknik operan dari depan dada berdasarkan ilustrasi.", level: "C3" },
    { no: 34, materi: "Permainan Bola Basket", sub: "Teknik jump shoot dalam situasi permainan", indikator: "Peserta didik dapat mengidentifikasi teknik menembak sambil melompat berdasarkan ilustrasi.", level: "C3" },
    { no: 35, materi: "Permainan Bola Basket", sub: "Teknik bounce pass dalam situasi permainan", indikator: "Peserta didik dapat mengidentifikasi teknik operan pantul berdasarkan ilustrasi.", level: "C3" },
    { no: 36, materi: "Permainan Bola Basket", sub: "Teknik overhead pass dalam situasi permainan", indikator: "Peserta didik dapat mengidentifikasi teknik operan dari atas kepala berdasarkan ilustrasi.", level: "C3" },
    { no: 37, materi: "Permainan Bola Voli", sub: "Tokoh pencipta permainan bola voli", indikator: "Peserta didik dapat menyebutkan tokoh pencipta permainan bola voli.", level: "C1" },
    { no: 38, materi: "Permainan Bola Voli", sub: "Perubahan nama Mintonette menjadi Volley Ball", indikator: "Peserta didik dapat mengidentifikasi tahun perubahan nama permainan.", level: "C1" },
    { no: 39, materi: "Permainan Bola Voli", sub: "Organisasi bola voli dunia dan tahun berdiri", indikator: "Peserta didik dapat mengenali nama organisasi internasional dan tahun pendiriannya sesuai materi pada soal.", level: "C1" },
    { no: 40, materi: "Permainan Bola Voli", sub: "Tanggal pendirian PBVSI", indikator: "Peserta didik dapat mengidentifikasi tanggal pendirian organisasi bola voli nasional.", level: "C1" },
    { no: 41, materi: "Permainan Bola Voli", sub: "Teknik passing bawah", indikator: "Peserta didik dapat mengidentifikasi passing bawah berdasarkan gerakan menerima bola.", level: "C3" },
    { no: 42, materi: "Permainan Bola Voli", sub: "Teknik passing atas", indikator: "Peserta didik dapat mengidentifikasi passing atas berdasarkan posisi tangan dan arah bola.", level: "C3" },
    { no: 43, materi: "Permainan Bola Voli", sub: "Teknik servis bawah", indikator: "Peserta didik dapat mengidentifikasi servis bawah berdasarkan cara melakukan pukulan awal.", level: "C3" },
    { no: 44, materi: "Permainan Bola Voli", sub: "Teknik smash atau spike", indikator: "Peserta didik dapat mengidentifikasi teknik serangan melalui pukulan keras di dekat net.", level: "C3" },
    { no: 45, materi: "Permainan Bola Voli", sub: "Sistem skor dan keunggulan dua angka", indikator: "Peserta didik dapat menentukan skor minimal untuk memenangkan set ketika terjadi skor 24-24.", level: "C3" },
    { no: 46, materi: "Permainan Bola Voli", sub: "Ukuran lapangan bola voli", indikator: "Peserta didik dapat menentukan ukuran panjang dan lebar lapangan bola voli.", level: "C1" },
    { no: 47, materi: "Permainan Bola Voli", sub: "Tinggi net putra dan putri", indikator: "Peserta didik dapat menganalisis perbedaan tinggi net pada kategori putra dan putri.", level: "C3" },
    { no: 48, materi: "Permainan Bola Voli", sub: "Posisi dan tugas libero", indikator: "Peserta didik dapat mengidentifikasi posisi pemain berdasarkan tugas khusus dalam pertahanan.", level: "C3" },
    { no: 49, materi: "Permainan Bola Voli", sub: "Aturan rotasi pemain", indikator: "Peserta didik dapat menganalisis ketepatan tindakan rotasi setelah memperoleh hak servis.", level: "C4" },
    { no: 50, materi: "Permainan Bola Voli", sub: "Rotasi searah jarum jam dan perubahan posisi", indikator: "Peserta didik dapat menentukan pemain yang menempati posisi 1 setelah rotasi berdasarkan susunan awal.", level: "C3" }
  ];

  // 16 Contoh Soal Pilihan Ganda (A-E) Siap Pakai
  const DEFAULT_QUESTIONS = [
    {
      id: "q1", kisiNo: 1, materi: "Pola Hidup Sehat", level: "C1",
      question: "Dalam upaya pencegahan penyalahgunaan zat berbahaya di kalangan pelajar, istilah NAPZA sering disosialisasikan oleh BNN maupun tenaga kesehatan. Kepanjangan yang tepat dari singkatan NAPZA adalah...",
      options: {
        A: "Narkotika, Alkohol, Psikotropika, dan Zat Adiktif lainnya",
        B: "Narkotika, Psikotropika, dan Zat Adiktif lainnya",
        C: "Narkoba, Psikotropika, dan Zat Antibiotik lainnya",
        D: "Narkotika, Psikologi, dan Zat Adiktif berbahaya",
        E: "Narkotika, Psikotropika, dan Zat Anestesi alami"
      },
      correct: "B",
      explanation: "NAPZA merupakan singkatan baku dari Narkotika, Psikotropika, dan Zat Adiktif lainnya (alkohol sudah termasuk dalam kategori zat adiktif)."
    },
    {
      id: "q2", kisiNo: 2, materi: "Pola Hidup Sehat", level: "C2",
      question: "Psikotropika merupakan zat atau obat, baik alamiah maupun sintetis bukan narkotika, yang berkhasiat psikoaktif melalui pengaruh selektif pada susunan saraf pusat. Manakah di antara daftar berikut yang BUKAN termasuk golongan psikotropika?",
      options: {
        A: "Ekstasi (MDMA)",
        B: "Sabu-sabu (Metamfetamin)",
        C: "Diazepam dan Pil Koplo",
        D: "Kafein pada kopi dan nikotin pada rokok",
        E: "Amfetamin"
      },
      correct: "D",
      explanation: "Kafein dan nikotin diklasifikasikan sebagai zat adiktif bukan narkotika dan bukan psikotropika."
    },
    {
      id: "q3", kisiNo: 6, materi: "Pola Hidup Sehat", level: "C4",
      question: "Perilaku hubungan seksual sebelum menikah pada usia remaja memiliki dampak multidimensional. Dari sudut pandang kesehatan reproduksi, risiko utama yang paling mengancam remaja putri apabila terjadi kehamilan usia dini adalah...",
      options: {
        A: "Meningkatnya kebugaran kardiovaskular secara drastis",
        B: "Belum matangnya organ reproduksi sehingga berisiko komplikasi persalinan dan anemia",
        C: "Menurunnya risiko infeksi saluran kemih dan infeksi menular seksual",
        D: "Meningkatnya kekebalan tubuh terhadap virus HIV",
        E: "Terjadinya percepatan pertumbuhan tinggi badan secara optimal"
      },
      correct: "B",
      explanation: "Organ reproduksi remaja belum berkembang sempurna untuk mengandung dan melahirkan, sehingga meningkatkan risiko komplikasi medis."
    },
    {
      id: "q4", kisiNo: 10, materi: "Pola Hidup Sehat", level: "C3",
      question: "Seorang pasien mengeluhkan nyeri atau rasa terbakar saat buang air kecil disertai keluarnya cairan kental berwarna putih kekuningan atau kehijauan dari saluran kemih. Berdasarkan ilustrasi gejala klinis tersebut, infeksi menular seksual yang paling sesuai adalah...",
      options: {
        A: "Sifilis (Raja Singa)",
        B: "Gonore (Kencing Nanah)",
        C: "Herpes Simpleks",
        D: "Kandidiasis",
        E: "Hepatitis B"
      },
      correct: "B",
      explanation: "Gonore disebabkan bakteri Neisseria gonorrhoeae dengan gejala khas nyeri berkemih dan keluarnya duh tubuh (nanah)."
    },
    {
      id: "q5", kisiNo: 13, materi: "Kebugaran Jasmani", level: "C2",
      question: "Menurut ahli kesehatan olahraga Indonesia, dr. Sadoso Sumosardjuno, inti dari pengertian kebugaran jasmani adalah kemampuan seseorang untuk menunaikan tugasnya sehari-hari dengan gampang...",
      options: {
        A: "Disertai kelelahan berat namun cepat pulih saat tidur malam",
        B: "Tanpa merasa lelah yang berlebihan, serta masih mempunyai sisa atau cadangan tenaga untuk menikmati waktu senggangnya",
        C: "Hanya jika didukung oleh suplemen berenergi tinggi setiap hari",
        D: "Dengan menjuarai perlombaan atletik tingkat pelajar",
        E: "Tanpa memerlukan pemanasan maupun pendinginan sebelum beraktivitas"
      },
      correct: "B",
      explanation: "Definisi Sadoso Sumosardjuno menekankan kemampuan bekerja tanpa lelah berlebihan dan masih memiliki cadangan tenaga untuk waktu luang maupun keperluan mendadak."
    },
    {
      id: "q6", kisiNo: 14, materi: "Kebugaran Jasmani", level: "C3",
      question: "Dalam tes pengukuran kebugaran jasmani di sekolah, peserta didik diminta melakukan lari selama 12 menit secara konstan (Tes Cooper). Bentuk latihan tersebut terutama bertujuan untuk mengukur komponen...",
      options: {
        A: "Kelenturan sendi panggul (flexibility)",
        B: "Keseimbangan statis (balance)",
        C: "Daya tahan jantung dan paru-paru (cardiorespiratory endurance)",
        D: "Kecepatan reaksi (reaction time)",
        E: "Kekuatan otot lengan (arm strength)"
      },
      correct: "C",
      explanation: "Lari 12 menit (Tes Cooper) merupakan tes standar untuk menilai daya tahan aerobik/kardiorespirasi."
    },
    {
      id: "q7", kisiNo: 16, materi: "Kebugaran Jasmani", level: "C2",
      question: "Gerakan push up yang dilakukan dengan posisi tubuh lurus dan tumpuan pada kedua telapak tangan serta ujung kaki terutama melatih kekuatan otot bagian...",
      options: {
        A: "Otot betis dan paha belakang",
        B: "Otot lengan (trisep), bahu (deltoid), dan dada (pektoralis)",
        C: "Otot leher dan punggung bawah",
        D: "Otot pergelangan kaki dan telapak kaki",
        E: "Otot perut bagian bawah saja"
      },
      correct: "B",
      explanation: "Push up berfokus pada otot tubuh bagian atas, yaitu dada (pectoralis), bahu (deltoid), dan lengan belakang (triceps)."
    },
    {
      id: "q8", kisiNo: 20, materi: "Kebugaran Jasmani", level: "C3",
      question: "Aktivitas latihan memindahkan tubuh ke samping kanan dan kiri secara cepat sambil menyentuh garis batas (side to side touch) sangat efektif untuk meningkatkan komponen kebugaran berupa...",
      options: {
        A: "Kelincahan (agility) dan koordinasi gerak",
        B: "Daya tahan anaerobik maksimal",
        C: "Kelenturan otot punggung",
        D: "Kekuatan maksimal otot perut",
        E: "Komposisi lemak tubuh"
      },
      correct: "A",
      explanation: "Gerakan mengubah arah ke samping secara cepat dan akurat melatih kelincahan (agility) serta koordinasi mata-kaki-tangan."
    },
    {
      id: "q9", kisiNo: 24, materi: "Permainan Bola Basket", level: "C1",
      question: "Permainan bola basket pertama kali diciptakan pada tahun 1891 di Springfield, Massachusetts, Amerika Serikat oleh seorang guru pendidikan jasmani bernama...",
      options: {
        A: "William G. Morgan",
        B: "Dr. James Naismith",
        C: "George Hancock",
        D: "Abner Doubleday",
        E: "Pierre de Coubertin"
      },
      correct: "B",
      explanation: "Dr. James Naismith menciptakan permainan bola basket pada Desember 1891 di YMCA Training School, Springfield."
    },
    {
      id: "q10", kisiNo: 29, materi: "Permainan Bola Basket", level: "C1",
      question: "Berdasarkan standar peraturan Federasi Bola Basket Internasional (FIBA), ukuran panjang dan lebar lapangan permainan bola basket yang resmi adalah...",
      options: {
        A: "26 meter x 14 meter",
        B: "28 meter x 15 meter",
        C: "30 meter x 16 meter",
        D: "18 meter x 9 meter",
        E: "20 meter x 10 meter"
      },
      correct: "B",
      explanation: "Standar lapangan bola basket menurut FIBA berukuran panjang 28 meter dan lebar 15 meter."
    },
    {
      id: "q11", kisiNo: 31, materi: "Permainan Bola Basket", level: "C3",
      question: "Dalam pertandingan bola basket resmi menurut aturan FIBA, waktu bermain dibagi menjadi 4 quarter dengan durasi masing-masing 10 menit waktu bersih. Jika pertandingan telah menyelesaikan dua quarter pertama (babak pertama), total waktu bermain bersih yang telah dilalui adalah...",
      options: {
        A: "15 menit",
        B: "20 menit",
        C: "24 menit",
        D: "30 menit",
        E: "40 menit"
      },
      correct: "B",
      explanation: "1 quarter FIBA berdurasi 10 menit, sehingga 2 quarter FIBA berdurasi 10 menit, sehingga 2 quarter = 2 x 10 menit = 20 menit waktu bermain bersih."
    },
    {
      id: "q12", kisiNo: 35, materi: "Permainan Bola Basket", level: "C3",
      question: "Ketika seorang pemain bola basket dijaga ketat oleh pemain bertahan bertubuh tinggi di depannya, ia mengoper bola dengan cara memantulkannya ke lantai sekitar dua pertiga jarak menuju rekan setimnya. Teknik operan yang digunakan adalah...",
      options: {
        A: "Chest pass",
        B: "Overhead pass",
        C: "Bounce pass",
        D: "Baseball pass",
        E: "Hook pass"
      },
      correct: "C",
      explanation: "Bounce pass (operan pantul) digunakan untuk melewati penjagaan lawan dengan memantulkan bola ke lantai."
    },
    {
      id: "q13", kisiNo: 37, materi: "Permainan Bola Voli", level: "C1",
      question: "Permainan bola voli awalnya bernama Mintonette dan diciptakan pada tahun 1895 oleh instruktur pendidikan jasmani di Holyoke, Massachusetts yang bernama...",
      options: {
        A: "Dr. James Naismith",
        B: "William G. Morgan",
        C: "Alfred Halstead",
        D: "Jules Rimet",
        E: "Thomas Arnold"
      },
      correct: "B",
      explanation: "William G. Morgan menciptakan permainan Mintonette (cikal bakal bola voli) pada tahun 1895."
    },
    {
      id: "q14", kisiNo: 45, materi: "Permainan Bola Voli", level: "C3",
      question: "Dalam sistem rally point permainan bola voli (set 1 sampai 4), sebuah tim dinyatakan memenangkan set apabila mencapai 25 poin dengan selisih minimal 2 angka. Jika terjadi kedudukan imbang (deuce) pada skor 24–24, maka skor minimal untuk memenangkan set tersebut adalah...",
      options: {
        A: "25–24",
        B: "26–24",
        C: "25–23",
        D: "27–26",
        E: "30–29"
      },
      correct: "B",
      explanation: "Karena syarat kemenangan adalah unggul minimal 2 poin setelah deuce 24–24, maka skor minimal kemenangan adalah 26–24."
    },
    {
      id: "q15", kisiNo: 47, materi: "Permainan Bola Voli", level: "C3",
      question: "Tinggi net dalam permainan bola voli dibedakan antara kategori putra dan putri sesuai regulasi FIVB. Selisih serta ukuran tinggi net putra dan putri yang tepat adalah...",
      options: {
        A: "Putra 2,43 m dan Putri 2,24 m (selisih 19 cm)",
        B: "Putra 2,45 m dan Putri 2,25 m (selisih 20 cm)",
        C: "Putra 2,40 m dan Putri 2,20 m (selisih 20 cm)",
        D: "Putra 2,43 m dan Putri 2,30 m (selisih 13 cm)",
        E: "Putra 2,50 m dan Putri 2,24 m (selisih 26 cm)"
      },
      correct: "A",
      explanation: "Tinggi net standar FIVB adalah 2,43 meter untuk putra dan 2,24 meter untuk putri (selisih 0,19 m atau 19 cm)."
    },
    {
      id: "q16", kisiNo: 50, materi: "Permainan Bola Voli", level: "C3",
      question: "Susunan awal pemain bola voli di lapangan adalah: Posisi 1 (Andi), Posisi 2 (Budi), Posisi 3 (Candra), Posisi 4 (Deni), Posisi 5 (Eko), Posisi 6 (Fajar). Ketika tim tersebut berhasil merebut hak servis dari lawan, pemain melakukan rotasi satu langkah searah jarum jam. Pemain yang menempati posisi 1 (server) setelah rotasi adalah...",
      options: {
        A: "Fajar (dari posisi 6)",
        B: "Budi (dari posisi 2)",
        C: "Candra (dari posisi 3)",
        D: "Deni (dari posisi 4)",
        E: "Eko (dari posisi 5)"
      },
      correct: "B",
      explanation: "Rotasi bola voli dilakukan searah jarum jam: posisi 2 bergeser ke posisi 1, posisi 1 ke 6, posisi 6 ke 5, posisi 5 ke 4, posisi 4 ke 3, dan posisi 3 ke 2. Jadi Budi (posisi 2) berpindah ke posisi 1."
    }
  ];

  // State
  let questions = JSON.parse(localStorage.getItem("pjok_quiz_bank_2026")) || [...DEFAULT_QUESTIONS];
  let activeQuizList = [];
  let currentIndex = 0;
  let userAnswers = {};
  let flaggedQuestions = {};
  let quizFinished = false;
  let timerSeconds = 0;
  let timerInterval = null;
  let generatedDraftObj = null;

  function saveToStorage() {
    localStorage.setItem("pjok_quiz_bank_2026", JSON.stringify(questions));
  }

  function showToast(msg) {
    const t = document.getElementById("toast");
    t.textContent = msg;
    t.style.display = "block";
    clearTimeout(window._toastTimer);
    window._toastTimer = setTimeout(() => { t.style.display = "none"; }, 2800);
  }

  function switchTab(tabName, btnEl) {
    document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
    document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
    document.getElementById("panel-" + tabName).classList.add("active");
    if (btnEl) btnEl.classList.add("active");
    if (tabName === "bank") renderBankAndKisi();
  }

  // Populate Indikator Dropdowns
  function initDropdowns() {
    const bSel = document.getElementById("b-indikator");
    const gSel = document.getElementById("gen-indikator");
    KISI_KISI.forEach(k => {
      const optText = `No. ${k.no} [${k.level}] - ${k.sub} (${k.materi})`;
      bSel.add(new Option(optText, k.no));
      gSel.add(new Option(optText, k.no));
    });
  }

  function syncFromIndikator() {
    const no = parseInt(document.getElementById("b-indikator").value, 10);
    const k = KISI_KISI.find(item => item.no === no);
    if (k) {
      document.getElementById("b-materi").value = k.materi;
      document.getElementById("b-level").value = k.level;
    }
  }

  // QUIZ PLAYER LOGIC
  function startTimer() {
    clearInterval(timerInterval);
    timerSeconds = 0;
    updateTimerText();
    timerInterval = setInterval(() => {
      if (!quizFinished) {
        timerSeconds++;
        updateTimerText();
      }
    }, 1000);
  }

  function updateTimerText() {
    const m = String(Math.floor(timerSeconds / 60)).padStart(2, "0");
    const s = String(timerSeconds % 60).padStart(2, "0");
    document.getElementById("timer-display").textContent = `⏱️ ${m}:${s}`;
  }

  function resetQuizSession() {
    const filterMat = document.getElementById("quiz-filter-materi").value;
    activeQuizList = filterMat === "ALL"
      ? [...questions]
      : questions.filter(q => q.materi === filterMat);

    currentIndex = 0;
    userAnswers = {};
    flaggedQuestions = {};
    quizFinished = false;
    document.getElementById("quiz-result-banner").style.display = "none";
    startTimer();
    renderQuizQuestion();
  }

  function shuffleQuiz() {
    for (let i = activeQuizList.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [activeQuizList[i], activeQuizList[j]] = [activeQuizList[j], activeQuizList[i]];
    }
    currentIndex = 0;
    userAnswers = {};
    flaggedQuestions = {};
    quizFinished = false;
    document.getElementById("quiz-result-banner").style.display = "none";
    renderQuizQuestion();
    showToast("Urutan soal berhasil diacak!");
  }

  function renderQuizQuestion() {
    const workspace = document.getElementById("quiz-workspace");
    if (activeQuizList.length === 0) {
      document.getElementById("q-meta").innerHTML = "";
      document.getElementById("q-text").textContent = "Belum ada soal pada filter materi ini. Silakan tambahkan soal melalui tab Pembuat Soal.";
      document.getElementById("q-choices").innerHTML = "";
      document.getElementById("q-explanation").style.display = "none";
      document.getElementById("nav-grid").innerHTML = "";
      return;
    }

    const q = activeQuizList[currentIndex];
    const kisiObj = KISI_KISI.find(k => k.no === Number(q.kisiNo));
    const mode = document.getElementById("quiz-mode").value;
    const chosen = userAnswers[q.id];
    const reveal = quizFinished || (mode === "instant" && Boolean(chosen));

    document.getElementById("q-meta").innerHTML = `
      <span class="pill">Soal ${currentIndex + 1} dari ${activeQuizList.length}</span>
      <span class="pill">${q.materi}</span>
      <span class="pill c-level">Level ${q.level}</span>
      <span class="pill ind-pill">Kisi No. ${q.kisiNo}${kisiObj ? ": " + kisiObj.sub : ""}</span>
    `;

    document.getElementById("q-text").textContent = q.question;

    const choicesEl = document.getElementById("q-choices");
    choicesEl.innerHTML = "";
    ["A", "B", "C", "D", "E"].forEach(letter => {
      const btn = document.createElement("button");
      btn.className = "choice-btn";
      if (chosen === letter) btn.classList.add("selected");
      if (reveal) {
        if (letter === q.correct) btn.classList.add("correct-ans");
        else if (chosen === letter && letter !== q.correct) btn.classList.add("wrong-ans");
      }
      btn.innerHTML = `<span class="choice-key">${letter}</span><span>${q.options[letter] || "-"}</span>`;
      btn.onclick = () => selectAnswer(q.id, letter);
      choicesEl.appendChild(btn);
    });

    const expBox = document.getElementById("q-explanation");
    if (reveal) {
      expBox.style.display = "block";
      expBox.innerHTML = `<strong>Kunci Jawaban: ${q.correct}</strong><br>${q.explanation || "Tidak ada catatan pembahasan."}`;
    } else {
      expBox.style.display = "none";
    }

    // Navigation Grid
    const navGrid = document.getElementById("nav-grid");
    navGrid.innerHTML = "";
    activeQuizList.forEach((item, idx) => {
      const nBtn = document.createElement("button");
      nBtn.className = "nav-num";
      if (idx === currentIndex) nBtn.classList.add("current");
      if (userAnswers[item.id]) nBtn.classList.add("answered");
      if (flaggedQuestions[item.id]) nBtn.classList.add("flagged");
      nBtn.textContent = idx + 1;
      nBtn.onclick = () => { currentIndex = idx; renderQuizQuestion(); };
      navGrid.appendChild(nBtn);
    });

    const answeredCount = activeQuizList.filter(item => userAnswers[item.id]).length;
    document.getElementById("quiz-progress-text").textContent = `Terjawab: ${answeredCount} / ${activeQuizList.length} soal`;
    document.getElementById("btn-prev").disabled = currentIndex === 0;
    document.getElementById("btn-next").disabled = currentIndex === activeQuizList.length - 1;
  }

  function selectAnswer(qId, letter) {
    if (quizFinished) return;
    userAnswers[qId] = letter;
    renderQuizQuestion();
  }

  function moveQuestion(step) {
    const next = currentIndex + step;
    if (next >= 0 && next < activeQuizList.length) {
      currentIndex = next;
      renderQuizQuestion();
    }
  }

  function toggleFlag() {
    const q = activeQuizList[currentIndex];
    if (!q) return;
    flaggedQuestions[q.id] = !flaggedQuestions[q.id];
    renderQuizQuestion();
  }

  function finishQuiz() {
    if (activeQuizList.length === 0) return;
    quizFinished = true;
    clearInterval(timerInterval);

    let benar = 0;
    activeQuizList.forEach(q => {
      if (userAnswers[q.id] === q.correct) benar++;
    });
    const skor = Math.round((benar / activeQuizList.length) * 100);
    const banner = document.getElementById("quiz-result-banner");
    banner.style.display = "block";
    banner.innerHTML = `
      <h2 style="margin-bottom:6px">Hasil Evaluasi Kuis</h2>
      <p style="font-size:1.05rem">Skor Akhir: <strong style="font-size:1.3rem;color:var(--primary)">${skor} / 100</strong> (${benar} benar dari ${activeQuizList.length} soal)</p>
      <p style="font-size:0.88rem;color:var(--muted);margin-top:4px">Silakan telusuri tiap nomor soal di bawah untuk melihat kunci jawaban dan pembahasan lengkap.</p>
    `;
    renderQuizQuestion();
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  // BUILDER LOGIC
  function saveQuestion() {
    const editId = document.getElementById("edit-id").value;
    const kisiNo = parseInt(document.getElementById("b-indikator").value, 10);
    const materi = document.getElementById("b-materi").value;
    const level = document.getElementById("b-level").value;
    const questionText = document.getElementById("b-question").value.trim();
    const options = {
      A: document.getElementById("opt-A").value.trim(),
      B: document.getElementById("opt-B").value.trim(),
      C: document.getElementById("opt-C").value.trim(),
      D: document.getElementById("opt-D").value.trim(),
      E: document.getElementById("opt-E").value.trim()
    };
    const correct = document.querySelector('input[name="correct-opt"]:checked').value;
    const explanation = document.getElementById("b-explanation").value.trim();

    if (!questionText || !options.A || !options.B || !options.C || !options.D || !options.E) {
      alert("Harap lengkapi pertanyaan dan seluruh pilihan jawaban A sampai E.");
      return;
    }

    if (editId) {
      const idx = questions.findIndex(q => q.id === editId);
      if (idx !== -1) {
        questions[idx] = { id: editId, kisiNo, materi, level, question: questionText, options, correct, explanation };
      }
      showToast("Soal berhasil diperbarui!");
    } else {
      questions.push({
        id: "q_" + Date.now(),
        kisiNo,
        materi,
        level,
        question: questionText,
        options,
        correct,
        explanation
      });
      showToast("Soal baru berhasil ditambahkan ke Bank Soal!");
    }

    saveToStorage();
    clearBuilder();
    resetQuizSession();
  }

  function clearBuilder() {
    document.getElementById("edit-id").value = "";
    document.getElementById("builder-title").textContent = "Tambah / Edit Soal Pilihan Ganda (A–E)";
    document.getElementById("b-question").value = "";
    ["A", "B", "C", "D", "E"].forEach(l => document.getElementById("opt-" + l).value = "");
    document.querySelector('input[name="correct-opt"][value="A"]').checked = true;
    document.getElementById("b-explanation").value = "";
  }

  function editQuestion(id) {
    const q = questions.find(item => item.id === id);
    if (!q) return;
    document.getElementById("edit-id").value = q.id;
    document.getElementById("builder-title").textContent = "Edit Soal (ID: " + q.id + ")";
    document.getElementById("b-indikator").value = q.kisiNo;
    document.getElementById("b-materi").value = q.materi;
    document.getElementById("b-level").value = q.level;
    document.getElementById("b-question").value = q.question;
    ["A", "B", "C", "D", "E"].forEach(l => document.getElementById("opt-" + l).value = q.options[l] || "");
    document.querySelector(`input[name="correct-opt"][value="${q.correct}"]`).checked = true;
    document.getElementById("b-explanation").value = q.explanation || "";

    switchTab("builder", document.querySelectorAll(".tab-btn")[1]);
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  function deleteQuestion(id) {
    if (!confirm("Hapus soal ini dari bank soal?")) return;
    questions = questions.filter(q => q.id !== id);
    saveToStorage();
    renderBankAndKisi();
    resetQuizSession();
    showToast("Soal dihapus.");
  }

  function createFromKisi(no) {
    clearBuilder();
    document.getElementById("b-indikator").value = no;
    syncFromIndikator();
    switchTab("builder", document.querySelectorAll(".tab-btn")[1]);
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  // BANK & KISI-KISI RENDER
  function renderBankAndKisi() {
    const search = document.getElementById("search-bank").value.toLowerCase();
    const fMat = document.getElementById("filter-bank-materi").value;
    const fLev = document.getElementById("filter-bank-level").value;

    const filteredQ = questions.filter(q => {
      const matchMat = fMat === "ALL" || q.materi === fMat;
      const matchLev = fLev === "ALL" || q.level === fLev;
      const matchTxt = !search || q.question.toLowerCase().includes(search) || String(q.kisiNo) === search;
      return matchMat && matchLev && matchTxt;
    });

    document.getElementById("saved-count").textContent = filteredQ.length;
    const listEl = document.getElementById("saved-questions-list");
    listEl.innerHTML = "";

    if (filteredQ.length === 0) {
      listEl.innerHTML = `<p style="color:var(--muted)">Tidak ada soal yang sesuai filter.</p>`;
    } else {
      filteredQ.forEach((q, i) => {
        const div = document.createElement("div");
        div.style.cssText = "border:1px solid var(--border);border-radius:10px;padding:14px;margin-bottom:12px;background:#fff";
        div.innerHTML = `
          <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px;margin-bottom:8px">
            <div>
              <span class="pill">No. ${i + 1}</span>
              <span class="pill">${q.materi}</span>
              <span class="pill c-level">${q.level}</span>
              <span class="pill ind-pill">Kisi #${q.kisiNo}</span>
            </div>
            <div class="no-print" style="display:flex;gap:6px">
              <button class="btn btn-outline btn-sm" onclick="editQuestion('${q.id}')">✏️ Edit</button>
              <button class="btn btn-danger btn-sm" onclick="deleteQuestion('${q.id}')">🗑️ Hapus</button>
            </div>
          </div>
          <p style="font-weight:600;margin-bottom:8px">${q.question}</p>
          <ul style="list-style:none;font-size:0.9rem;margin-bottom:6px">
            ${["A","B","C","D","E"].map(l => `<li style="${l === q.correct ? 'color:var(--success);font-weight:700' : ''}">${l}. ${q.options[l]} ${l === q.correct ? '✓' : ''}</li>`).join("")}
          </ul>
          ${q.explanation ? `<div style="font-size:0.83rem;color:var(--muted)"><em>Pembahasan: ${q.explanation}</em></div>` : ""}
        `;
        listEl.appendChild(div);
      });
    }

    // Render 50 Kisi-Kisi Table
    const tbody = document.getElementById("kisi-table-body");
    tbody.innerHTML = "";
    KISI_KISI.filter(k => {
      const matchMat = fMat === "ALL" || k.materi === fMat;
      const matchLev = fLev === "ALL" || k.level === fLev;
      const matchTxt = !search || k.sub.toLowerCase().includes(search) || k.indikator.toLowerCase().includes(search) || String(k.no) === search;
      return matchMat && matchLev && matchTxt;
    }).forEach(k => {
      const count = questions.filter(q => Number(q.kisiNo) === k.no).length;
      const tr = document.createElement("tr");
      tr.innerHTML = `
        <td><strong>${k.no}</strong></td>
        <td>${k.materi}</td>
        <td><strong>${k.sub}</strong><br><span style="color:var(--muted);font-size:0.83rem">${k.indikator}</span></td>
        <td><span class="pill c-level">${k.level}</span></td>
        <td>${count > 0 ? `<span style="color:var(--success);font-weight:700">✔ ${count} Soal</span>` : `<span style="color:var(--muted)">Kosong</span>`}</td>
        <td><button class="btn btn-primary btn-sm" onclick="createFromKisi(${k.no})">+ Buat Soal</button></td>
      `;
      tbody.appendChild(tr);
    });
  }

  // GENERATOR KERANGKA C1-C4
  function generateDraft() {
    const no = parseInt(document.getElementById("gen-indikator").value, 10);
    const k = KISI_KISI.find(item => item.no === no);
    if (!k) return;

    const stemTemplates = {
      C1: `Berdasarkan materi ${k.materi} mengenai ${k.sub.toLowerCase()}, pernyataan atau data yang paling tepat adalah...`,
      C2: `Perhatikan konsep ${k.sub.toLowerCase()} dalam ruang lingkup ${k.materi}. Penjelasan yang paling sesuai dengan indikator "${k.indikator}" adalah...`,
      C3: `Ilustrasi Kasus/Gerakan:\nSeorang peserta didik kelas X sedang mempraktikkan atau mengamati situasi terkait ${k.sub.toLowerCase()} pada materi ${k.materi}. Berdasarkan situasi tersebut, tindakan atau identifikasi yang paling tepat adalah...`,
      C4: `Studi Analisis:\nDalam kehidupan sehari-hari maupun pertandingan, permasalahan terkait ${k.sub.toLowerCase()} sering terjadi. Berdasarkan analisis hubungan sebab-akibat sesuai materi ${k.materi}, kesimpulan yang paling tepat adalah...`
    };

    generatedDraftObj = {
      kisiNo: k.no,
      materi: k.materi,
      level: k.level,
      question: stemTemplates[k.level] || stemTemplates.C2,
      options: {
        A: `[Isi jawaban tepat sesuai indikator: ${k.sub}]`,
        B: "[Isi pengecoh 1 yang mirip secara konsep]",
        C: "[Isi pengecoh 2 yang kurang tepat]",
        D: "[Isi pengecoh 3 yang bertentangan dengan aturan]",
        E: "[Isi pengecoh 4 yang tidak relevan]"
      },
      explanation: `Mengacu pada indikator kisi-kisi nomor ${k.no} (${k.sub}) pada level kognitif ${k.level}.`
    };

    document.getElementById("gen-meta").textContent = `Kerangka Soal Kisi-Kisi No. ${k.no} | ${k.materi} | Level ${k.level}`;
    document.getElementById("gen-output").textContent =
      `Pertanyaan:\n${generatedDraftObj.question}\n\n` +
      `A. ${generatedDraftObj.options.A}\n` +
      `B. ${generatedDraftObj.options.B}\n` +
      `C. ${generatedDraftObj.options.C}\n` +
      `D. ${generatedDraftObj.options.D}\n` +
      `E. ${generatedDraftObj.options.E}`;
    document.getElementById("gen-preview").style.display = "block";
  }

  function sendDraftToBuilder() {
    if (!generatedDraftObj) return;
    clearBuilder();
    document.getElementById("b-indikator").value = generatedDraftObj.kisiNo;
    document.getElementById("b-materi").value = generatedDraftObj.materi;
    document.getElementById("b-level").value = generatedDraftObj.level;
    document.getElementById("b-question").value = generatedDraftObj.question;
    ["A","B","C","D","E"].forEach(l => document.getElementById("opt-" + l).value = generatedDraftObj.options[l]);
    document.getElementById("b-explanation").value = generatedDraftObj.explanation;

    switchTab("builder", document.querySelectorAll(".tab-btn")[1]);
    showToast("Kerangka soal dimuat ke editor. Silakan lengkapi opsi jawaban!");
  }

  // EXPORT & IMPORT JSON
  function exportJSON() {
    const blob = new Blob([JSON.stringify(questions, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "Bank_Soal_PSAS_PJOK_2026.json";
    a.click();
    URL.revokeObjectURL(url);
  }

  function importJSON(event) {
    const file = event.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = e => {
      try {
        const imported = JSON.parse(e.target.result);
        if (Array.isArray(imported)) {
          questions = imported;
          saveToStorage();
          renderBankAndKisi();
          resetQuizSession();
          showToast(`Berhasil mengimpor ${imported.length} soal!`);
        } else {
          alert("Format JSON tidak valid.");
        }
      } catch (err) {
        alert("Gagal membaca file JSON.");
      }
    };
    reader.readAsText(file);
  }

  // Initialize App
  initDropdowns();
  resetQuizSession();
  renderBankAndKisi();
</script>
</body>
</html>
