<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Media Pembelajaran: Teks Eksplanasi Fenomena Alam</title>
    <style>
        /* ================= VARIABLES & RESET ================= */
        :root {
            --primary: #2563eb;       /* Blue 600 */
            --primary-hover: #1d4ed8; /* Blue 700 */
            --primary-light: #dbeafe; /* Blue 100 */
            --secondary: #3b82f6;     /* Blue 500 */
            --bg-color: #f8fafc;      /* Slate 50 */
            --card-bg: #ffffff;
            --text-main: #1e293b;     /* Slate 800 */
            --text-muted: #64748b;    /* Slate 500 */
            --success: #10b981;
            --danger: #ef4444;
            --warning: #f59e0b;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            --radius: 12px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* ================= LOADING ANIMATION ================= */
        #loader {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: var(--card-bg);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            transition: opacity 0.5s;
        }
        .spinner {
            width: 50px; height: 50px;
            border: 5px solid var(--primary-light);
            border-top: 5px solid var(--primary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        /* ================= HEADER & NAV ================= */
        header {
            background: var(--card-bg);
            padding: 15px 20px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .header-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .title-area h1 {
            font-size: 1.2rem;
            color: var(--primary);
        }
        .title-area p {
            font-size: 0.85rem;
            color: var(--text-muted);
        }
        .controls button {
            background: var(--bg-color);
            border: 1px solid #e2e8f0;
            padding: 8px 12px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            transition: all 0.2s;
            margin-left: 5px;
        }
        .controls button:hover {
            background: var(--primary-light);
            color: var(--primary);
        }

        /* Progress Bar */
        .progress-container {
            width: 100%;
            background: #e2e8f0;
            height: 8px;
            border-radius: 4px;
            overflow: hidden;
            margin-top: 5px;
        }
        .progress-bar {
            height: 100%;
            background: var(--primary);
            width: 12.5%;
            transition: width 0.4s ease;
        }
        
        /* Step Navigation (Desktop) */
        .step-nav {
            display: flex;
            gap: 10px;
            overflow-x: auto;
            padding-bottom: 5px;
            scrollbar-width: none;
        }
        .step-nav::-webkit-scrollbar { display: none; }
        .step-btn {
            padding: 8px 15px;
            background: var(--bg-color);
            border: none;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-muted);
            cursor: pointer;
            white-space: nowrap;
            transition: 0.3s;
        }
        .step-btn.active {
            background: var(--primary);
            color: white;
        }

        /* ================= LAYOUT & CARDS ================= */
        main {
            max-width: 900px;
            margin: 20px auto;
            padding: 0 15px;
            min-height: 70vh;
        }
        .section-container {
            display: none;
            animation: slideUp 0.5s ease;
        }
        .section-container.active {
            display: block;
        }
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .card {
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            padding: 25px;
            margin-bottom: 20px;
        }
        .card-title {
            font-size: 1.5rem;
            color: var(--primary);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* ================= TYPOGRAPHY & MEDIA ================= */
        .video-wrapper {
            position: relative;
            padding-bottom: 56.25%; /* 16:9 */
            height: 0;
            border-radius: 8px;
            overflow: hidden;
            margin-bottom: 20px;
            background: #000;
        }
        .video-wrapper iframe {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            border: 0;
        }
        
        /* ================= FORMS & BUTTONS ================= */
        .btn-primary {
            background: var(--primary);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s;
            width: 100%;
            margin-top: 15px;
        }
        .btn-primary:hover { background: var(--primary-hover); }
        .btn-primary:disabled { background: #94a3b8; cursor: not-allowed; }
        
        .btn-nav-group {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
            gap: 15px;
        }
        .btn-outline {
            background: transparent;
            color: var(--primary);
            border: 2px solid var(--primary);
            padding: 10px 20px;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.3s;
            flex: 1;
            text-align: center;
            text-decoration: none;
        }
        .btn-outline:hover {
            background: var(--primary-light);
        }

        textarea, input[type="text"] {
            width: 100%;
            padding: 12px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            margin-bottom: 15px;
            font-size: 1rem;
            resize: vertical;
        }
        textarea:focus, input[type="text"]:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px var(--primary-light);
        }

        /* ================= SPECIFIC FEATURES ================= */
        /* Polling / Radio Cards */
        .radio-group { display: flex; flex-direction: column; gap: 10px; }
        .radio-card {
            border: 2px solid #e2e8f0;
            border-radius: 8px;
            padding: 15px;
            cursor: pointer;
            transition: 0.2s;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .radio-card:hover { border-color: var(--primary-light); background: var(--primary-light); }
        .radio-card input[type="radio"] { display: none; }
        .radio-card.selected { border-color: var(--primary); background: var(--primary-light); }
        
        /* Text Highlight Feature */
        .text-content { line-height: 1.8; font-size: 1.05rem; }
        .hl-btn-group { display: flex; gap: 10px; margin-bottom: 15px; flex-wrap: wrap; }
        .hl-btn {
            padding: 6px 12px; border-radius: 20px; border: 1px solid #ccc; cursor: pointer; font-size: 0.9rem; background: white;
        }
        .hl-btn.active-umum { background: #fef08a; border-color: #eab308; }
        .hl-btn.active-penjelas { background: #bbf7d0; border-color: #22c55e; }
        .hl-btn.active-interpretasi { background: #fbcfe8; border-color: #ec4899; }
        
        .part-umum.highlighted { background: #fef08a; border-radius: 4px; padding: 2px; transition: 0.3s; }
        .part-penjelas.highlighted { background: #bbf7d0; border-radius: 4px; padding: 2px; transition: 0.3s; }
        .part-interpretasi.highlighted { background: #fbcfe8; border-radius: 4px; padding: 2px; transition: 0.3s; }

        /* Tooltip & Modal */
        .has-tooltip {
            border-bottom: 2px dashed var(--primary);
            cursor: help;
            position: relative;
            color: var(--primary);
            font-weight: 600;
        }
        
        .modal-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5); z-index: 1000;
            display: none; justify-content: center; align-items: center;
        }
        .modal-content {
            background: white; padding: 25px; border-radius: var(--radius);
            max-width: 400px; width: 90%; box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            animation: popIn 0.3s ease;
            text-align: center;
        }
        @keyframes popIn {
            from { transform: scale(0.8); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        /* Drag & Drop */
        .dnd-container { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-top: 20px; }
        .items-pool { display: flex; flex-direction: column; gap: 10px; background: var(--bg-color); padding: 15px; border-radius: 8px;}
        .dnd-item { background: white; padding: 10px; border-radius: 6px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); cursor: grab; border: 2px solid transparent; text-align: center; font-size: 0.9rem; user-select: none; }
        .dnd-item:active { cursor: grabbing; }
        .dnd-item.selected { border-color: var(--primary); transform: scale(1.02); }
        .drop-zones { display: flex; flex-direction: column; gap: 15px; }
        .drop-zone { border: 2px dashed #cbd5e1; border-radius: 8px; padding: 15px; min-height: 100px; display: flex; flex-direction: column; gap: 10px; transition: 0.3s; }
        .drop-zone.highlight { background: var(--primary-light); border-color: var(--primary); }
        .drop-zone h4 { margin-bottom: 10px; color: var(--text-muted); text-align: center; }

        /* True/False Cards (Step 4) */
        .statement-card { background: #f1f5f9; border-radius: 8px; padding: 15px; margin-bottom: 15px; border-left: 4px solid var(--primary); }
        .tf-buttons { display: flex; gap: 10px; margin-top: 10px; }
        .btn-tf { flex: 1; padding: 8px; border: 2px solid #cbd5e1; border-radius: 6px; background: white; cursor: pointer; font-weight: bold; transition: 0.2s; }
        .btn-tf:hover { background: #e2e8f0; }
        .btn-tf.selected-correct { background: #d1fae5; border-color: var(--success); color: #065f46; }
        .btn-tf.selected-wrong { background: #fee2e2; border-color: var(--danger); color: #991b1b; }
        .tf-feedback { margin-top: 10px; font-size: 0.9rem; }

        /* Quiz */
        .quiz-question { margin-bottom: 20px; display: none; }
        .quiz-question.active { display: block; }
        .quiz-option {
            background: white; border: 2px solid #e2e8f0; padding: 12px 15px; border-radius: 8px; margin-bottom: 10px; cursor: pointer; transition: 0.2s;
        }
        .quiz-option:hover { background: var(--primary-light); }
        .quiz-option.correct { background: #d1fae5; border-color: var(--success); color: #065f46; }
        .quiz-option.wrong { background: #fee2e2; border-color: var(--danger); color: #991b1b; }

        /* Result Cards */
        .result-box { background: var(--primary-light); border-left: 4px solid var(--primary); padding: 15px; border-radius: 0 8px 8px 0; margin-top: 15px; display: none; }

        /* Leaderboard & Podium */
        .leaderboard-container { margin-top: 30px; display: none; background: #f8fafc; padding: 20px; border-radius: 8px; border: 1px solid #e2e8f0; }
        .podium-wrapper { display: flex; justify-content: center; align-items: flex-end; gap: 10px; margin: 40px 0 20px 0; height: 160px; }
        .podium-col { display: flex; flex-direction: column; align-items: center; justify-content: flex-end; width: 30%; max-width: 90px; }
        .podium-name { font-size: 0.85rem; font-weight: 600; text-align: center; margin-bottom: 8px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; width: 100%; }
        .podium-score { font-size: 0.8rem; font-weight: bold; color: var(--primary); margin-bottom: 5px; }
        .podium-box { width: 100%; display: flex; justify-content: center; align-items: flex-start; padding-top: 10px; color: white; font-size: 1.5rem; font-weight: bold; border-top-left-radius: 8px; border-top-right-radius: 8px; box-shadow: 0 -4px 6px -1px rgba(0,0,0,0.1); }
        .podium-1 { height: 120px; background: linear-gradient(45deg, #fbbf24, #f59e0b); }
        .podium-2 { height: 90px; background: linear-gradient(45deg, #94a3b8, #64748b); }
        .podium-3 { height: 70px; background: linear-gradient(45deg, #b45309, #92400e); }
        
        .lb-list { max-height: 250px; overflow-y: auto; background: white; border-radius: 8px; border: 1px solid #cbd5e1; }
        .lb-item { display: flex; align-items: center; padding: 12px 15px; border-bottom: 1px solid #e2e8f0; }
        .lb-item:last-child { border-bottom: none; }
        .lb-rank { font-weight: bold; width: 35px; color: var(--text-muted); }
        .lb-name { flex: 1; font-weight: 600; }
        .lb-score { font-weight: bold; color: var(--primary); }

        /* ================= RESPONSIVE ================= */
        @media (max-width: 768px) {
            .header-top { flex-direction: column; align-items: flex-start; gap: 10px; }
            .controls { align-self: flex-end; margin-top: -40px; }
            .dnd-container { grid-template-columns: 1fr; }
            .btn-nav-group { flex-direction: column-reverse; }
        }
    </style>
</head>
<body>

    <!-- Loading Animation -->
    <div id="loader">
        <div class="spinner"></div>
        <h2 style="margin-top: 20px; color: var(--primary);">Memuat Modul...</h2>
    </div>

    <!-- Audio Elements (Dummy BGM offline-safe) -->
    <audio id="bgm" loop>
        <source src="https://cdn.pixabay.com/download/audio/2022/01/18/audio_d0a13f69d2.mp3?filename=calm-acoustic-background-music-114409.mp3" type="audio/mpeg">
    </audio>

    <!-- Header & Navigation -->
    <header>
        <div class="header-top">
            <div class="title-area">
                <h1>Teks Eksplanasi Fenomena Alam</h1>
                <p>Kelas IX SMP • Modul Interaktif</p>
            </div>
            <div class="controls">
                <button id="btn-bgm" title="Toggle Music">🎵 Off</button>
                <button id="btn-fullscreen" title="Fullscreen">🔲</button>
            </div>
        </div>
        
        <!-- Step Indicator -->
        <div class="step-nav" id="step-nav">
            <button class="step-btn active" onclick="goToStep(1)">1. Pembuka</button>
            <button class="step-btn" onclick="goToStep(2)">2. Eksplorasi</button>
            <button class="step-btn" onclick="goToStep(3)">3. Analisis</button>
            <button class="step-btn" onclick="goToStep(4)">4. Refleksi</button>
            <button class="step-btn" onclick="goToStep(5)">5. Diskusi</button>
            <button class="step-btn" onclick="goToStep(6)">6. Produksi</button>
            <button class="step-btn" onclick="goToStep(7)">7. Evaluasi</button>
            <button class="step-btn" onclick="goToStep(8)">8. Penutup</button>
        </div>
        <div class="progress-container">
            <div class="progress-bar" id="main-progress"></div>
        </div>
    </header>

    <main>
        <!-- ================= STEP 1: PEMBUKA ================= -->
        <section id="step-1" class="section-container active">
            <div class="card">
                <h2 class="card-title">🌟 Mari Mengamati</h2>
                <p>Perhatikan gambar dan ilustrasi peristiwa alam di bawah ini dengan saksama.</p>
                
                <div style="text-align: center; margin-bottom: 20px; background: var(--bg-color); padding: 10px; border-radius: 8px;">
                    <!-- Gambar Ilustrasi / Infografis -->
                    <img src="https://imgur.com/er4wlEi.png" 
                         alt="Ilustrasi Bencana Alam" 
                         style="width: 100%; max-height: 400px; object-fit: cover; border-radius: 6px; box-shadow: var(--shadow);" 
                         onerror="this.onerror=null;this.src='https://via.placeholder.com/800x400.png?text=Infografis+Bencana+Alam';">
                    <p style="font-size: 0.85rem; color: var(--text-muted); margin-top: 10px;">Ilustrasi: Bencana Alam Banjir Bandang dan Kerusakan Lingkungan</p>
                </div>

                <div class="interactive-area" id="poll-area-1">
                    <h3>Apa perasaan utamamu setelah melihat gambar tersebut?</h3>
                    <div class="radio-group" style="margin-top: 15px;">
                        <label class="radio-card">
                            <input type="radio" name="feelings" value="Sedih">
                            <span>😢 Sedih dan kasihan melihat dampaknya</span>
                        </label>
                        <label class="radio-card">
                            <input type="radio" name="feelings" value="Takut">
                            <span>😨 Takut hal itu terjadi di daerahku</span>
                        </label>
                        <label class="radio-card">
                            <input type="radio" name="feelings" value="Peduli">
                            <span>🤝 Ingin segera membantu para korban</span>
                        </label>
                    </div>
                    <button class="btn-primary" onclick="submitPoll('feelings', 'poll-result-1')">Kirim Respons</button>
                </div>
                
                <div id="poll-result-1" class="result-box">
                    <strong>Terima kasih atas empatimu!</strong> 
                    <p>Banyak temanmu yang juga merasa <span id="res-feelings-txt"></span>. Bencana alam memang memicu rasa kemanusiaan kita. Mari kita pelajari mengapa fenomena ini bisa terjadi.</p>
                </div>
            </div>
            
            <div class="btn-nav-group">
                <div></div> <!-- Placeholder left -->
                <button class="btn-primary" style="width: auto;" onclick="goToStep(2)">Lanjut ke Eksplorasi ➡️</button>
            </div>
        </section>

        <!-- ================= STEP 2: EKSPLORASI TEKS ================= -->
        <section id="step-2" class="section-container">
            <div class="card">
                <h2 class="card-title">🔍 Membedah Teks Eksplanasi</h2>
                <p>Teks eksplanasi bertujuan menjelaskan <strong>proses terjadinya</strong> fenomena alam atau sosial. Mari kita analisis strukturnya.</p>
                
                <div style="background: var(--bg-color); padding: 15px; border-radius: 8px; margin: 15px 0;">
                    <strong>Interaksi:</strong> Klik tombol di bawah untuk mewarnai bagian-bagian struktur teks eksplanasi. Klik teks yang <span class="has-tooltip" onclick="showTooltip('Erosi: Pengikisan permukaan tanah, yang biasanya disebabkan oleh hantaman dan aliran air hujan yang deras.')">bergaris bawah</span> untuk melihat maknanya.
                </div>

                <div class="hl-btn-group">
                    <button class="hl-btn" onclick="toggleHighlight('umum', this)">Pernyataan Umum</button>
                    <button class="hl-btn" onclick="toggleHighlight('penjelas', this)">Deretan Penjelas</button>
                    <button class="hl-btn" onclick="toggleHighlight('interpretasi', this)">Interpretasi (Simpulan)</button>
                </div>

                <div class="card text-content" style="border: 1px solid #e2e8f0; box-shadow: none;">
                    <h3 style="text-align: center; margin-bottom: 10px;">Terjadinya Banjir Bandang</h3>
                    <p class="part-umum">Banjir bandang adalah peristiwa terendamnya suatu daerah oleh air bervolume besar yang datang secara tiba-tiba dengan debit yang sangat cepat. Bencana ini sering kali membawa material seperti lumpur, batu, dan batang pohon.</p>
                    <br>
                    <p class="part-penjelas">Proses terjadinya banjir bandang umumnya dipicu oleh hujan lebat yang turun terus-menerus di daerah hulu sungai atau pegunungan. Hujan ini menyebabkan tanah menjadi jenuh air sehingga tidak mampu lagi menyerap. Akibatnya, terjadi <span class="has-tooltip" onclick="showTooltip('Limpasan permukaan: Air hujan yang mengalir di atas permukaan tanah karena tanah sudah tidak mampu menyerap air tersebut.')">limpasan permukaan</span> yang masif. Selain faktor alam, penggundulan hutan menyebabkan hilangnya akar pohon yang berfungsi menahan air dan tanah, sehingga memicu <span class="has-tooltip" onclick="showTooltip('Erosi: Pengikisan permukaan tanah, yang biasanya disebabkan oleh hantaman dan aliran air hujan yang deras.')">erosi</span> parah.</p>
                    <br>
                    <p class="part-interpretasi">Kesimpulannya, banjir bandang bukan sekadar fenomena alam biasa, melainkan sering kali diperparah oleh aktivitas manusia yang merusak lingkungan. Oleh karena itu, menjaga kelestarian hutan dan daerah resapan air sangatlah krusial untuk mencegah bencana ini.</p>
                </div>
            </div>

            <div class="btn-nav-group">
                <button class="btn-outline" onclick="goToStep(1)">⬅️ Kembali</button>
                <button class="btn-primary" style="width: auto; margin-top: 0;" onclick="goToStep(3)">Lanjut ke Analisis ➡️</button>
            </div>
        </section>

        <!-- ================= STEP 3: ANALISIS INFORMASI ================= -->
        <section id="step-3" class="section-container">
            <div class="card">
                <h2 class="card-title">🧠 Analisis Hubungan Kausalitas</h2>
                <p>Teks eksplanasi kaya akan hubungan sebab-akibat. <br><strong>Instruksi:</strong> Tarik dan lepas (drag & drop) atau ketuk kalimat dari Kotak Pilihan, lalu masukkan ke area Fakta atau Opini.</p>

                <div class="dnd-container">
                    <div class="items-pool" id="pool" ondrop="drop(event)" ondragover="allowDrop(event)">
                        <h4 style="color:var(--text-muted)">Kotak Pilihan:</h4>
                        <div class="dnd-item" id="drag1" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Hutan gundul tidak bisa menahan air hujan."</div>
                        <div class="dnd-item" id="drag2" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Pemerintah kurang tegas menghukum pembalak liar."</div>
                        <div class="dnd-item" id="drag3" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Debit air sungai meningkat secara drastis."</div>
                        <div class="dnd-item" id="drag4" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Seharusnya warga lebih sadar akan lingkungan."</div>
                    </div>
                    
                    <div class="drop-zones">
                        <div class="drop-zone" id="zone-fakta" onclick="placeItem(this)" ondrop="drop(event)" ondragover="allowDrop(event)">
                            <h4>📌 FAKTA (Keadaan Nyata)</h4>
                        </div>
                        <div class="drop-zone" id="zone-opini" onclick="placeItem(this)" ondrop="drop(event)" ondragover="allowDrop(event)">
                            <h4>💭 OPINI (Pendapat/Saran)</h4>
                        </div>
                    </div>
                </div>
                
                <button class="btn-primary" onclick="checkFaktaOpini()">Cek Jawaban</button>
                <div id="dnd-feedback" class="result-box"></div>

            </div>

            <div class="btn-nav-group">
                <button class="btn-outline" onclick="goToStep(2)">⬅️ Kembali</button>
                <button class="btn-primary" style="width: auto; margin-top: 0;" onclick="goToStep(4)">Lanjut ke Refleksi ➡️</button>
            </div>
        </section>

        <!-- ================= STEP 4: REFLEKSI EMOSI & SIKAP ================= -->
        <section id="step-4" class="section-container">
            <div class="card">
                <h2 class="card-title">❤️ Mengasah Empati</h2>
                <p>Tentukan apakah kalimat simpati dan tindakan di bawah ini sudah tepat (Benar) atau kurang tepat (Salah) dalam merespons bencana alam.</p>
                
                <div style="margin-top: 20px;">
                    <!-- Pernyataan 1 -->
                    <div class="statement-card">
                        <p><strong>Pernyataan 1:</strong> "Saya turut berduka atas musibah yang menimpa warga. Semoga semua korban segera mendapatkan bantuan dan perlindungan."</p>
                        <div class="tf-buttons">
                            <button class="btn-tf" onclick="checkTF(this, true)">Benar</button>
                            <button class="btn-tf" onclick="checkTF(this, false)">Salah</button>
                        </div>
                        <div class="tf-feedback" style="display:none;" data-correct-msg="Ini adalah bentuk simpati yang tulus dan mendoakan kebaikan bagi korban." data-wrong-msg="Kalimat ini sebenarnya sudah sangat baik dan menunjukkan simpati yang tepat."></div>
                    </div>

                    <!-- Pernyataan 2 -->
                    <div class="statement-card">
                        <p><strong>Pernyataan 2:</strong> "Menyebarkan foto-foto korban bencana yang menyedihkan dan tidak tersensor di media sosial agar cepat viral."</p>
                        <div class="tf-buttons">
                            <button class="btn-tf" onclick="checkTF(this, false)">Benar</button>
                            <button class="btn-tf" onclick="checkTF(this, true)">Salah</button>
                        </div>
                        <div class="tf-feedback" style="display:none;" data-correct-msg="Tepat sekali! Menyebarkan foto korban yang tidak tersensor melanggar etika dan tidak menghargai privasi korban." data-wrong-msg="Tindakan ini tidak etis. Kita harus menjaga privasi dan perasaan keluarga korban dengan tidak menyebarkan foto tragis."></div>
                    </div>

                    <!-- Pernyataan 3 -->
                    <div class="statement-card">
                        <p><strong>Pernyataan 3:</strong> "Mengumpulkan pakaian layak pakai dan menyisihkan sebagian uang saku untuk disumbangkan ke posko bencana terdekat."</p>
                        <div class="tf-buttons">
                            <button class="btn-tf" onclick="checkTF(this, true)">Benar</button>
                            <button class="btn-tf" onclick="checkTF(this, false)">Salah</button>
                        </div>
                        <div class="tf-feedback" style="display:none;" data-correct-msg="Tindakan nyata yang sangat baik dan bermanfaat langsung bagi para korban." data-wrong-msg="Ini adalah tindakan yang benar dan sangat dianjurkan sebagai wujud kepedulian sosial pelajar."></div>
                    </div>
                </div>
            </div>

            <div class="btn-nav-group">
                <button class="btn-outline" onclick="goToStep(3)">⬅️ Kembali</button>
                <button class="btn-primary" style="width: auto; margin-top: 0;" onclick="goToStep(5)">Lanjut ke Diskusi ➡️</button>
            </div>
        </section>

        <!-- ================= STEP 5: DISKUSI PRO & KONTRA ================= -->
        <section id="step-5" class="section-container">
            <div class="card">
                <h2 class="card-title">⚖️ Ruang Diskusi Kritis</h2>
                
                <div style="background: #fffbeb; border-left: 4px solid var(--warning); padding: 15px; border-radius: 4px; margin-bottom: 20px;">
                    <strong>STUDI KASUS:</strong><br>
                    Pemerintah berencana membangun bendungan raksasa untuk mengatasi banjir tahunan. Namun, proyek ini mengharuskan penggusuran tiga desa bersejarah dan merusak sebagian ekosistem sungai.
                </div>

                <p style="margin-bottom: 15px;"><strong>Instruksi:</strong> Tarik dan lepas (drag & drop) atau ketuk 10 alasan di bawah ini untuk mengelompokkannya ke dalam kotak <strong>PRO (Setuju)</strong> atau <strong>KONTRA (Tidak Setuju)</strong> terhadap pembangunan bendungan.</p>

                <div class="dnd-container">
                    <div class="items-pool" id="pool-pk" ondrop="drop(event)" ondragover="allowDrop(event)">
                        <h4 style="color:var(--text-muted)">Acak Alasan:</h4>
                        <div class="dnd-item" id="drag-pk-1" data-type="pro" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Mencegah banjir bandang yang rutin merendam kota."</div>
                        <div class="dnd-item" id="drag-pk-2" data-type="kontra" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Warga desa kehilangan tanah kelahiran dan mata pencaharian."</div>
                        <div class="dnd-item" id="drag-pk-3" data-type="pro" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Mampu menampung cadangan air bersih untuk jutaan warga."</div>
                        <div class="dnd-item" id="drag-pk-4" data-type="kontra" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Menghilangkan warisan budaya dari tiga desa bersejarah."</div>
                        <div class="dnd-item" id="drag-pk-5" data-type="pro" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Dapat dimanfaatkan sebagai Pembangkit Listrik Tenaga Air (PLTA)."</div>
                        <div class="dnd-item" id="drag-pk-6" data-type="kontra" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Merusak habitat alami hewan dan tumbuhan di sekitar sungai."</div>
                        <div class="dnd-item" id="drag-pk-7" data-type="pro" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Mengurangi kerugian ekonomi berskala besar akibat banjir."</div>
                        <div class="dnd-item" id="drag-pk-8" data-type="kontra" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Ganti rugi seringkali tidak sebanding dengan kerugian moral."</div>
                        <div class="dnd-item" id="drag-pk-9" data-type="pro" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Menciptakan lapangan kerja baru selama proyek pembangunan."</div>
                        <div class="dnd-item" id="drag-pk-10" data-type="kontra" draggable="true" ondragstart="dragStart(event)" onclick="selectItem(this)">"Mengganggu aliran sedimen alami ke wilayah hilir sungai."</div>
                    </div>
                    
                    <div class="drop-zones">
                        <div class="drop-zone" id="zone-pro" onclick="placeItem(this)" ondrop="drop(event)" ondragover="allowDrop(event)">
                            <h4>✅ PRO (Setuju)</h4>
                        </div>
                        <div class="drop-zone" id="zone-kontra" onclick="placeItem(this)" ondrop="drop(event)" ondragover="allowDrop(event)">
                            <h4>❌ KONTRA (Tidak Setuju)</h4>
                        </div>
                    </div>
                </div>
                
                <button class="btn-primary" onclick="checkProKontra()">Cek Pengelompokan</button>
                <div id="diskusi-result" class="result-box"></div>
            </div>

            <div class="btn-nav-group">
                <button class="btn-outline" onclick="goToStep(4)">⬅️ Kembali</button>
                <button class="btn-primary" style="width: auto; margin-top: 0;" onclick="goToStep(6)">Lanjut ke Produksi ➡️</button>
            </div>
        </section>

        <!-- ================= STEP 6: PRODUKSI ================= -->
        <section id="step-6" class="section-container">
            <div class="card">
                <h2 class="card-title">✍️ Mini Project: Jurnalis Cilik</h2>
                <p>Berdasarkan informasi yang telah dipelajari, susunlah kerangka singkat teks eksplanasi versimu sendiri.</p>
                
                <div style="margin-top: 20px;">
                    <label><strong>Judul Fenomena:</strong></label>
                    <input type="text" id="proj-judul" placeholder="Contoh: Terjadinya Gerhana Matahari / Banjir di Kotaku">
                    
                    <label><strong>Pernyataan Umum (Definisi singkat):</strong></label>
                    <textarea id="proj-umum" rows="2" placeholder="Fenomena ini adalah..."></textarea>

                    <label><strong>Sebab Terjadinya (Deretan penjelas):</strong></label>
                    <textarea id="proj-sebab" rows="2" placeholder="Hal ini terjadi karena..."></textarea>
                    
                    <label><strong>Simpulan / Pesan Empati:</strong></label>
                    <textarea id="proj-pesan" rows="2" placeholder="Kita harusnya..."></textarea>
                    
                    <button class="btn-primary" onclick="generateProject()">Publikasikan Karya</button>
                </div>

                <!-- Display area for the generated project -->
                <div id="project-display" style="display: none; margin-top: 20px; padding: 20px; background: white; border: 1px solid #e2e8f0; border-radius: 8px; box-shadow: 0 4px 10px rgba(0,0,0,0.05);">
                    <div style="text-align: center; border-bottom: 2px solid var(--primary-light); padding-bottom: 10px; margin-bottom: 15px;">
                        <span style="background: var(--primary); color: white; padding: 3px 8px; border-radius: 4px; font-size: 0.8rem;">KARYA SISWA</span>
                        <h3 id="res-judul" style="margin-top: 10px; color: var(--text-main);"></h3>
                    </div>
                    <p><strong>Apa itu?</strong> <br><span id="res-umum"></span></p><br>
                    <p><strong>Bagaimana bisa terjadi?</strong> <br><span id="res-sebab"></span></p><br>
                    <p><strong>Pesan & Sikap:</strong> <br><span id="res-pesan" style="font-style: italic; color: var(--primary);"></span></p>
                </div>
            </div>

            <div class="btn-nav-group">
                <button class="btn-outline" onclick="goToStep(5)">⬅️ Kembali</button>
                <button class="btn-primary" style="width: auto; margin-top: 0;" onclick="goToStep(7)">Lanjut Evaluasi ➡️</button>
            </div>
        </section>

        <!-- ================= STEP 7: EVALUASI ================= -->
        <section id="step-7" class="section-container">
            <div class="card">
                <h2 class="card-title">📊 Kuis Pemahaman</h2>
                <p>Uji pemahamanmu tentang teks eksplanasi sebelum mencatatkan namamu di Papan Peringkat.</p>
                
                <!-- Form Data Diri Sebelum Kuis -->
                <div id="pre-quiz-form" style="margin-top: 20px; background: #f8fafc; padding: 20px; border-radius: 8px; border: 1px solid #e2e8f0;">
                    <h3 style="margin-bottom: 15px; color: var(--text-main); text-align: center;">Isi Data Diri Sebelum Mulai</h3>
                    
                    <label><strong>Nama Lengkap:</strong></label>
                    <input type="text" id="input-nama" placeholder="Ketik nama lengkapmu...">
                    
                    <label><strong>Kelas:</strong></label>
                    <input type="text" id="input-kelas" placeholder="Contoh: IX A">
                    
                    <label><strong>Asal Sekolah:</strong></label>
                    <input type="text" id="input-sekolah" placeholder="Contoh: SMP Negeri 3 Cilegon">
                    
                    <button class="btn-primary" onclick="startQuiz()">Mulai Kerjakan Kuis</button>
                </div>

                <div id="quiz-container" style="margin-top: 20px; display: none;">
                    <!-- 10 Questions -->
                    <div class="quiz-question active" id="q1">
                        <p><strong>1. Bagian teks eksplanasi yang berisi penjelasan detail mengenai proses atau sebab-akibat terjadinya fenomena disebut...</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(1, 'A', false, this)">A. Pernyataan Umum</div>
                        <div class="quiz-option" onclick="selectAnswer(1, 'B', true, this)">B. Deretan Penjelas</div>
                        <div class="quiz-option" onclick="selectAnswer(1, 'C', false, this)">C. Interpretasi</div>
                        <div class="quiz-option" onclick="selectAnswer(1, 'D', false, this)">D. Koda</div>
                    </div>
                    
                    <div class="quiz-question" id="q2">
                        <p><strong>2. Kalimat manakah yang paling tepat mewakili rasa 'empati' saat terjadi bencana alam?</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(2, 'A', false, this)">A. "Wah, banjirnya besar sekali, bagus untuk difoto."</div>
                        <div class="quiz-option" onclick="selectAnswer(2, 'B', false, this)">B. "Salah sendiri warga membuang sampah sembarangan."</div>
                        <div class="quiz-option" onclick="selectAnswer(2, 'C', true, this)">C. "Saya turut sedih, mari kita kumpulkan donasi untuk membantu mereka."</div>
                        <div class="quiz-option" onclick="selectAnswer(2, 'D', false, this)">D. "Pemerintah harus segera mengganti kerugian saya."</div>
                    </div>

                    <div class="quiz-question" id="q3">
                        <p><strong>3. "Tanah longsor terjadi karena hilangnya pepohonan penahan air." Kalimat ini menunjukkan hubungan...</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(3, 'A', true, this)">A. Kausalitas (Sebab-Akibat)</div>
                        <div class="quiz-option" onclick="selectAnswer(3, 'B', false, this)">B. Kronologis (Urutan Waktu)</div>
                        <div class="quiz-option" onclick="selectAnswer(3, 'C', false, this)">C. Perbandingan</div>
                        <div class="quiz-option" onclick="selectAnswer(3, 'D', false, this)">D. Pertentangan</div>
                    </div>
                    
                     <div class="quiz-question" id="q4">
                        <p><strong>4. Tujuan utama dari teks eksplanasi adalah...</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(4, 'A', false, this)">A. Membujuk pembaca agar setuju.</div>
                        <div class="quiz-option" onclick="selectAnswer(4, 'B', true, this)">B. Menjelaskan proses terjadinya sesuatu berdasarkan fakta.</div>
                        <div class="quiz-option" onclick="selectAnswer(4, 'C', false, this)">C. Menceritakan pengalaman pribadi penulis.</div>
                        <div class="quiz-option" onclick="selectAnswer(4, 'D', false, this)">D. Menggambarkan keindahan suatu tempat.</div>
                    </div>

                    <div class="quiz-question" id="q5">
                        <p><strong>5. Di bagian 'Interpretasi' biasanya penulis memberikan...</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(5, 'A', false, this)">A. Definisi awal fenomena.</div>
                        <div class="quiz-option" onclick="selectAnswer(5, 'B', false, this)">B. Langkah-langkah mencegah bencana.</div>
                        <div class="quiz-option" onclick="selectAnswer(5, 'C', true, this)">C. Simpulan atau pendapat ringkas mengenai fenomena tersebut.</div>
                        <div class="quiz-option" onclick="selectAnswer(5, 'D', false, this)">D. Data statistik korban secara lengkap.</div>
                    </div>
                    
                    <div class="quiz-question" id="q6">
                        <p><strong>6. Salah satu kaidah kebahasaan yang paling sering muncul dalam teks eksplanasi adalah penggunaan konjungsi...</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(6, 'A', true, this)">A. Kausalitas (sebab-akibat) dan kronologis (urutan waktu)</div>
                        <div class="quiz-option" onclick="selectAnswer(6, 'B', false, this)">B. Penambahan dan pilihan</div>
                        <div class="quiz-option" onclick="selectAnswer(6, 'C', false, this)">C. Pertentangan dan syarat</div>
                        <div class="quiz-option" onclick="selectAnswer(6, 'D', false, this)">D. Tujuan dan penegas</div>
                    </div>

                    <div class="quiz-question" id="q7">
                        <p><strong>7. "Gempa tektonik terjadi karena adanya pergeseran lempeng bumi." Kalimat ini biasanya ditemukan pada bagian...</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(7, 'A', false, this)">A. Pernyataan Umum</div>
                        <div class="quiz-option" onclick="selectAnswer(7, 'B', true, this)">B. Deretan Penjelas</div>
                        <div class="quiz-option" onclick="selectAnswer(7, 'C', false, this)">C. Interpretasi</div>
                        <div class="quiz-option" onclick="selectAnswer(7, 'D', false, this)">D. Identifikasi Fenomena</div>
                    </div>

                    <div class="quiz-question" id="q8">
                        <p><strong>8. Sikap empati yang tepat ketika melihat teman di sekolah lain terkena musibah banjir adalah...</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(8, 'A', false, this)">A. Menertawakannya karena sekolah mereka libur.</div>
                        <div class="quiz-option" onclick="selectAnswer(8, 'B', true, this)">B. Mengirimkan pesan dukungan dan menggalang donasi bila memungkinkan.</div>
                        <div class="quiz-option" onclick="selectAnswer(8, 'C', false, this)">C. Membiarkan saja karena kita tidak terlalu akrab dengan mereka.</div>
                        <div class="quiz-option" onclick="selectAnswer(8, 'D', false, this)">D. Menyebarkan berita hoaks tentang penyebab banjir tersebut.</div>
                    </div>

                    <div class="quiz-question" id="q9">
                        <p><strong>9. Berbeda dengan teks cerpen atau novel, teks eksplanasi harus ditulis berdasarkan...</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(9, 'A', false, this)">A. Imajinasi dan kreativitas penulis</div>
                        <div class="quiz-option" onclick="selectAnswer(9, 'B', false, this)">B. Mitos masyarakat setempat</div>
                        <div class="quiz-option" onclick="selectAnswer(9, 'C', true, this)">C. Fakta dan data yang valid/nyata</div>
                        <div class="quiz-option" onclick="selectAnswer(9, 'D', false, this)">D. Pendapat pribadi penulis semata</div>
                    </div>

                    <div class="quiz-question" id="q10">
                        <p><strong>10. Mengapa memahami teks eksplanasi tentang fenomena alam itu penting?</strong></p>
                        <div class="quiz-option" onclick="selectAnswer(10, 'A', false, this)">A. Agar kita bisa memprediksi dan menghentikan terjadinya bencana alam seutuhnya.</div>
                        <div class="quiz-option" onclick="selectAnswer(10, 'B', false, this)">B. Sekadar untuk memberikan hiburan dan cerita menarik.</div>
                        <div class="quiz-option" onclick="selectAnswer(10, 'C', true, this)">C. Agar kita memahami proses terjadinya fenomena dan dapat melakukan mitigasi (pengurangan dampak).</div>
                        <div class="quiz-option" onclick="selectAnswer(10, 'D', false, this)">D. Untuk mencari pihak siapa yang paling bersalah atas terjadinya fenomena tersebut.</div>
                    </div>
                </div>

                <div id="quiz-result" class="result-box" style="text-align: center;">
                    <h3 style="margin-bottom: 5px;">Skor Kamu: <span id="final-score" style="color: var(--primary); font-size: 1.5rem;">0</span>/100</h3>
                    <p id="quiz-feedback"></p>

                    <!-- Form Input Papan Peringkat -->
                    <div id="score-submit-area" style="margin-top: 25px; background: white; padding: 20px; border-radius: 8px; border: 1px solid #cbd5e1; display: none;">
                        <h4 style="margin-bottom: 10px; color: var(--text-main);">🏆 Catat Skormu ke Papan Peringkat!</h4>
                        <p style="margin-bottom: 15px; color: var(--text-muted);">Skor atas nama <strong id="display-player-name" style="color: var(--primary);"></strong> akan dikirim.</p>
                        <button class="btn-primary" id="btn-submit-score" onclick="submitScore()" style="margin-top: 5px;">Kirim Skor ke Server</button>
                    </div>

                    <!-- Area Tampilan Papan Peringkat -->
                    <div id="leaderboard-area" class="leaderboard-container">
                        <h3 style="color: var(--text-main);">👑 Papan Peringkat Kelas</h3>
                        <div class="podium-wrapper" id="podium-container">
                            <!-- Podium Top 3 -->
                        </div>
                        <div class="lb-list" id="lb-list-container">
                            <!-- Sisa Rank 4+ -->
                        </div>
                        <button class="btn-outline" onclick="loadLeaderboard()" style="margin-top: 15px; width: 100%; font-size: 0.9rem; padding: 8px;">🔄 Perbarui Data Peringkat</button>
                    </div>
                </div>
            </div>

            <div class="btn-nav-group">
                <button class="btn-outline" onclick="goToStep(6)">⬅️ Kembali</button>
                <button class="btn-primary" id="btn-next-step-8" style="width: auto; margin-top: 0;" onclick="goToStep(8)">Selesai & Refleksi ➡️</button>
            </div>
        </section>

        <!-- ================= STEP 8: REFLEKSI AKHIR ================= -->
        <section id="step-8" class="section-container">
            <div class="card" style="text-align: center; padding: 40px 20px;">
                <div style="font-size: 3rem; margin-bottom: 10px;">🎓</div>
                <h2 class="card-title" style="justify-content: center;">Selamat! Kamu Telah Menyelesaikan Modul</h2>
                <p style="color: var(--text-muted); margin-bottom: 20px;">Satu pertanyaan terakhir untukmu sebelum menutup sesi ini:</p>
                
                <div style="text-align: left; max-width: 500px; margin: 0 auto;">
                    <label><strong>Apa satu hal paling penting yang mengubah cara berpikirmu hari ini?</strong></label>
                    <textarea id="input-final" rows="3" placeholder="Tuliskan refleksimu..."></textarea>
                    <button class="btn-primary" onclick="finishModule()">Selesaikan Modul</button>
                </div>

                <div id="final-celebration" style="display: none; margin-top: 30px;">
                    <h3 style="color: var(--success);">Terima kasih atas semangat belajarmu!</h3>
                    <p>Membaca teks eksplanasi bukan hanya soal tahu 'apa' dan 'bagaimana', tapi juga menumbuhkan rasa peduli terhadap lingkungan dan sesama.</p>
                </div>

                <!-- Profil Pengembang -->
                <div style="margin-top: 40px; padding-top: 20px; border-top: 1px solid #e2e8f0; display: flex; align-items: center; justify-content: center; gap: 15px; text-align: left;">
                    <img src="https://imgur.com/JTEebVN.png" alt="Foto Wulan Widari Endah" style="width: 60px; height: 60px; border-radius: 50%; object-fit: cover; border: 2px solid var(--primary); box-shadow: var(--shadow);">
                    <div>
                        <p style="margin: 0; font-size: 0.8rem; color: var(--text-muted); font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px;">Dikembangkan Oleh:</p>
                        <h4 style="margin: 2px 0; color: var(--text-main); font-size: 1.1rem;">Wulan Widari Endah</h4>
                        <p style="margin: 0; font-size: 0.9rem; color: var(--text-muted);">Guru B. Indonesia SMP Negeri 3 Cilegon</p>
                    </div>
                </div>
            </div>

            <div class="btn-nav-group">
                <button class="btn-outline" onclick="goToStep(7)">⬅️ Kembali ke Evaluasi</button>
            </div>
        </section>

    </main>

    <!-- Modal Informasi Kosakata & Alert -->
    <div id="custom-modal" class="modal-overlay">
        <div class="modal-content">
            <h3 id="modal-title" style="color: var(--primary); margin-bottom: 10px;">📖 Info</h3>
            <p id="modal-text" style="font-size: 1.05rem; margin-bottom: 20px;"></p>
            <button class="btn-primary" style="margin-top: 0; width: auto;" onclick="closeModal()">Tutup</button>
        </div>
    </div>

    <script>
        // ================= ISI DENGAN URL GOOGLE APPS SCRIPT ANDA DI SINI =================
        const GAS_URL = "URL_GAS_ANDA_DISINI"; 
        // ==================================================================================

        // ================= AUDIO & SOUND EFFECTS =================
        let audioCtx;
        function initAudio() {
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === 'suspended') audioCtx.resume();
            } catch(e) {}
        }

        function playClickSound() {
            try {
                initAudio(); if(!audioCtx) return;
                const osc = audioCtx.createOscillator(); const gainNode = audioCtx.createGain();
                osc.type = 'sine'; osc.frequency.setValueAtTime(500, audioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(800, audioCtx.currentTime + 0.05);
                gainNode.gain.setValueAtTime(0.05, audioCtx.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.1);
                osc.connect(gainNode); gainNode.connect(audioCtx.destination);
                osc.start(); osc.stop(audioCtx.currentTime + 0.1);
            } catch(e) {}
        }

        function playSuccessSound() {
            try {
                initAudio(); if(!audioCtx) return;
                const osc = audioCtx.createOscillator(); const gain = audioCtx.createGain();
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(400, audioCtx.currentTime);
                osc.frequency.setValueAtTime(600, audioCtx.currentTime + 0.1);
                osc.frequency.setValueAtTime(800, audioCtx.currentTime + 0.2);
                gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.4);
                osc.connect(gain); gain.connect(audioCtx.destination);
                osc.start(); osc.stop(audioCtx.currentTime + 0.4);
            } catch(e) {}
        }

        const bgm = document.getElementById('bgm');
        const btnBgm = document.getElementById('btn-bgm');
        let isBgmPlaying = false;
        btnBgm.addEventListener('click', () => {
            playClickSound();
            if (isBgmPlaying) { bgm.pause(); btnBgm.innerText = "🎵 Off"; } 
            else { bgm.play().catch(e => console.log("Audio autoplay prevented")); btnBgm.innerText = "🎵 On"; }
            isBgmPlaying = !isBgmPlaying;
        });

        const btnFullscreen = document.getElementById('btn-fullscreen');
        btnFullscreen.addEventListener('click', () => {
            playClickSound();
            try {
                if (!document.fullscreenElement) {
                    document.documentElement.requestFullscreen().catch(err => {
                        showTooltip("Fitur Fullscreen diblokir oleh sistem pratinjau. File HTML harus dibuka langsung di browser untuk mengaktifkannya.");
                    });
                } else { document.exitFullscreen(); }
            } catch(e) { showTooltip("Fitur Fullscreen diblokir."); }
        });

        // ================= NAVIGATION & STATE =================
        let currentStep = 1;
        const totalSteps = 8;
        
        window.addEventListener('load', () => {
            setTimeout(() => {
                document.getElementById('loader').style.opacity = '0';
                setTimeout(() => document.getElementById('loader').style.display = 'none', 500);
                goToStep(currentStep, true);
            }, 800);
            
            document.querySelectorAll('input[type="radio"]').forEach(radio => {
                radio.addEventListener('change', function() {
                    const name = this.name;
                    document.querySelectorAll(`input[name="${name}"]`).forEach(r => {
                        r.closest('.radio-card').classList.remove('selected');
                    });
                    this.closest('.radio-card').classList.add('selected');
                    playClickSound();
                });
            });
        });

        function goToStep(step, isInitial = false) {
            if(!isInitial) playClickSound();
            document.querySelectorAll('.section-container').forEach(el => el.classList.remove('active'));
            document.querySelectorAll('.step-btn').forEach(el => el.classList.remove('active'));
            
            document.getElementById(`step-${step}`).classList.add('active');
            document.querySelector(`.step-btn:nth-child(${step})`).classList.add('active');
            
            const progress = (step / totalSteps) * 100;
            document.getElementById('main-progress').style.width = `${progress}%`;
            
            const activeNav = document.querySelector(`.step-btn:nth-child(${step})`);
            activeNav.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
            
            if(!isInitial) window.scrollTo({ top: 0, behavior: 'smooth' });
            currentStep = step;
        }

        function showTooltip(text, title="📖 Informasi") {
            playClickSound();
            document.getElementById('modal-title').innerText = title;
            document.getElementById('modal-text').innerText = text;
            document.getElementById('custom-modal').style.display = 'flex';
        }

        function closeModal() {
            playClickSound();
            document.getElementById('custom-modal').style.display = 'none';
        }

        // ================= STEP 1: POLLING =================
        function submitPoll(name, resId) {
            const selected = document.querySelector(`input[name="${name}"]:checked`);
            if(!selected) { showTooltip("Silakan pilih salah satu opsi terlebih dahulu.", "Peringatan"); return; }
            playSuccessSound();
            document.getElementById('res-feelings-txt').innerText = selected.value.toLowerCase();
            document.getElementById(resId).style.display = 'block';
            document.querySelectorAll(`input[name="${name}"]`).forEach(el => el.disabled = true);
        }

        // ================= STEP 2: HIGHLIGHT =================
        function toggleHighlight(type, btn) {
            playClickSound();
            const elements = document.querySelectorAll(`.part-${type}`);
            btn.classList.toggle(`active-${type}`);
            elements.forEach(el => el.classList.toggle('highlighted'));
        }

        // ================= STEP 3 & 5: DRAG & DROP =================
        let selectedDndItem = null;

        function allowDrop(ev) { ev.preventDefault(); }
        function dragStart(ev) {
            ev.dataTransfer.setData("text", ev.target.id);
            if(selectedDndItem) { selectedDndItem.classList.remove('selected'); selectedDndItem = null; }
        }
        function drop(ev) {
            ev.preventDefault();
            const data = ev.dataTransfer.getData("text");
            const draggedElement = document.getElementById(data);
            let dropTarget = ev.target;
            if (!dropTarget.classList.contains('drop-zone') && !dropTarget.classList.contains('items-pool')) {
                dropTarget = dropTarget.closest('.drop-zone, .items-pool');
            }
            if(dropTarget && draggedElement) {
                dropTarget.appendChild(draggedElement);
                playClickSound();
            }
        }
        function selectItem(elem) {
            playClickSound();
            if(selectedDndItem) selectedDndItem.classList.remove('selected');
            selectedDndItem = elem; elem.classList.add('selected');
            document.querySelectorAll('.drop-zone').forEach(z => {
                z.classList.add('highlight'); setTimeout(() => z.classList.remove('highlight'), 500);
            });
        }
        function placeItem(zone) {
            if(!selectedDndItem) return;
            playClickSound();
            selectedDndItem.classList.remove('selected');
            zone.appendChild(selectedDndItem);
            selectedDndItem = null;
        }

        function checkFaktaOpini() {
            const fZ = document.getElementById('zone-fakta').innerText.toLowerCase();
            const oZ = document.getElementById('zone-opini').innerText.toLowerCase();
            let isCorrect = true;
            if(!fZ.includes("hutan gundul") || !fZ.includes("debit air")) isCorrect = false;
            if(!oZ.includes("pemerintah kurang tegas") || !oZ.includes("seharusnya warga")) isCorrect = false;

            const fb = document.getElementById('dnd-feedback'); fb.style.display = 'block';
            if(document.getElementById('pool').children.length > 1) {
                fb.innerHTML = "⚠️ Harap pindahkan semua kotak pilihan."; fb.style.borderLeftColor = "var(--warning)"; return;
            }
            if(isCorrect) {
                playSuccessSound(); fb.innerHTML = "✅ <strong>Hebat!</strong> Kamu berhasil membedakan Fakta dan Opini."; fb.style.borderLeftColor = "var(--success)";
            } else {
                playClickSound(); fb.innerHTML = "❌ <strong>Masih kurang tepat.</strong> Silakan coba pindahkan lagi."; fb.style.borderLeftColor = "var(--danger)";
            }
        }

        // ================= STEP 4: TRUE / FALSE =================
        function checkTF(btn, isCorrectAnswer) {
            const card = btn.closest('.statement-card');
            if(card.classList.contains('answered')) return;

            playClickSound(); card.classList.add('answered');
            card.querySelectorAll('.btn-tf').forEach(b => b.style.pointerEvents = 'none');
            const fb = card.querySelector('.tf-feedback'); fb.style.display = 'block';

            if(isCorrectAnswer) {
                btn.classList.add('selected-correct'); playSuccessSound();
                fb.innerHTML = "✅ <strong>Tepat!</strong> " + fb.dataset.correctMsg; fb.style.color = "var(--success)";
            } else {
                btn.classList.add('selected-wrong');
                fb.innerHTML = "❌ <strong>Kurang Tepat.</strong> " + fb.dataset.wrongMsg; fb.style.color = "var(--danger)";
            }
        }

        // ================= STEP 5: PRO / KONTRA =================
        function checkProKontra() {
            const zPro = document.getElementById('zone-pro');
            const zKon = document.getElementById('zone-kontra');
            const fb = document.getElementById('diskusi-result');
            
            fb.style.display = 'block';
            if (document.getElementById('pool-pk').querySelectorAll('.dnd-item').length > 0) {
                playClickSound(); fb.innerHTML = "⚠️ Harap pindahkan semua (10 alasan)."; fb.style.borderLeftColor = "var(--warning)"; fb.style.background = "var(--bg-color)"; return;
            }

            let isAllCorrect = true;
            zPro.querySelectorAll('.dnd-item').forEach(item => { if (item.getAttribute('data-type') !== 'pro') isAllCorrect = false; });
            zKon.querySelectorAll('.dnd-item').forEach(item => { if (item.getAttribute('data-type') !== 'kontra') isAllCorrect = false; });

            if (isAllCorrect) {
                playSuccessSound(); fb.innerHTML = "✅ <strong>Luar Biasa!</strong> Pengelompokan 5 Pro dan 5 Kontra sudah tepat!"; fb.style.borderLeftColor = "var(--success)"; fb.style.background = "#d1fae5";
            } else {
                playClickSound(); fb.innerHTML = "❌ <strong>Masih tertukar.</strong> Periksa lagi dan kelompokkan dengan benar!"; fb.style.borderLeftColor = "var(--danger)"; fb.style.background = "#fee2e2";
            }
        }

        // ================= STEP 6: PRODUKSI =================
        function generateProject() {
            const j = document.getElementById('proj-judul').value; const u = document.getElementById('proj-umum').value;
            const s = document.getElementById('proj-sebab').value; const p = document.getElementById('proj-pesan').value;
            if(!j || !u || !s || !p) { showTooltip("Harap lengkapi kerangka tulisanmu.", "Perhatian"); return; }
            playSuccessSound();
            document.getElementById('res-judul').innerText = j; document.getElementById('res-umum').innerText = u;
            document.getElementById('res-sebab').innerText = s; document.getElementById('res-pesan').innerText = `"${p}"`;
            document.getElementById('project-display').style.display = 'block';
        }

        // ================= STEP 7: EVALUASI (QUIZ & LEADERBOARD) =================
        let score = 0; let answersGiven = 0;
        let studentData = { nama: '', kelas: '', sekolah: '' };

        function startQuiz() {
            const n = document.getElementById('input-nama').value.trim();
            const k = document.getElementById('input-kelas').value.trim();
            const s = document.getElementById('input-sekolah').value.trim();
            if(!n || !k || !s) { showTooltip("Harap lengkapi Nama, Kelas, dan Asal Sekolah!", "Perhatian"); return; }
            playClickSound(); studentData = { nama: n, kelas: k, sekolah: s };
            document.getElementById('pre-quiz-form').style.display = 'none';
            document.getElementById('quiz-container').style.display = 'block';
        }

        function selectAnswer(qNum, ans, isCorrect, elem) {
            if(elem.parentElement.classList.contains('answered')) return;
            playClickSound(); elem.parentElement.classList.add('answered'); answersGiven++;

            if(isCorrect) { elem.classList.add('correct'); score += 10; playSuccessSound(); } 
            else {
                elem.classList.add('wrong');
                const siblings = elem.parentElement.children;
                for(let i=0; i<siblings.length; i++) {
                    if(siblings[i].getAttribute('onclick') && siblings[i].getAttribute('onclick').includes('true')) {
                        siblings[i].classList.add('correct'); siblings[i].style.opacity = '0.7';
                    }
                }
            }
            setTimeout(() => {
                if(qNum < 10) {
                    document.getElementById(`q${qNum}`).classList.remove('active');
                    document.getElementById(`q${qNum+1}`).classList.add('active');
                } else if(answersGiven === 10) { showQuizResult(); }
            }, 1000);
        }

        function showQuizResult() {
            document.getElementById('quiz-result').style.display = 'block';
            document.getElementById('final-score').innerText = score;
            const fbTxt = document.getElementById('quiz-feedback');
            if(score === 100) { fbTxt.innerText = "Luar Biasa! Pemahamanmu sangat sempurna."; }
            else if(score >= 60) { fbTxt.innerText = "Bagus! Kamu sudah memahami konsep dasar."; }
            else { fbTxt.innerText = "Jangan menyerah! Silakan pelajari kembali materinya."; }

            document.getElementById('display-player-name').innerText = `${studentData.nama} (${studentData.kelas})`;
            document.getElementById('score-submit-area').style.display = 'block';
            document.getElementById('leaderboard-area').style.display = 'none';
        }

        // ================= GAS BACKEND LOGIC =================
        async function submitScore() {
            if(!GAS_URL || GAS_URL === "URL_GAS_ANDA_DISINI") { 
                showTooltip("Sistem peringkat belum diaktifkan. Harap isi variabel GAS_URL di kode HTML.", "Mode Offline"); return; 
            }
            playClickSound();
            const btn = document.getElementById('btn-submit-score');
            btn.innerText = "Mengirim Data..."; btn.disabled = true;

            try {
                const url = `${GAS_URL}?action=add&nama=${encodeURIComponent(studentData.nama)}&kelas=${encodeURIComponent(studentData.kelas)}&sekolah=${encodeURIComponent(studentData.sekolah)}&skor=${score}`;
                await fetch(url);
                playSuccessSound();
                document.getElementById('score-submit-area').style.display = 'none';
                document.getElementById('leaderboard-area').style.display = 'block';
                loadLeaderboard();
            } catch (err) {
                showTooltip("Gagal terhubung ke server. Periksa koneksi internetmu.", "Error");
                btn.innerText = "Coba Kirim Lagi"; btn.disabled = false;
            }
        }

        async function loadLeaderboard() {
            if(!GAS_URL || GAS_URL === "URL_GAS_ANDA_DISINI") return;
            const pd = document.getElementById('podium-container'); const lb = document.getElementById('lb-list-container');
            pd.innerHTML = '<p style="width:100%; text-align:center;">Memuat data kelas...</p>'; lb.innerHTML = '';
            try {
                const response = await fetch(`${GAS_URL}?action=get`);
                const data = await response.json();
                renderLeaderboard(data);
            } catch (err) { pd.innerHTML = '<p style="width:100%; text-align:center; color:red;">Gagal memuat papan peringkat.</p>'; }
        }

        function renderLeaderboard(data) {
            const pd = document.getElementById('podium-container'); const lb = document.getElementById('lb-list-container');
            pd.innerHTML = ''; lb.innerHTML = '';
            if(!data || data.length === 0) { pd.innerHTML = '<p style="width:100%; text-align:center;">Belum ada skor tercatat.</p>'; return; }

            const top3 = data.slice(0, 3); const rest = data.slice(3);
            const podiumOrder = [
                top3[1] ? { ...top3[1], rank: 2, class: 'podium-2' } : null,
                top3[0] ? { ...top3[0], rank: 1, class: 'podium-1' } : null,
                top3[2] ? { ...top3[2], rank: 3, class: 'podium-3' } : null
            ];
            podiumOrder.forEach(item => {
                if(item) {
                    pd.innerHTML += `<div class="podium-col"><div class="podium-name" title="${item.nama}">${item.nama}</div><div class="podium-score">${item.skor}</div><div class="podium-box ${item.class}">${item.rank}</div></div>`;
                } else {
                    pd.innerHTML += `<div class="podium-col" style="visibility:hidden;"><div class="podium-box podium-3"></div></div>`;
                }
            });
            rest.forEach((item, idx) => {
                lb.innerHTML += `<div class="lb-item"><div class="lb-rank">${idx + 4}.</div><div class="lb-name">${item.nama}</div><div class="lb-score">${item.skor} pts</div></div>`;
            });
        }

        // ================= STEP 8: REFLEKSI AKHIR =================
        function finishModule() {
            const t = document.getElementById('input-final').value;
            if(!t) { showTooltip("Tuliskan refleksimu terlebih dahulu.", "Peringatan"); return; }
            playSuccessSound();
            document.getElementById('final-celebration').style.display = 'block';
            document.getElementById('input-final').disabled = true;
        }

    </script>
</body>
</html>
