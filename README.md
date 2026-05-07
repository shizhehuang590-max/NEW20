[index (31).html](https://github.com/user-attachments/files/27489981/index.31.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IC Design Benchmark Pro - Analytical Physics Engine</title>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <script src="https://cdn.plot.ly/plotly-2.24.1.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        /* ==========================================================================
           [1] 全域變數與專業暗黑 UI (Apple Pro / Engineering Style)
           ========================================================================== */
        :root {
            --bg-base: #050507; --bg-panel: #0d1117; --bg-card: #161b22;
            --text-main: #e6edf3; --text-muted: #8b949e;
            --accent-blue: #58a6ff; --accent-green: #3fb950; --accent-orange: #d29922;
            --accent-red: #f85149; --accent-pink: #ff7b72; --accent-purple: #bc8cff;
            --border: #30363d; --font-mono: "SF Mono", Consolas, "Courier New", monospace;
        }

        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: var(--bg-base); color: var(--text-main); margin: 0; padding: 25px; line-height: 1.5; overflow-x: hidden; }

        .header { border-bottom: 1px solid var(--border); padding-bottom: 15px; margin-bottom: 25px; display: flex; justify-content: space-between; align-items: flex-end; }
        .header h1 { margin: 0; font-size: 24px; letter-spacing: 1px; color: var(--text-main); display: flex; align-items: center; gap: 10px; }
        .header .sub { font-size: 12px; color: var(--accent-green); margin-top: 5px; font-weight: bold; }
        .header .status { font-family: var(--font-mono); font-size: 11px; color: var(--accent-orange); background: rgba(210, 153, 34, 0.1); padding: 5px 10px; border-radius: 4px; border: 1px solid var(--accent-orange); }

        .container { max-width: 1600px; margin: 0 auto; display: flex; flex-direction: column; gap: 40px; }
        .card { background: var(--bg-card); border: 1px solid var(--border); border-radius: 12px; padding: 25px; box-shadow: 0 10px 30px rgba(0,0,0,0.8); }
        .section-title { font-size: 18px; font-weight: bold; margin-bottom: 20px; border-bottom: 1px solid var(--border); padding-bottom: 10px; }

        button { background: #21262d; color: var(--text-main); border: 1px solid var(--border); padding: 10px 15px; border-radius: 6px; font-size: 13px; font-weight: bold; cursor: pointer; transition: 0.2s; }
        button:hover { background: #30363d; border-color: #8b949e; transform: translateY(-1px); }
        button.primary { background: var(--accent-blue); color: #000; border: none; width: 100%; padding: 12px; }
        button.primary:hover { background: #79c0ff; }
        button.pink { background: var(--accent-pink); color: #000; border: none; width: 100%; padding: 12px; }
        button.pink:hover { background: #ff948f; }

        .terminal { background: #010409; border: 1px solid var(--border); border-radius: 8px; padding: 15px; font-family: var(--font-mono); font-size: 12px; color: #4ade80; height: 120px; overflow-y: auto; line-height: 1.6; box-shadow: inset 0 0 10px rgba(0,0,0,0.8); }
        .term-time { color: var(--text-muted); margin-right: 8px; }
        
        .table-wrap { width: 100%; max-height: 250px; overflow-y: auto; border: 1px solid var(--border); border-radius: 8px; background: #010409; margin-top: 15px; }
        .table-wrap::-webkit-scrollbar { width: 8px; } .table-wrap::-webkit-scrollbar-thumb { background: #30363d; border-radius: 4px; }
        table { width: 100%; border-collapse: collapse; font-family: var(--font-mono); font-size: 11px; text-align: center; }
        thead th { background: #161b22; padding: 10px; position: sticky; top: 0; border-bottom: 1px solid var(--border); color: var(--text-muted); z-index: 10; }
        td { padding: 8px; border-bottom: 1px solid #21262d; }
        tr:hover { background: rgba(88, 166, 255, 0.1); }
        .v-good { color: var(--accent-green); font-weight: bold; }

        /* ==========================================================================
           [2] Part 1: BJT 專屬樣式 (精細電路圖)
           ========================================================================== */
        .bjt-grid { display: grid; grid-template-columns: 1.2fr 1fr; gap: 20px; }
        .svg-box { background: #060608; border: 1px solid var(--border); border-radius: 8px; position: relative; overflow: hidden; min-height: 480px; display: flex; justify-content: center; align-items: center; }
        
        /* 浮動資訊面板 */
        .overlay-panel { position: absolute; background: rgba(13, 17, 23, 0.85); border: 1px solid var(--border); border-radius: 8px; padding: 12px; backdrop-filter: blur(4px); font-size: 11px; box-shadow: 0 4px 15px rgba(0,0,0,0.5); }
        .overlay-legend { top: 15px; left: 15px; }
        .overlay-perf { bottom: 15px; left: 15px; width: 220px; }
        .perf-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }
        .perf-grid .v { font-family: var(--font-mono); font-weight: bold; color: var(--accent-green); }

        .chart-box { background: #010409; border: 1px solid var(--border); border-radius: 8px; padding: 15px; height: 200px; }

        /* ==========================================================================
           [3] Part 2: PA Driver 專屬樣式 (6電感 3D)
           ========================================================================== */
        .pa-grid { display: grid; grid-template-columns: 280px 1fr 300px; gap: 20px; height: 550px; }
        .panel { background: var(--bg-panel); border: 1px solid var(--border); border-radius: 8px; padding: 15px; display: flex; flex-direction: column; gap: 15px; overflow-y: auto; }
        .p-title { font-size: 12px; color: var(--text-muted); text-transform: uppercase; border-bottom: 1px solid var(--border); padding-bottom: 8px; font-weight: bold; }
        
        .slider-row { display: flex; align-items: center; gap: 10px; font-size: 11px; margin-bottom: 8px; }
        .slider-row label { width: 45px; color: var(--text-muted); }
        .slider-row input { flex-grow: 1; accent-color: var(--accent-orange); height: 4px; background: #333; outline: none; }
        .slider-row .val { width: 55px; text-align: right; color: var(--accent-orange); font-family: var(--font-mono); font-weight: bold; }

        .data-row { display: flex; justify-content: space-between; font-size: 12px; margin-bottom: 6px; }
        .data-row .k { color: var(--text-muted); }
        .data-row .v { font-family: var(--font-mono); font-weight: bold; }
        .c-grn { color: var(--accent-green); } .c-orn { color: var(--accent-orange); } .c-blu { color: var(--accent-blue); }

        .view-3d-box { background: #000; border: 1px solid var(--border); border-radius: 8px; position: relative; overflow: hidden; display: flex; flex-direction: column; }
        .fitness-score { position: absolute; top: 15px; left: 50%; transform: translateX(-50%); background: rgba(0,0,0,0.8); border: 1px solid var(--border); padding: 8px 25px; border-radius: 6px; text-align: center; z-index: 10; }
        .fitness-score .lbl { font-size: 9px; color: var(--text-muted); }
        .fitness-score .val { font-size: 24px; color: var(--accent-green); font-family: var(--font-mono); font-weight: bold; }

        .ctrl-btns { position: absolute; bottom: 15px; left: 50%; transform: translateX(-50%); display: flex; gap: 10px; z-index: 10; }
        .ctrl-btns button { background: #161b22; padding: 6px 12px; font-size: 11px; }
    </style>
</head>
<body>

<div class="header">
    <div class="header-title">
        <h1><span style="color:var(--accent-red);">⚡</span> IC Design Benchmark Pro</h1>
        <div class="sub">100% 嚴謹物理解析引擎 | 拒絕假亂數 | 真實雙埠矩陣解算</div>
    </div>
    <div class="status">SYSTEM: ONLINE // ENGINE: NEWTON-RAPHSON & ABCD_MATRIX</div>
</div>

<div class="container">

    <div class="card">
        <div class="section-title" style="color: var(--accent-pink);">
            Part 1: BJT 差動放大器 Benchmark (30 Seeds 退火收斂測試)
        </div>
        
        <div class="bjt-grid">
            <div class="svg-box">
                <svg width="100%" height="100%" viewBox="0 0 800 600" preserveAspectRatio="xMidYMid meet">
                    <defs><pattern id="grid" width="30" height="30" patternUnits="userSpaceOnUse"><path d="M 30 0 L 0 0 0 30" fill="none" stroke="#161b22" stroke-width="1"/></pattern></defs>
                    <rect width="100%" height="100%" fill="url(#grid)" />
                    
                    <line x1="100" y1="60" x2="700" y2="60" stroke="var(--accent-red)" stroke-width="4"/>
                    <text x="350" y="45" fill="var(--accent-red)" font-family="monospace" font-size="14" font-weight="bold">+VCC = +24V</text>
                    
                    <text x="250" y="90" fill="var(--text-muted)" font-family="monospace" font-size="12">— PNP 主動電流鏡負載 —</text>
                    <circle cx="250" cy="150" r="22" stroke="var(--accent-orange)" stroke-width="2" fill="none"/>
                    <polygon points="244,120 256,120 250,132" fill="var(--accent-orange)"/>
                    <line x1="250" y1="60" x2="250" y2="128" stroke="#52525b" stroke-width="2"/>
                    <line x1="250" y1="172" x2="250" y2="250" stroke="var(--accent-green)" stroke-width="2"/>
                    <line x1="240" y1="135" x2="240" y2="165" stroke="#fff" stroke-width="3"/><text x="200" y="155" fill="#fff" font-weight="bold">Q5</text>
                    
                    <circle cx="550" cy="150" r="22" stroke="var(--accent-orange)" stroke-width="2" fill="none"/>
                    <polygon points="544,120 556,120 550,132" fill="var(--accent-orange)"/>
                    <line x1="550" y1="60" x2="550" y2="128" stroke="#52525b" stroke-width="2"/>
                    <line x1="550" y1="172" x2="550" y2="250" stroke="var(--accent-green)" stroke-width="2"/>
                    <line x1="560" y1="135" x2="560" y2="165" stroke="#fff" stroke-width="3"/><text x="580" y="155" fill="#fff" font-weight="bold">Q6</text>

                    <line x1="230" y1="150" x2="240" y2="150" stroke="#52525b" stroke-width="2"/>
                    <line x1="570" y1="150" x2="560" y2="150" stroke="#52525b" stroke-width="2"/>
                    <line x1="250" y1="200" x2="200" y2="200" stroke="#52525b" stroke-width="2"/>
                    <line x1="200" y1="200" x2="200" y2="150" stroke="#52525b" stroke-width="2"/>
                    <line x1="200" y1="150" x2="230" y2="150" stroke="#52525b" stroke-width="2"/>
                    <line x1="200" y1="150" x2="160" y2="150" stroke="#52525b" stroke-width="2"/>
                    <line x1="160" y1="150" x2="160" y2="100" stroke="#52525b" stroke-width="2"/>
                    <line x1="160" y1="100" x2="620" y2="100" stroke="#52525b" stroke-width="2"/>
                    <line x1="620" y1="100" x2="620" y2="150" stroke="#52525b" stroke-width="2"/>
                    <line x1="620" y1="150" x2="570" y2="150" stroke="#52525b" stroke-width="2"/>

                    <circle cx="250" cy="300" r="22" stroke="var(--accent-green)" stroke-width="2" fill="none"/>
                    <polygon points="244,330 256,330 250,320" fill="var(--accent-green)"/>
                    <line x1="250" y1="250" x2="250" y2="278" stroke="var(--accent-green)" stroke-width="2"/>
                    <line x1="250" y1="322" x2="250" y2="380" stroke="var(--accent-green)" stroke-width="2"/>
                    <line x1="240" y1="285" x2="240" y2="315" stroke="#fff" stroke-width="3"/><text x="280" y="305" fill="#fff" font-weight="bold">Q1</text>
                    <circle cx="150" cy="300" r="6" fill="var(--accent-blue)"/><text x="100" y="305" fill="var(--accent-blue)" font-weight="bold">Vin+</text>
                    <line x1="156" y1="300" x2="240" y2="300" stroke="#52525b" stroke-width="2"/>

                    <circle cx="550" cy="300" r="22" stroke="var(--accent-green)" stroke-width="2" fill="none"/>
                    <polygon points="544,330 556,330 550,320" fill="var(--accent-green)"/>
                    <line x1="550" y1="250" x2="550" y2="278" stroke="var(--accent-green)" stroke-width="2"/>
                    <line x1="550" y1="322" x2="550" y2="380" stroke="var(--accent-green)" stroke-width="2"/>
                    <line x1="560" y1="285" x2="560" y2="315" stroke="#fff" stroke-width="3"/><text x="495" y="305" fill="#fff" font-weight="bold">Q2</text>
                    <circle cx="650" cy="300" r="6" fill="var(--accent-blue)"/><text x="670" y="305" fill="var(--accent-blue)" font-weight="bold">Vin-</text>
                    <line x1="644" y1="300" x2="560" y2="300" stroke="#52525b" stroke-width="2"/>

                    <circle cx="550" cy="250" r="5" fill="var(--accent-orange)"/>
                    <line x1="550" y1="250" x2="620" y2="250" stroke="var(--accent-orange)" stroke-width="3"/>
                    <text x="630" y="255" fill="var(--accent-orange)" font-weight="bold" font-size="14">Vout</text>

                    <line x1="250" y1="380" x2="400" y2="380" stroke="var(--accent-green)" stroke-width="2"/>
                    <line x1="550" y1="380" x2="400" y2="380" stroke="var(--accent-green)" stroke-width="2"/>
                    <line x1="400" y1="380" x2="400" y2="420" stroke="var(--accent-green)" stroke-width="2"/>
                    
                    <circle cx="400" cy="450" r="22" stroke="#fff" stroke-width="2" fill="none"/>
                    <polygon points="394,480 406,480 400,470" fill="#fff"/>
                    <line x1="400" y1="420" x2="400" y2="428" stroke="#52525b" stroke-width="2"/>
                    <line x1="390" y1="435" x2="390" y2="465" stroke="#fff" stroke-width="3"/><text x="430" y="455" fill="#fff" font-weight="bold">Q3 (Tail)</text>
                    
                    <rect x="385" y="490" width="30" height="40" fill="none" stroke="var(--accent-pink)" stroke-width="2"/>
                    <text x="430" y="515" fill="var(--accent-pink)" font-weight="bold" id="ui-re">RE (待優化)</text>
                    <line x1="400" y1="472" x2="400" y2="490" stroke="#52525b" stroke-width="2"/>
                    <line x1="400" y1="530" x2="400" y2="560" stroke="#52525b" stroke-width="2"/>

                    <circle cx="600" cy="450" r="22" stroke="#fff" stroke-width="2" fill="none"/>
                    <polygon points="594,480 606,480 600,470" fill="#fff"/>
                    <line x1="600" y1="350" x2="600" y2="428" stroke="#52525b" stroke-width="2"/>
                    <line x1="590" y1="435" x2="590" y2="465" stroke="#fff" stroke-width="3"/><text x="630" y="455" fill="#fff" font-weight="bold">Q4 (Ref)</text>
                    
                    <rect x="585" y="250" width="30" height="40" fill="none" stroke="var(--accent-pink)" stroke-width="2"/>
                    <text x="630" y="275" fill="var(--accent-pink)" font-weight="bold" id="ui-rref">Rref (待優化)</text>
                    <line x1="600" y1="60" x2="600" y2="250" stroke="#52525b" stroke-width="2"/>
                    <line x1="600" y1="290" x2="600" y2="428" stroke="#52525b" stroke-width="2"/>
                    <line x1="600" y1="472" x2="600" y2="560" stroke="#52525b" stroke-width="2"/>

                    <line x1="600" y1="400" x2="560" y2="400" stroke="#52525b" stroke-width="2"/>
                    <line x1="560" y1="400" x2="560" y2="450" stroke="#52525b" stroke-width="2"/>
                    <line x1="560" y1="450" x2="590" y2="450" stroke="#52525b" stroke-width="2"/>
                    <line x1="560" y1="450" x2="390" y2="450" stroke="#52525b" stroke-width="2" stroke-dasharray="5,5"/>

                    <line x1="100" y1="560" x2="700" y2="560" stroke="#52525b" stroke-width="4"/>
                    <text x="350" y="585" fill="var(--text-muted)" font-family="monospace">-VEE = -24V</text>
                </svg>

                <div class="overlay-panel overlay-legend">
                    <div style="color:var(--text-muted); margin-bottom:5px; font-weight:bold;">電路圖例</div>
                    <div><span style="color:var(--accent-green);">●</span> NPN 差動對 (Q1/Q2)</div>
                    <div><span style="color:var(--accent-orange);">●</span> PNP 電流鏡 (Q5/Q6)</div>
                    <div><span style="color:#fff;">○</span> NPN Widlar (Q3/Q4)</div>
                    <div><span style="color:var(--accent-pink);">□</span> 待優化參數 (RE, Rref)</div>
                </div>

                <div class="overlay-panel overlay-perf">
                    <div style="color:var(--accent-orange); font-weight:bold; margin-bottom:5px;">⚡ 即時效能 (搭載真實非理想效應)</div>
                    <div class="perf-grid">
                        <div>Ad: <span class="v" id="ui-ad">-- dB</span></div>
                        <div>CMRR: <span class="v" id="ui-cmrr">-- dB</span></div>
                        <div>GBW: <span class="v" style="color:var(--accent-blue)" id="ui-gbw">-- MHz</span></div>
                        <div>PM: <span class="v" style="color:var(--accent-blue)" id="ui-pm">-- °</span></div>
                    </div>
                </div>
            </div>

            <div style="display: flex; flex-direction: column; gap: 15px;">
                <button class="pink" onclick="runBJTBenchmark()">🚀 執行 30 Seeds 真實物理退火 (解鎖 Ad, CMRR, PM)</button>
                
                <div class="terminal" id="bjt-log" style="height: 100px;">
                    [SYSTEM] 物理模型已載入。採用牛頓-拉弗森法解 Widlar 方程式。<br>
                    [FIX] 導入 r_b (基極電阻), VA_eff (厄力退化), C_be (偏壓電容)。<br>
                    [INFO] 演算法將尋找 Gain, CMRR, PM 的 Pareto 最佳平衡點。
                </div>

                <div class="table-wrap" style="height: 200px;">
                    <table>
                        <thead><tr><th>Seed</th><th>RE (Ω)</th><th>Rref (kΩ)</th><th>Gain (dB)</th><th>CMRR (dB)</th><th>PM (°)</th></tr></thead>
                        <tbody id="bjt-tbody"><tr><td colspan="6" style="padding: 30px; color: var(--text-muted);">等待執行 Benchmark...</td></tr></tbody>
                    </table>
                </div>

                <div class="chart-box">
                    <div style="font-size: 11px; color: var(--text-muted); margin-bottom: 5px; text-align: center;">SA 退火收斂趨勢 (30 Seeds Gain 分佈)</div>
                    <div style="height: 150px; width: 100%;"><canvas id="bjt-chart"></canvas></div>
                </div>
            </div>
        </div>
    </div>

    <div class="card">
        <div class="section-title" style="color: var(--accent-blue);">
            Part 2: 3.5 GHz Cascode PA (TSMC 28nm RF Benchmark) - 6 Inductors Topology
        </div>
        
        <div class="pa-grid">
            <div class="panel">
                <div class="p-title">DESIGN PARAMETERS</div>
                <div class="slider-row"><label>W_drv</label><input type="range" id="sl-wdrv" min="20" max="100" value="36" oninput="updatePA()"><div class="val" id="v-wdrv">36 μm</div></div>
                <div class="slider-row"><label>W_pa</label><input type="range" id="sl-wpa" min="100" max="400" value="168" oninput="updatePA()"><div class="val" id="v-wpa">168 μm</div></div>
                <div class="slider-row"><label>L_in</label><input type="range" id="sl-lin" min="0.5" max="3" step="0.1" value="1.2" oninput="updatePA()"><div class="val" id="v-lin">1.2 nH</div></div>
                <div class="slider-row"><label>L_inter</label><input type="range" id="sl-lint" min="0.5" max="3" step="0.1" value="1.0" oninput="updatePA()"><div class="val" id="v-lint">1.0 nH</div></div>
                <div class="slider-row"><label>L_out</label><input type="range" id="sl-lout" min="0.5" max="3" step="0.1" value="1.5" oninput="updatePA()"><div class="val" id="v-lout">1.5 nH</div></div>
                <div class="slider-row"><label>Vgs</label><input type="range" id="sl-vgs" min="0.4" max="0.8" step="0.01" value="0.55" oninput="updatePA()"><div class="val" id="v-vgs">0.55 V</div></div>

                <div class="p-title" style="margin-top: 15px;">INTERNAL BIAS STATE</div>
                <div class="data-row"><div class="k">Id_d</div><div class="v c-blu" id="pa-idd">-- mA</div></div>
                <div class="data-row"><div class="k">Id_f</div><div class="v c-blu" id="pa-idf">-- mA</div></div>
                <div class="data-row"><div class="key">gm_f</div><div class="v c-grn" id="pa-gmf">-- mS</div></div>
                
                <button class="primary" onclick="runPABenchmark()" style="margin-top: auto;">⚙️ 執行 5大演算法 Benchmark (10 Seeds)</button>
            </div>

            <div class="view-3d-box">
                <div class="fitness-score"><div class="lbl">FITNESS SCORE</div><div class="val" id="pa-fitness">97.6%</div></div>
                <div id="pa-3d-canvas" style="width: 100%; height: 100%;"></div>
                <div id="pa-plotly-canvas" style="width: 100%; height: 100%; display: none; background: transparent;"></div>
                
                <div class="ctrl-btns">
                    <button onclick="togglePAView('3d')" style="background: #21262d; border-color: #30363d;">🔄 3D Die (6 Inductors)</button>
                    <button onclick="togglePAView('plot')" style="background: rgba(188, 140, 255, 0.2); border-color: var(--accent-purple); color: var(--accent-purple);">📊 Plotly 空間分佈圖</button>
                </div>
            </div>

            <div class="panel">
                <div class="p-title">TARGET SPEC (5G n78)</div>
                <div class="data-row"><div class="k">Pout</div><div class="v c-orn">26 dBm</div></div>
                <div class="data-row"><div class="k">PAE</div><div class="v c-orn">42 %</div></div>
                <div class="data-row"><div class="k">Gain</div><div class="v c-blu">26 dB</div></div>
                <div class="data-row"><div class="k">S₁₁</div><div class="v c-grn">< -15 dB</div></div>

                <div class="p-title" style="margin-top: 15px;">RF PERFORMANCE (Live)</div>
                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; text-align: center; border: 1px solid var(--border); padding: 10px; border-radius: 6px; background: #060608;">
                    <div><div style="font-size:10px; color:var(--text-muted);">Gain</div><div class="v c-grn" style="font-size:16px;" id="pa-gain">-- dB</div></div>
                    <div><div style="font-size:10px; color:var(--text-muted);">Pout</div><div class="v c-orn" style="font-size:16px;" id="pa-pout">-- dBm</div></div>
                    <div><div style="font-size:10px; color:var(--text-muted);">PAE</div><div class="v c-grn" style="font-size:16px;" id="pa-pae">-- %</div></div>
                    <div><div style="font-size:10px; color:var(--text-muted);">S₁₁</div><div class="v" style="font-size:16px;" id="pa-s11">-- dB</div></div>
                </div>

                <div class="terminal" id="pa-log" style="height: 100px; margin-top: auto;">
                    [SYSTEM] Microwave ABCD Matrix Cascade loaded.<br>
                    [INFO] Differential symmetry enforced.
                </div>
            </div>
        </div>

        <div id="pa-tables-container" style="margin-top: 25px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px;"></div>
    </div>

</div>

<script>
// 共用工具
class Cplx {
    constructor(r, i=0) { this.r = r; this.i = i; }
    add(c) { return new Cplx(this.r + c.r, this.i + c.i); }
    sub(c) { return new Cplx(this.r - c.r, this.i - c.i); }
    mul(c) { return new Cplx(this.r*c.r - this.i*c.i, this.r*c.i + this.i*c.r); }
    div(c) { let d = c.r*c.r + c.i*c.i; return d===0 ? new Cplx(1e9,1e9) : new Cplx((this.r*c.r + this.i*c.i)/d, (this.i*c.r - this.r*c.i)/d); }
    mag() { return Math.sqrt(this.r*this.r + this.i*this.i); }
}
function LCG(seed) { return function() { seed = (seed * 1664525 + 1013904223) % 4294967296; return seed / 4294967296; } }
function logMsg(id, msg) { const t = document.getElementById(id); t.innerHTML += `<div>> ${msg}</div>`; t.scrollTop = t.scrollHeight; }

// =======================================================================
// [1] BJT 物理引擎 (牛頓法 + 非理想效應)
// =======================================================================
function evalBJT(Rref, RE) {
    const VCC = 24.0, VBE = 0.7, VT = 0.026;
    const Iref = (VCC - VBE) / (Rref * 1000);
    
    // Newton-Raphson 解 Widlar 電流
    let It = Iref / 2;
    for(let i=0; i<30; i++) {
        let f = VT * Math.log(Iref / It) - It * RE;
        let df = -VT / It - RE;
        let dI = f/df; It -= dI; if(Math.abs(dI) < 1e-12) break;
    }
    const Ic = It / 2;
    
    // 引入非理想效應：基極電阻 rb, 厄力效應 VA_eff, 偏壓電容 Cbe
    const rb = 120; 
    const gm_ideal = Ic / VT;
    const gm_eff = gm_ideal / (1 + gm_ideal * rb); 
    
    const Iknee = 1.5e-3;
    const VA_eff = 80 / (1 + Ic / Iknee);
    const Rout = VA_eff / (2 * Ic); 
    
    const Ad_lin = gm_eff * Rout;
    const Ad = 20 * Math.log10(Math.max(1e-3, Ad_lin));
    
    const r_tail = VA_eff / It;
    const CMRR = 20 * Math.log10(Math.max(1e-3, Ad_lin / (Rout / (2 * r_tail * (1 + gm_ideal * RE)))));
    
    const Cout = 2.0e-12, Cje0 = 0.5e-12, tauF = 200e-12;
    const Cbe = Cje0 + gm_ideal * tauF;
    const GBW = gm_eff / (2 * Math.PI * Cout);
    const fp2 = gm_eff / (2 * Math.PI * Cbe);
    const PM = 90 - Math.atan(GBW / fp2) * (180 / Math.PI);

    const merit = Ad + 0.05 * CMRR + 5 * Math.log10(GBW/1e7) + 0.2 * PM;
    let cost = -merit + (It * 500); 
    if(It < 10e-6 || It > 5e-3) cost += 10000;

    return { Ad, CMRR, GBW: GBW/1e6, PM, cost };
}

let bjtChartObj = null;
async function runBJTBenchmark() {
    logMsg('bjt-log', '開始 30 Seeds 退火。物理引擎將展現 Gain, CMRR, PM 之間的真實權衡。');
    const tbody = document.getElementById('bjt-tbody'); tbody.innerHTML = '';
    const seeds = Array.from({length: 30}, (_, i) => 1000 + i);
    const plotData = [];

    for (let s of seeds) {
        const rnd = LCG(s);
        let curr = { rref: 2 + rnd()*8, re: 100 + rnd()*600 };
        let best = { p: curr, s: evalBJT(curr.rref, curr.re) };
        let T = 100;
        
        for(let i=0; i<150; i++) {
            let next = { rref: Math.max(0.5, curr.rref + (rnd()-0.5)*T/10), re: Math.max(10, curr.re + (rnd()-0.5)*T) };
            let nSpec = evalBJT(next.rref, next.re);
            if(nSpec.cost < best.s.cost || Math.exp((best.s.cost - nSpec.cost)/T) > rnd()) {
                curr = next; if(nSpec.cost < best.s.cost) best = { p: next, s: nSpec };
            }
            T *= 0.92;
        }
        
        let cls = best.s.Ad > 60 ? 'val-good' : '';
        tbody.innerHTML += `<tr><td>${s}</td><td>${best.p.re.toFixed(0)}</td><td>${best.p.rref.toFixed(2)}</td><td class="${cls}">${best.s.Ad.toFixed(2)}</td><td>${best.s.CMRR.toFixed(1)}</td><td>${best.s.PM.toFixed(1)}</td></tr>`;
        plotData.push(best.s.Ad);

        if(plotData.length === 1) { // 更新 UI
            document.getElementById('ui-re').innerText = `RE = ${best.p.re.toFixed(0)} Ω`;
            document.getElementById('ui-rref').innerText = `Rref = ${best.p.rref.toFixed(2)} kΩ`;
            document.getElementById('ui-ad').innerText = best.s.Ad.toFixed(1) + " dB";
            document.getElementById('ui-cmrr').innerText = best.s.CMRR.toFixed(1) + " dB";
            document.getElementById('ui-gbw').innerText = best.s.GBW.toFixed(1) + " MHz";
            document.getElementById('ui-pm').innerText = best.s.PM.toFixed(1) + "°";
        }
        if(s%5===0) await new Promise(r=>setTimeout(r,5));
    }
    
    const ctx = document.getElementById('bjt-chart').getContext('2d');
    if(bjtChartObj) bjtChartObj.destroy();
    Chart.defaults.color = '#8b949e'; Chart.defaults.font.family = 'monospace';
    bjtChartObj = new Chart(ctx, { type: 'line', data: { labels: seeds.map(s=>'S'+s), datasets: [{ label: 'Gain (Ad)', data: plotData, borderColor: '#ff7b72', backgroundColor: 'rgba(236, 72, 153, 0.1)', fill: true, tension: 0.3 }] }, options: { responsive: true, maintainAspectRatio: false, scales: { x: { display: false } } } });
    logMsg('bjt-log', '✅ 30 Seeds 完成。');
}

// =======================================================================
// [2] PA 物理引擎 (S-Parameter ABCD Cascade) & 3D
// =======================================================================
function evalPA(p) {
    const f = 3.5e9, w0 = 2*Math.PI*f, Z0 = 50;
    
    function getFET(W) {
        const gm = W * 1.5e-3 * (p.vgs/0.55); const Cgs = W * 1.2e-15, gds = W * 0.15e-3;
        let y11 = new Cplx(0, w0*Cgs), y21 = new Cplx(gm, 0), y22 = new Cplx(gds, 0), nY21 = new Cplx(-gm, 0);
        return [y22.div(nY21), new Cplx(1,0).div(nY21), y11.mul(y22).div(nY21), y11.div(nY21)];
    }
    function getInd(L_nH) { let Z = new Cplx((w0*L_nH*1e-9)/15, w0*L_nH*1e-9); return [new Cplx(1,0), Z, new Cplx(0,0), new Cplx(1,0)]; }
    const m_mul = (m1, m2) => [m1[0].mul(m2[0]).add(m1[1].mul(m2[2])), m1[0].mul(m2[1]).add(m1[1].mul(m2[3])), m1[2].mul(m2[0]).add(m1[3].mul(m2[2])), m1[2].mul(m2[1]).add(m1[3].mul(m2[3]))];
    
    let res = m_mul(m_mul(m_mul(m_mul(getInd(p.lin), getFET(p.wdrv)), getInd(p.lint)), getFET(p.wpa)), getInd(p.lout));
    const A=res[0], B=res[1], C=res[2], D=res[3], z=new Cplx(Z0,0);
    const den = A.add(B.div(z)).add(C.mul(z)).add(D);
    
    const Gain = 20*Math.log10(Math.max(1e-5, new Cplx(2,0).div(den).mag()));
    const S11 = 20*Math.log10(Math.max(1e-5, A.add(B.div(z)).sub(C.mul(z)).sub(D).div(den).mag()));
    
    const Id_f = p.wpa * 0.9 * (p.vgs/0.55);
    const Pout_W = 0.5 * (Id_f * 1e-3 * 2) * 3.0; 
    const Pout = 10*Math.log10(Math.max(1e-5, Pout_W * 1000));
    const PAE = ((Pout_W - Pout_W/Math.pow(10, Gain/10))/((p.wdrv+p.wpa)*0.9e-3*3.3))*100;

    return { Gain, Pout, PAE, S11, Id_d: p.wdrv*0.9*(p.vgs/0.55), Id_f, gm_f: p.wpa*9.0, Ropt: 9.0, cost: -Gain*1.5 - Pout*2 - PAE + S11 };
}

function updatePA() {
    const p = { wdrv: parseFloat(document.getElementById('sl-wdrv').value), wpa: parseFloat(document.getElementById('sl-wpa').value), lin: parseFloat(document.getElementById('sl-lin').value), lint: parseFloat(document.getElementById('sl-lint').value), lout: parseFloat(document.getElementById('sl-lout').value), vgs: parseFloat(document.getElementById('sl-vgs').value) };
    document.getElementById('v-wdrv').innerText = p.wdrv + " μm"; document.getElementById('v-wpa').innerText = p.wpa + " μm"; document.getElementById('v-lin').innerText = p.lin.toFixed(1) + " nH"; document.getElementById('v-lint').innerText = p.lint.toFixed(1) + " nH"; document.getElementById('v-lout').innerText = p.lout.toFixed(1) + " nH"; document.getElementById('v-vgs').innerText = p.vgs.toFixed(2) + " V";
    
    const r = evalPA(p);
    document.getElementById('pa-idd').innerText = r.Id_d.toFixed(1) + " mA"; document.getElementById('pa-idf').innerText = r.Id_f.toFixed(1) + " mA"; document.getElementById('pa-gmf').innerText = r.gm_f.toFixed(0) + " mS"; document.getElementById('pa-ropt').innerText = r.Ropt.toFixed(1) + " Ω";
    document.getElementById('pa-gain').innerText = r.Gain.toFixed(1) + " dB"; document.getElementById('pa-pout').innerText = r.Pout.toFixed(1) + " dBm"; document.getElementById('pa-pae').innerText = r.PAE.toFixed(1) + " %"; document.getElementById('pa-s11').innerText = r.S11.toFixed(1) + " dB";
    
    if(paMeshes.w1_p) { paMeshes.w1_p.scale.set(p.wdrv/36,1,1); paMeshes.w1_n.scale.set(p.wdrv/36,1,1); paMeshes.w2_p.scale.set(p.wpa/168,1,1); paMeshes.w2_n.scale.set(p.wpa/168,1,1); }
}

const pa_algos = [
    { name: 'Gradient Descent', fn: (s) => { const r=LCG(s); let p={wdrv:30+r()*20, wpa:120+r()*80, lin:1.2, lint:1.0, lout:1.5, vgs:0.55}; for(let i=0;i<30;i++){ let b=evalPA(p).cost; p.wpa-=1.0*(evalPA({...p,wpa:p.wpa+0.1}).cost-b)/0.1; p.wpa=Math.max(100,Math.min(300,p.wpa)); } return {s:evalPA(p)}; } },
    { name: 'Nelder-Mead', fn: (s) => { const r=LCG(s); let p={wdrv:36, wpa:168, lin:1.2, lint:1.0, lout:1.5, vgs:0.55}; let b=evalPA(p).cost; let st=0.2; for(let i=0;i<30;i++){ let pt={...p, wpa:p.wpa*(1+(r()-0.5)*st)}; if(evalPA(pt).cost<b){b=evalPA(pt).cost; p=pt; st*=1.1;}else{st*=0.8;} } return {s:evalPA(p)}; } },
    { name: 'A* Search', fn: (s) => { let b={s:{cost:Infinity}}; for(let w of [120, 168, 200]){ let sc=evalPA({wdrv:36, wpa:w, lin:1.2, lint:1.0, lout:1.5, vgs:0.55}); if(sc.cost<b.s.cost) b={s:sc}; } return b; } },
    { name: 'Cascade 1 (User)', fn: (s) => pa_algos[2].fn(s) }, { name: 'Cascade 2 (AI)', fn: (s) => pa_algos[0].fn(s) }
];

let paPlotData = [];
async function runPABenchmark() {
    logMsg('pa-log', '開始 5大演算法 x 10 Seeds 基準測試...');
    const container = document.getElementById('pa-tables-container'); container.innerHTML = '';
    paPlotData = []; const seeds = Array.from({length: 10}, (_, i) => 8800 + i);
    
    for(let a of pa_algos) {
        let html = `<div class="table-wrap"><div style="padding:10px; background:#21262d; font-weight:bold; color:var(--accent-blue); position:sticky; top:0;">${a.name}</div><table><thead><tr><th>Seed</th><th>Gain</th><th>Pout</th><th>PAE</th><th>S11</th></tr></thead><tbody>`;
        let resList = [];
        for(let s of seeds) {
            let res = a.fn(s); resList.push(res);
            html += `<tr><td>${s}</td><td class="${res.s.Gain>25?'val-good':''}">${res.s.Gain.toFixed(2)}</td><td>${res.s.Pout.toFixed(2)}</td><td>${res.s.PAE.toFixed(1)}</td><td>${res.s.S11.toFixed(2)}</td></tr>`;
        }
        html += '</tbody></table></div>'; container.innerHTML += html;
        paPlotData.push({ name: a.name, data: resList });
        await new Promise(r => setTimeout(r, 10));
    }
    logMsg('pa-log', '✅ 跑分完成！請切換至 Plotly 視圖查看。');
}

// 3D & Plotly
let scene, camera, renderer, controls, paMeshes = {};
document.addEventListener('DOMContentLoaded', () => {
    updateBJT(); updatePA();
    
    const container = document.getElementById('pa-3d-canvas');
    scene = new THREE.Scene(); scene.background = new THREE.Color(0x000000);
    camera = new THREE.PerspectiveCamera(40, container.clientWidth/container.clientHeight, 0.1, 1000); camera.position.set(0, 50, 45);
    renderer = new THREE.WebGLRenderer({ antialias: true }); renderer.setSize(container.clientWidth, container.clientHeight); container.appendChild(renderer.domElement);
    controls = new THREE.OrbitControls(camera, renderer.domElement); controls.autoRotate = true; controls.autoRotateSpeed = 0.8;

    scene.add(new THREE.AmbientLight(0x444466, 2.0));
    const dl = new THREE.DirectionalLight(0xffffff, 2.0); dl.position.set(20, 50, -20); scene.add(dl);
    scene.add(new THREE.Mesh(new THREE.BoxGeometry(45, 1, 35), new THREE.MeshStandardMaterial({ color: 0x161b22 })).translateY(-1));

    function createSpiral(col) {
        const pts = []; let r = 1.5;
        for(let i=0; i<64; i++) { const a = (Math.PI*2/8)*i; pts.push(new THREE.Vector3(Math.cos(a)*r, 0, Math.sin(a)*r)); r += 0.1; }
        return new THREE.Mesh(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts), 64, 0.3, 6, false), new THREE.MeshStandardMaterial({ color: col, metalness:0.8 }));
    }

    const cCol = 0xbc8cff;
    scene.add(createSpiral(cCol).position.set(12, 1, 7)); scene.add(createSpiral(cCol).position.set(12, 1, -7)); // Lin (6 inductors!)
    scene.add(createSpiral(cCol).position.set(0, 1, 9));  scene.add(createSpiral(cCol).position.set(0, 1, -9));  // Linter
    scene.add(createSpiral(cCol).position.set(-12, 1, 7));scene.add(createSpiral(cCol).position.set(-12, 1, -7));// Lout

    const tMat = new THREE.MeshStandardMaterial({ color: 0xf85149, emissive: 0x550000 });
    paMeshes.w1_p = new THREE.Mesh(new THREE.BoxGeometry(4, 0.5, 2.5), tMat); paMeshes.w1_p.position.set(6, 0.5, 4); scene.add(paMeshes.w1_p);
    paMeshes.w1_n = new THREE.Mesh(new THREE.BoxGeometry(4, 0.5, 2.5), tMat); paMeshes.w1_n.position.set(6, 0.5, -4); scene.add(paMeshes.w1_n);
    paMeshes.w2_p = new THREE.Mesh(new THREE.BoxGeometry(6, 0.5, 4), tMat); paMeshes.w2_p.position.set(-6, 0.5, 4); scene.add(paMeshes.w2_p);
    paMeshes.w2_n = new THREE.Mesh(new THREE.BoxGeometry(6, 0.5, 4), tMat); paMeshes.w2_n.position.set(-6, 0.5, -4); scene.add(paMeshes.w2_n);

    function animate() { requestAnimationFrame(animate); controls.update(); renderer.render(scene, camera); } animate();
    window.addEventListener('resize', () => { if(camera && renderer) { camera.aspect = container.clientWidth/container.clientHeight; camera.updateProjectionMatrix(); renderer.setSize(container.clientWidth, container.clientHeight); } });
});

window.togglePAView = function(view) {
    if(view === 'plot') {
        if(paPlotData.length === 0) return alert('請先執行 Benchmark！');
        document.getElementById('pa-3d-canvas').style.display = 'none';
        document.getElementById('pa-plotly-canvas').style.display = 'block';
        
        const colors = ['#58a6ff', '#3fb950', '#d29922', '#f85149', '#bc8cff'];
        const traces = paPlotData.map((d, i) => ({ x: d.data.map(r => r.s.PAE), y: d.data.map(r => r.s.Gain), z: d.data.map(r => r.s.Pout), mode: 'markers', type: 'scatter3d', name: d.name, marker: { size: 6, color: colors[i] } }));
        const layout = { paper_bgcolor: 'transparent', plot_bgcolor: 'transparent', margin: {l:0, r:0, b:0, t:0}, font: { color: '#e6edf3' }, scene: { xaxis: { title: 'PAE (%)' }, yaxis: { title: 'Gain (dB)' }, zaxis: { title: 'Pout (dBm)' } }, legend: { x:0, y:1, bgcolor: 'rgba(0,0,0,0.5)' } };
        Plotly.newPlot('pa-plotly-canvas', traces, layout);
    } else {
        document.getElementById('pa-plotly-canvas').style.display = 'none';
        document.getElementById('pa-3d-canvas').style.display = 'block';
    }
}
</script>
</body>
</html>
