# Mã Nguồn Đầy Đủ — NGẦM ĐÔ THỊ: VẾT NỨT (Prototype 3D)

> [!TIP]
> Bạn có thể dùng bản **1 file gộp duy nhất** tại [vet-nut-do-thi-full.html](file:///C:/Users/acer/.gemini/antigravity/scratch/fractured-city-prototype/vet-nut-do-thi-full.html) (chứa sẵn toàn bộ HTML + CSS + JS, chỉ cần mở 1 file đó trên bất kỳ trình duyệt nào là chơi được ngay), hoặc tách thành 6 file theo cấu trúc chuẩn bên dưới trong cùng một thư mục.

---

## 1. `index.html` — Giao diện chính & HUD

File gốc: [index.html](file:///C:/Users/acer/.gemini/antigravity/scratch/fractured-city-prototype/index.html)

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VẾT NỨT ĐÔ THỊ — Prototype 3D Open-District RPG (Không Level)</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <canvas id="game-canvas"></canvas>
  <div id="fx-vignette"></div>

  <!-- Stealth / Proctor / Logout Banner -->
  <div id="stealth-banner"></div>

  <!-- Center Crosshair & Hit-Location Readout -->
  <div id="center-hud">
    <div id="crosshair"></div>
    <div id="target-readout"></div>
    <div id="action-progress-wrap"><div id="action-progress-bar"></div></div>
  </div>

  <div id="pointer-banner" style="display:none;">Nhấp chuột vào màn hình 3D để xoay góc nhìn tự do (ESC để hiện con trỏ)</div>

  <!-- Main HUD -->
  <div id="hud">
    <div class="hud-top">
      <!-- Left: Anatomy Hit-Location Diagram + Vitals -->
      <div class="hud-card status-cluster">
        <div class="body-diagram" title="Sơ đồ Chấn thương & Giáp theo vùng (Xanh: Tốt | Vàng/Cam/Đỏ: Chấn thương | Viền Lam: Có Giáp)">
          <svg viewBox="0 0 70 120">
            <circle id="svg-head" cx="35" cy="16" r="11" class="limb-shape limb-ok" />
            <rect id="svg-torso" x="21" y="30" width="28" height="38" rx="4" class="limb-shape limb-ok" />
            <rect id="svg-arm-l" x="8" y="31" width="10" height="35" rx="4" class="limb-shape limb-ok" />
            <rect id="svg-arm-r" x="52" y="31" width="10" height="35" rx="4" class="limb-shape limb-ok" />
            <rect id="svg-leg-l" x="21" y="71" width="12" height="42" rx="4" class="limb-shape limb-ok" />
            <rect id="svg-leg-r" x="37" y="71" width="12" height="42" rx="4" class="limb-shape limb-ok" />
          </svg>
        </div>

        <div class="bars-box">
          <div class="bar-row">
            <div class="bar-label"><span>Sinh Lực (HP)</span><span id="val-hp">100/100</span></div>
            <div class="bar-track"><div id="bar-hp" class="bar-fill fill-hp" style="width:100%"></div></div>
          </div>
          <div class="bar-row">
            <div class="bar-label"><span>Thể Lực (Né / Đỡ / Chạy)</span><span id="val-stamina">100</span></div>
            <div class="bar-track"><div id="bar-stamina" class="bar-fill fill-stamina" style="width:100%"></div></div>
          </div>
          <div class="bar-row">
            <div class="bar-label"><span>Ma Lực Ngầm (Xung / Hàn Mạch)</span><span id="val-aether">80</span></div>
            <div class="bar-track"><div id="bar-aether" class="bar-fill fill-aether" style="width:80%"></div></div>
          </div>
          <div class="bar-row">
            <div class="bar-label"><span>Tinh Thần Tự Chủ (Tâm lý)</span><span id="val-resolve">85%</span></div>
            <div class="bar-track"><div id="bar-resolve" class="bar-fill fill-resolve" style="width:85%"></div></div>
          </div>
          <div id="injury-tags" class="injury-tags"></div>
        </div>
      </div>

      <!-- Right: Zone, Minimap, Actions & Objectives -->
      <div class="world-cluster">
        <div class="hud-card minimap-wrap">
          <div style="text-align:right;">
            <div id="zone-name" class="zone-title">Căn Hộ 402</div>
            <div id="money-readout" class="sub-meta">Tiền mặt: 120.000đ</div>
            <div class="hud-actions" style="margin-top:8px;">
              <button class="hud-btn" onclick="window.game.openInventoryModal()">[I] Cơ Thể & Kỹ Năng</button>
              <button class="hud-btn" onclick="window.game.openCraftingModal(false)">[C] Vật Liệu & Chế Tạo</button>
              <button class="hud-btn danger-btn" onclick="window.game.openDisconnectTestModal()">Thoát / Mất Mạng</button>
            </div>
          </div>
          <canvas id="minimap-canvas" width="148" height="148" title="Bản đồ khu vực Đô Thị Ngầm"></canvas>
        </div>

        <div class="hud-card objective-box">
          <div class="objective-header">Mục Tiêu Sinh Tồn & Tự Lập</div>
          <div id="objective-list" class="objective-list"></div>
        </div>
      </div>
    </div>

    <!-- Bottom HUD: Live Event Log + 1..6 Hotbar + Controls -->
    <div class="hud-bottom">
      <div id="event-log"></div>

      <div id="hotbar">
        <div class="slot active" data-slot="1">
          <span class="slot-key">[1] Tự vệ</span>
          <span class="slot-name">Tay Không / Đỡ</span>
          <span class="slot-sub">Đẩy & Đỡ đòn</span>
        </div>
        <div class="slot" data-slot="2">
          <span class="slot-key">[2] Đào quặng</span>
          <span class="slot-name">(Chưa có Búa)</span>
          <span class="slot-sub">Nhặt ở Hẻm Ngầm</span>
        </div>
        <div class="slot" data-slot="3">
          <span class="slot-key">[3] Vũ khí</span>
          <span class="slot-name">(Chưa có Vũ khí)</span>
          <span class="slot-sub">Đánh theo vùng</span>
        </div>
        <div class="slot" data-slot="4">
          <span class="slot-key">[4] Ma lực</span>
          <span class="slot-name">Xung Động Năng</span>
          <span class="slot-sub">Đẩy | [R] Hàn mạch</span>
        </div>
        <div class="slot" data-slot="5">
          <span class="slot-key">[5] Ghi âm</span>
          <span class="slot-name">Ghi Âm Tinh Thể</span>
          <span class="slot-sub">Thu bằng chứng</span>
        </div>
        <div class="slot" data-slot="6">
          <span class="slot-key">[6] Tự chế</span>
          <span class="slot-name">(Chưa chế tạo)</span>
          <span class="slot-sub">Khúc xạ 45°</span>
        </div>
      </div>

      <div class="controls-hint">
        <strong>WASD:</strong> Di chuyển | <strong>Shift:</strong> Chạy | <strong>Space:</strong> Nhảy<br>
        <strong>Chuột Trái:</strong> Đánh vùng ngắm / Đào / Dùng đồ<br>
        <strong>Chuột Phải / [F]:</strong> Giơ tay Đỡ đòn trực diện<br>
        <strong>[E]:</strong> Tương tác | <strong>[H]:</strong> Băng gạc | <strong>[R]:</strong> Hàn mạch
      </div>
    </div>
  </div>

  <!-- START SCREEN MODAL -->
  <div id="start-modal" class="modal-backdrop show">
    <div class="modal-box">
      <span class="hero-badge">PROTOTYPE 3D GÓC NHÌN THỨ NHẤT — DỰA TRÊN 2 FILE MASTER GDD</span>
      <h1 style="font-size:24px;color:#f8fafc;margin-bottom:6px;">NGẦM ĐÔ THỊ: VẾT NỨT (FRACTURED CITY)</h1>
      <p style="font-size:13.5px;color:#cbd5e1;line-height:1.55;">
        Bạn vào vai một thí sinh trưởng thành (19 tuổi) sống giữa đô thị phân hóa đầy rẫy <strong>bạo lực gia đình</strong>, <strong>côn đồ đường phố</strong>, <strong>lạm quyền quấy rối nơi học đường</strong> và <strong>đường dây chạy điểm thi cử</strong>. Không có hệ thống Level ảo — mọi kết cục phụ thuộc vào <strong>kiến thức vật lý, kỹ năng điều khiển, vị trí ra đòn và quyết định của chính bạn</strong>.
      </p>

      <div class="feature-pills">
        <div class="feature-pill">
          <strong>⚔️ Combat Trực Tiếp & Chấn Thương Vùng</strong>
          Ngắm đánh chính xác <em>Đầu, Thân, Tay, Chân</em>. Đánh trúng chân làm kẻ thù khập khiễng; trúng giáp bị cản lực. Băng gạc chỉ cầm máu tạm, cần Phép/Y tế để chữa sâu.
        </div>
        <div class="feature-pill">
          <strong>🏠 Thoát Bạo Lực Gia Đình & Tự Lập</strong>
          Tự vệ trước người chú bạo hành ở Căn hộ 402, thu thập chứng cứ pháp lý, tự kiếm tiền từ mạch quặng ngầm để thuê <em>Nhà Trọ Độc Lập Khu B</em>.
        </div>
        <div class="feature-pill">
          <strong>🎙️ Chống Quấy Rối & Đổi Chác Quyền Lực</strong>
          Đối mặt Phó Giám Khảo Trương Vỹ: Cự tuyệt thỏa hiệp thân xác/quyền lực, dùng <em>Máy Ghi Âm Tinh Thể</em> thu bằng chứng vạch mặt kẻ lạm quyền và bảo vệ bạn học.
        </div>
        <div class="feature-pill">
          <strong>🔭 Gian Lận Tự Lực 100% vs. Dùng Quan Hệ</strong>
          Không thèm nhờ vả hay mua chuộc ai: Tự rèn <em>Lăng Kính Khúc Xạ</em> + <em>Nhiễu Từ</em>, canh góc phản xạ 45° sau lưng Giám thị để bẻ khóa đề gốc một mình!
        </div>
      </div>

      <h3 style="font-size:14px;color:#fcd34d;margin:12px 0 8px;">Chọn Nền Tảng Kỹ Năng Khởi Đầu (Không khóa Class):</h3>
      <div class="choice-list">
        <button class="choice-btn" onclick="window.game.startGame('street_survivor')">
          <span class="choice-tag tag-danger">Tự Vệ Thực Chiến</span>
          <strong>Người Sống Sót Đường Phố:</strong> Bắt đầu sẵn <em>Gậy Tự Vệ [Phím 3]</em> và phản xạ Cận chiến cao để đối phó bạo lực ngay từ đầu.
        </button>
        <button class="choice-btn" onclick="window.game.startGame('physicist')">
          <span class="choice-tag tag-info">Tư Duy Vật Lý & Chế Tạo</span>
          <strong>Kỹ Nghệ Gia Tự Học:</strong> Sẵn nguyên liệu <em>Thép Dẫn Điện</em> và hiểu biết Quang học - Điện từ cao để chế thiết bị phá khóa kỳ thi.
        </button>
        <button class="choice-btn" onclick="window.game.startGame('arcane')">
          <span class="choice-tag tag-good">Ma Lực Ngầm Đô Thị</span>
          <strong>Cảm Ứng Giả Mạch Ngầm:</strong> Đầy 100 Ma lực, tối ưu phép <em>Xung Động Năng</em> đẩy kẻ thù đập tường và <em>Khâu Mạch Sinh Học</em>.
        </button>
      </div>
    </div>
  </div>

  <!-- GENERIC INTERACTION / CRAFTING / EXAM MODAL -->
  <div id="generic-modal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-header">
        <div id="generic-modal-title" class="modal-title">Tương tác</div>
        <button class="close-btn" onclick="window.game.closeAllModals()">Đóng [ESC]</button>
      </div>
      <div id="generic-modal-body"></div>
    </div>
  </div>

  <script src="engine3d.js"></script>
  <script src="world_data.js"></script>
  <script src="systems.js"></script>
  <script src="game.js"></script>
</body>
</html>
```

---

## 2. `styles.css` — Giao diện tối Đô thị & Hiệu ứng Chấn thương

File gốc: [styles.css](file:///C:/Users/acer/.gemini/antigravity/scratch/fractured-city-prototype/styles.css)

```css
:root {
  --bg-dark: rgba(10, 13, 20, 0.86);
  --bg-panel: rgba(16, 21, 32, 0.94);
  --border-subtle: rgba(120, 150, 190, 0.24);
  --accent-cyan: #38bdf8;
  --accent-amber: #f59e0b;
  --accent-crimson: #ef4444;
  --accent-emerald: #10b981;
  --accent-violet: #a855f7;
  --text-main: #f1f5f9;
  --text-muted: #94a3b8;
}

* { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }

body, html {
  width: 100%; height: 100%; overflow: hidden;
  background: #07090e;
  font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  color: var(--text-main);
}

#game-canvas { position: fixed; inset: 0; width: 100vw; height: 100vh; display: block; z-index: 1; }
#fx-vignette { position: fixed; inset: 0; pointer-events: none; z-index: 2; transition: box-shadow 0.25s ease, backdrop-filter 0.25s ease; }
.fx-bleed { box-shadow: inset 0 0 95px rgba(220, 38, 38, 0.55); }
.fx-concussion { backdrop-filter: blur(2.2px) contrast(1.08); box-shadow: inset 0 0 120px rgba(245, 158, 11, 0.4); }
.fx-aether { box-shadow: inset 0 0 85px rgba(56, 189, 248, 0.45); }

#hud { position: fixed; inset: 0; z-index: 5; pointer-events: none; display: flex; flex-direction: column; justify-content: space-between; padding: 14px 18px; }
.hud-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 16px; }
.hud-card { background: var(--bg-dark); border: 1px solid var(--border-subtle); border-radius: 10px; padding: 11px 14px; backdrop-filter: blur(8px); box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45); }

.status-cluster { display: flex; gap: 14px; align-items: center; }
.body-diagram { width: 82px; height: 132px; position: relative; display: flex; flex-direction: column; align-items: center; justify-content: center; background: rgba(8, 12, 18, 0.75); border: 1px solid rgba(148, 163, 184, 0.2); border-radius: 8px; padding: 6px; }
.body-diagram svg { width: 68px; height: 116px; }
.limb-shape { stroke: rgba(255, 255, 255, 0.45); stroke-width: 1.5; transition: fill 0.2s ease, stroke 0.2s ease; }
.limb-ok { fill: rgba(16, 185, 129, 0.48); }
.limb-light { fill: rgba(250, 204, 21, 0.65); }
.limb-medium { fill: rgba(249, 115, 22, 0.75); }
.limb-heavy { fill: rgba(239, 68, 68, 0.88); animation: pulseRed 1s infinite alternate; }
.limb-armored { stroke: #38bdf8 !important; stroke-width: 2.6 !important; }
@keyframes pulseRed { from { opacity: 0.65; } to { opacity: 1; } }

.bars-box { min-width: 235px; display: flex; flex-direction: column; gap: 6px; }
.bar-row { display: flex; flex-direction: column; gap: 2px; }
.bar-label { display: flex; justify-content: space-between; font-size: 11.5px; font-weight: 600; letter-spacing: 0.2px; }
.bar-track { width: 100%; height: 8px; background: rgba(30, 41, 59, 0.85); border-radius: 4px; overflow: hidden; }
.bar-fill { height: 100%; transition: width 0.18s ease; }
.fill-hp { background: linear-gradient(90deg, #dc2626, #f87171); }
.fill-stamina { background: linear-gradient(90deg, #d97706, #fbbf24); }
.fill-aether { background: linear-gradient(90deg, #0284c7, #38bdf8); }
.fill-resolve { background: linear-gradient(90deg, #7c3aed, #c084fc); }

.injury-tags { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 4px; max-width: 260px; }
.tag-badge { font-size: 10.5px; padding: 2px 6px; border-radius: 4px; font-weight: 600; border: 1px solid transparent; }
.tag-danger { background: rgba(239, 68, 68, 0.22); color: #fca5a5; border-color: rgba(239, 68, 68, 0.45); }
.tag-warn { background: rgba(245, 158, 11, 0.22); color: #fcd34d; border-color: rgba(245, 158, 11, 0.45); }
.tag-info { background: rgba(56, 189, 248, 0.2); color: #7dd3fc; border-color: rgba(56, 189, 248, 0.4); }
.tag-good { background: rgba(16, 185, 129, 0.2); color: #6ee7b7; border-color: rgba(16, 185, 129, 0.4); }

.world-cluster { display: flex; flex-direction: column; align-items: flex-end; gap: 8px; pointer-events: auto; }
.zone-title { font-size: 14px; font-weight: 700; color: var(--accent-cyan); }
.sub-meta { font-size: 12px; color: var(--text-muted); margin-top: 2px; }
.hud-actions { display: flex; gap: 6px; flex-wrap: wrap; justify-content: flex-end; }
.hud-btn { background: rgba(30, 41, 59, 0.9); color: var(--text-main); border: 1px solid var(--border-subtle); border-radius: 6px; padding: 5px 10px; font-size: 11.5px; font-weight: 600; cursor: pointer; transition: all 0.15s ease; }
.hud-btn:hover { background: rgba(51, 65, 85, 0.95); border-color: var(--accent-cyan); }
.hud-btn.danger-btn { border-color: rgba(239, 68, 68, 0.45); color: #fca5a5; }

.objective-box { max-width: 330px; text-align: right; }
.minimap-wrap { display: flex; align-items: center; gap: 10px; }
#minimap-canvas { width: 148px; height: 148px; border-radius: 8px; border: 1px solid rgba(56, 189, 248, 0.45); background: rgba(8, 12, 20, 0.92); }
.objective-header { font-size: 11px; text-transform: uppercase; letter-spacing: 0.8px; color: var(--accent-amber); font-weight: 700; }
.objective-list { font-size: 12px; color: #e2e8f0; margin-top: 4px; line-height: 1.45; }

#center-hud { position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%); z-index: 6; pointer-events: none; display: flex; flex-direction: column; align-items: center; }
#crosshair { width: 18px; height: 18px; position: relative; transition: transform 0.08s ease; }
#crosshair::before, #crosshair::after { content: ''; position: absolute; background: rgba(255, 255, 255, 0.88); box-shadow: 0 0 4px rgba(0, 0, 0, 0.9); }
#crosshair::before { top: 8px; left: 2px; width: 14px; height: 2px; }
#crosshair::after { left: 8px; top: 2px; width: 2px; height: 14px; }
#crosshair.aim-hostile::before, #crosshair.aim-hostile::after { background: #ef4444; }
#crosshair.aim-interact::before, #crosshair.aim-interact::after { background: #38bdf8; }

#target-readout { margin-top: 14px; font-size: 12px; font-weight: 600; padding: 5px 10px; border-radius: 6px; background: rgba(9, 13, 22, 0.88); border: 1px solid rgba(148, 163, 184, 0.32); max-width: 340px; white-space: normal; text-align: center; line-height: 1.35; display: none; }
#action-progress-wrap { margin-top: 8px; width: 170px; height: 7px; background: rgba(15, 23, 42, 0.9); border: 1px solid rgba(56, 189, 248, 0.45); border-radius: 4px; overflow: hidden; display: none; }
#action-progress-bar { height: 100%; width: 0%; background: linear-gradient(90deg, #38bdf8, #a855f7); }
#stealth-banner { position: fixed; top: 78px; left: 50%; transform: translateX(-50%); z-index: 6; padding: 6px 16px; border-radius: 20px; font-size: 12.5px; font-weight: 700; background: rgba(15, 23, 42, 0.9); border: 1px solid var(--accent-amber); color: #fde68a; display: none; }

.hud-bottom { display: flex; justify-content: space-between; align-items: flex-end; gap: 10px; }
#event-log { flex: 1; min-width: 170px; max-width: 340px; max-height: 126px; overflow: hidden; display: flex; flex-direction: column; justify-content: flex-end; gap: 4px; background: rgba(10, 14, 22, 0.72); border: 1px solid rgba(148, 163, 184, 0.18); border-radius: 8px; padding: 7px 9px; }
.log-item { font-size: 11.5px; line-height: 1.32; color: #cbd5e1; border-left: 2.5px solid #64748b; padding-left: 7px; }
.log-item.log-combat { border-color: #ef4444; color: #fecaca; }
.log-item.log-social { border-color: #c084fc; color: #e9d5ff; }
.log-item.log-craft { border-color: #38bdf8; color: #bae6fd; }
.log-item.log-warn { border-color: #f59e0b; color: #fde68a; }
.log-item.log-good { border-color: #10b981; color: #a7f3d0; }

#hotbar { display: flex; gap: 6px; pointer-events: auto; flex-shrink: 0; }
.slot { width: 78px; min-height: 62px; background: rgba(15, 23, 42, 0.88); border: 1px solid rgba(148, 163, 184, 0.28); border-radius: 8px; padding: 5px 6px; display: flex; flex-direction: column; justify-content: space-between; gap: 2px; cursor: pointer; transition: all 0.14s ease; }
@media (max-width: 1020px) { .controls-hint { display: none; } }
.slot.active { border-color: var(--accent-cyan); background: rgba(14, 42, 68, 0.92); transform: translateY(-3px); box-shadow: 0 0 14px rgba(56, 189, 248, 0.35); }
.slot-key { font-size: 10px; color: var(--accent-amber); font-weight: 700; white-space: nowrap; }
.slot-name { font-size: 10.8px; font-weight: 600; color: #f8fafc; line-height: 1.18; }
.slot-sub { font-size: 9.2px; color: var(--text-muted); line-height: 1.15; }
.controls-hint { font-size: 11px; color: var(--text-muted); background: rgba(10, 14, 22, 0.78); border: 1px solid rgba(148, 163, 184, 0.18); padding: 7px 11px; border-radius: 8px; line-height: 1.45; max-width: 280px; }

.modal-backdrop { position: fixed; inset: 0; z-index: 20; background: rgba(4, 7, 13, 0.8); backdrop-filter: blur(6px); display: none; align-items: center; justify-content: center; padding: 20px; }
.modal-backdrop.show { display: flex; }
.modal-box { background: var(--bg-panel); border: 1px solid rgba(56, 189, 248, 0.35); border-radius: 12px; max-width: 820px; width: 100%; max-height: 88vh; overflow-y: auto; padding: 22px 26px; box-shadow: 0 20px 50px rgba(0, 0, 0, 0.75); }
.modal-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid rgba(148, 163, 184, 0.2); padding-bottom: 12px; margin-bottom: 16px; }
.modal-title { font-size: 19px; font-weight: 700; color: var(--accent-cyan); }
.close-btn { background: rgba(51, 65, 85, 0.8); color: #f1f5f9; border: 1px solid rgba(148, 163, 184, 0.3); border-radius: 6px; padding: 5px 12px; cursor: pointer; font-weight: 600; }
.dialogue-speaker { font-size: 13px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.6px; color: var(--accent-amber); margin-bottom: 6px; }
.dialogue-body { font-size: 14.5px; line-height: 1.6; color: #e2e8f0; background: rgba(9, 13, 22, 0.65); padding: 14px 16px; border-radius: 8px; border-left: 3px solid var(--accent-cyan); margin-bottom: 16px; }
.choice-list { display: flex; flex-direction: column; gap: 9px; }
.choice-btn { text-align: left; background: rgba(30, 41, 59, 0.85); color: #f8fafc; border: 1px solid rgba(148, 163, 184, 0.3); border-radius: 8px; padding: 11px 14px; font-size: 13.5px; cursor: pointer; transition: all 0.15s ease; line-height: 1.4; }
.choice-btn:hover:not(:disabled) { background: rgba(14, 52, 84, 0.9); border-color: var(--accent-cyan); transform: translateX(3px); }
.choice-btn:disabled { opacity: 0.45; cursor: not-allowed; }
.choice-tag { display: inline-block; font-size: 11px; font-weight: 700; padding: 1px 6px; border-radius: 4px; margin-right: 6px; }
.grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.panel-section { background: rgba(9, 13, 22, 0.65); border: 1px solid rgba(148, 163, 184, 0.2); border-radius: 8px; padding: 12px 14px; }
.panel-section h3 { font-size: 14px; color: var(--accent-amber); margin-bottom: 8px; }
.item-row { display: flex; justify-content: space-between; align-items: center; padding: 7px 8px; border-bottom: 1px solid rgba(148, 163, 184, 0.12); font-size: 12.5px; }
.item-row:last-child { border-bottom: none; }
.action-btn { background: linear-gradient(135deg, #0284c7, #2563eb); color: white; border: none; border-radius: 6px; padding: 6px 12px; font-size: 12px; font-weight: 600; cursor: pointer; white-space: nowrap; flex-shrink: 0; }
.action-btn:hover:not(:disabled) { filter: brightness(1.12); }
.action-btn:disabled { background: #334155; color: #94a3b8; cursor: not-allowed; }
.action-btn.amber { background: linear-gradient(135deg, #d97706, #ea580c); }
.action-btn.crimson { background: linear-gradient(135deg, #dc2626, #991b1b); }
.action-btn.emerald { background: linear-gradient(135deg, #059669, #10b981); }
.hero-badge { display: inline-block; font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 1px; padding: 3px 9px; border-radius: 4px; background: rgba(56, 189, 248, 0.18); color: var(--accent-cyan); border: 1px solid rgba(56, 189, 248, 0.4); margin-bottom: 8px; }
.feature-pills { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin: 14px 0; }
.feature-pill { background: rgba(15, 23, 42, 0.85); border: 1px solid rgba(148, 163, 184, 0.22); border-radius: 8px; padding: 10px 12px; font-size: 12.5px; line-height: 1.45; }
.feature-pill strong { color: #38bdf8; display: block; margin-bottom: 3px; }
#pointer-banner { position: fixed; bottom: 92px; left: 50%; transform: translateX(-50%); z-index: 8; background: rgba(14, 42, 68, 0.92); border: 1px solid var(--accent-cyan); color: #e0f2fe; padding: 6px 14px; border-radius: 20px; font-size: 12px; font-weight: 600; pointer-events: none; }
```

---

## 3. `engine3d.js` — Engine 3D WebGL Thuần & Raycast Từng Bộ Phận Cơ Thể

File gốc: [engine3d.js](file:///C:/Users/acer/.gemini/antigravity/scratch/fractured-city-prototype/engine3d.js)

```javascript
// engine3d.js - Pure WebGL First-Person 3D Engine with Hit-Location Raycasting & Procedural Urban-Arcane Textures

class Engine3D {
  constructor(canvas) {
    this.canvas = canvas;
    this.gl = canvas.getContext('webgl', { antialias: true, alpha: false });
    if (!this.gl) {
      throw new Error('WebGL không khả dụng trên trình duyệt này.');
    }

    this.camera = {
      x: -36,
      y: 1.68,
      z: -32,
      yaw: 0.4,
      pitch: 0,
      roll: 0,
      fov: (68 * Math.PI) / 180
    };

    this.staticBoxes = []; // Walls, floors, furniture, ore veins, interactive props
    this.actors = [];      // Articulated 3D NPCs with HEAD, TORSO, ARM_L, ARM_R, LEG_L, LEG_R
    this.beams = [];       // Temporary 3D beams / kinetic waves / refraction rays
    this.lootCrates = [];  // Dropped corpses (15m) & Reincarnation secret caches (12h)

    this.swingAnim = 0;
    this.blockRatio = 0;
    this.heldMode = 'fist';
    this.time = 0;

    this._initShaders();
    this._initUnitCube();
    this._initTextures();
    this.resize();
    window.addEventListener('resize', () => this.resize());
  }

  resize() {
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    this.canvas.width = Math.floor(window.innerWidth * dpr);
    this.canvas.height = Math.floor(window.innerHeight * dpr);
    this.gl.viewport(0, 0, this.canvas.width, this.canvas.height);
  }

  _initShaders() {
    const gl = this.gl;
    const vsSource = `
      attribute vec3 aPos;
      attribute vec3 aNormal;
      attribute vec2 aUV;

      uniform mat4 uProj;
      uniform mat4 uView;
      uniform mat4 uModel;
      uniform vec2 uUVScale;

      varying vec3 vNormal;
      varying vec3 vWorldPos;
      varying vec2 vUV;

      void main() {
        vec4 worldPos = uModel * vec4(aPos, 1.0);
        vWorldPos = worldPos.xyz;
        vNormal = normalize(mat3(uModel[0].xyz, uModel[1].xyz, uModel[2].xyz) * aNormal);
        vUV = aUV * uUVScale;
        gl_Position = uProj * uView * worldPos;
      }
    `;

    const fsSource = `
      precision mediump float;
      varying vec3 vNormal;
      varying vec3 vWorldPos;
      varying vec2 vUV;

      uniform vec4 uColor;
      uniform float uEmissive;
      uniform sampler2D uTex;
      uniform vec3 uCamPos;
      uniform vec3 uFogColor;
      uniform float uFogDensity;

      void main() {
        vec4 texCol = texture2D(uTex, vUV);
        vec3 base = uColor.rgb * texCol.rgb;

        vec3 lightDir1 = normalize(vec3(0.45, 0.88, 0.32));
        vec3 lightDir2 = normalize(vec3(-0.5, 0.35, -0.65));
        float diff1 = max(dot(vNormal, lightDir1), 0.0);
        float diff2 = max(dot(vNormal, lightDir2), 0.0) * 0.35;

        float ambient = 0.36 + uEmissive;
        vec3 lit = base * min(ambient + diff1 * 0.62 + diff2, 1.65);

        float dist = length(vWorldPos - uCamPos);
        float fogFactor = clamp(1.0 - exp(-uFogDensity * dist * dist), 0.0, 0.92);
        vec3 finalCol = mix(lit, uFogColor, fogFactor);

        gl_FragColor = vec4(finalCol, uColor.a);
      }
    `;

    const compile = (type, src) => {
      const s = gl.createShader(type);
      gl.shaderSource(s, src);
      gl.compileShader(s);
      if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) {
        console.error(gl.getShaderInfoLog(s));
      }
      return s;
    };

    const prog = gl.createProgram();
    gl.attachShader(prog, compile(gl.VERTEX_SHADER, vsSource));
    gl.attachShader(prog, compile(gl.FRAGMENT_SHADER, fsSource));
    gl.linkProgram(prog);
    gl.useProgram(prog);
    this.prog = prog;

    this.attribs = {
      aPos: gl.getAttribLocation(prog, 'aPos'),
      aNormal: gl.getAttribLocation(prog, 'aNormal'),
      aUV: gl.getAttribLocation(prog, 'aUV')
    };

    this.uniforms = {
      uProj: gl.getUniformLocation(prog, 'uProj'),
      uView: gl.getUniformLocation(prog, 'uView'),
      uModel: gl.getUniformLocation(prog, 'uModel'),
      uColor: gl.getUniformLocation(prog, 'uColor'),
      uEmissive: gl.getUniformLocation(prog, 'uEmissive'),
      uUVScale: gl.getUniformLocation(prog, 'uUVScale'),
      uTex: gl.getUniformLocation(prog, 'uTex'),
      uCamPos: gl.getUniformLocation(prog, 'uCamPos'),
      uFogColor: gl.getUniformLocation(prog, 'uFogColor'),
      uFogDensity: gl.getUniformLocation(prog, 'uFogDensity')
    };

    gl.enable(gl.DEPTH_TEST);
    gl.enable(gl.BLEND);
    gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);
  }

  _initUnitCube() {
    const gl = this.gl;
    const v = [
      -0.5,-0.5, 0.5,  0,0,1,  0,1,   0.5,-0.5, 0.5,  0,0,1,  1,1,   0.5, 0.5, 0.5,  0,0,1,  1,0,
      -0.5,-0.5, 0.5,  0,0,1,  0,1,   0.5, 0.5, 0.5,  0,0,1,  1,0,  -0.5, 0.5, 0.5,  0,0,1,  0,0,
       0.5,-0.5,-0.5,  0,0,-1, 0,1,  -0.5,-0.5,-0.5,  0,0,-1, 1,1,  -0.5, 0.5,-0.5,  0,0,-1, 1,0,
       0.5,-0.5,-0.5,  0,0,-1, 0,1,  -0.5, 0.5,-0.5,  0,0,-1, 1,0,   0.5, 0.5,-0.5,  0,0,-1, 0,0,
      -0.5, 0.5, 0.5,  0,1,0,  0,1,   0.5, 0.5, 0.5,  0,1,0,  1,1,   0.5, 0.5,-0.5,  0,1,0,  1,0,
      -0.5, 0.5, 0.5,  0,1,0,  0,1,   0.5, 0.5,-0.5,  0,1,0,  1,0,  -0.5, 0.5,-0.5,  0,1,0,  0,0,
      -0.5,-0.5,-0.5,  0,-1,0, 0,1,   0.5,-0.5,-0.5,  0,-1,0, 1,1,   0.5,-0.5, 0.5,  0,-1,0, 1,0,
      -0.5,-0.5,-0.5,  0,-1,0, 0,1,   0.5,-0.5, 0.5,  0,-1,0, 1,0,  -0.5,-0.5, 0.5,  0,-1,0, 0,0,
       0.5,-0.5, 0.5,  1,0,0,  0,1,   0.5,-0.5,-0.5,  1,0,0,  1,1,   0.5, 0.5,-0.5,  1,0,0,  1,0,
       0.5,-0.5, 0.5,  1,0,0,  0,1,   0.5, 0.5,-0.5,  1,0,0,  1,0,   0.5, 0.5, 0.5,  1,0,0,  0,0,
      -0.5,-0.5,-0.5, -1,0,0,  0,1,  -0.5,-0.5, 0.5, -1,0,0,  1,1,  -0.5, 0.5, 0.5, -1,0,0,  1,0,
      -0.5,-0.5,-0.5, -1,0,0,  0,1,  -0.5, 0.5, 0.5, -1,0,0,  1,0,  -0.5, 0.5,-0.5, -1,0,0,  0,0
    ];

    this.vbo = gl.createBuffer();
    gl.bindBuffer(gl.ARRAY_BUFFER, this.vbo);
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(v), gl.STATIC_DRAW);

    const stride = 8 * 4;
    gl.enableVertexAttribArray(this.attribs.aPos);
    gl.vertexAttribPointer(this.attribs.aPos, 3, gl.FLOAT, false, stride, 0);
    gl.enableVertexAttribArray(this.attribs.aNormal);
    gl.vertexAttribPointer(this.attribs.aNormal, 3, gl.FLOAT, false, stride, 3 * 4);
    gl.enableVertexAttribArray(this.attribs.aUV);
    gl.vertexAttribPointer(this.attribs.aUV, 2, gl.FLOAT, false, stride, 6 * 4);
  }

  _makeCanvasTex(drawFn) {
    const gl = this.gl;
    const c = document.createElement('canvas');
    c.width = 128;
    c.height = 128;
    const ctx = c.getContext('2d');
    drawFn(ctx, 128, 128);

    const tex = gl.createTexture();
    gl.bindTexture(gl.TEXTURE_2D, tex);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, c);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.REPEAT);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.REPEAT);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR_MIPMAP_LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    gl.generateMipmap(gl.TEXTURE_2D);
    return tex;
  }

  _initTextures() {
    this.textures = {
      plain: this._makeCanvasTex((ctx, w, h) => {
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, w, h);
        for (let i = 0; i < 180; i++) {
          const g = 235 + Math.floor(Math.random() * 20);
          ctx.fillStyle = `rgb(${g},${g},${g})`;
          ctx.fillRect(Math.random() * w, Math.random() * h, 4, 4);
        }
      }),
      asphalt: this._makeCanvasTex((ctx, w, h) => {
        ctx.fillStyle = '#adb5bd';
        ctx.fillRect(0, 0, w, h);
        for (let i = 0; i < 650; i++) {
          const v = 140 + Math.floor(Math.random() * 65);
          ctx.fillStyle = `rgb(${v},${v},${v})`;
          ctx.fillRect(Math.random() * w, Math.random() * h, 2, 2);
        }
        ctx.strokeStyle = 'rgba(255,255,255,0.22)';
        ctx.lineWidth = 2;
        ctx.strokeRect(2, 2, w - 4, h - 4);
      }),
      brick: this._makeCanvasTex((ctx, w, h) => {
        ctx.fillStyle = '#cbd5e1';
        ctx.fillRect(0, 0, w, h);
        ctx.strokeStyle = '#64748b';
        ctx.lineWidth = 3;
        const rows = 4;
        const rh = h / rows;
        for (let r = 0; r < rows; r++) {
          const y = r * rh;
          ctx.beginPath();
          ctx.moveTo(0, y);
          ctx.lineTo(w, y);
          ctx.stroke();
          const offset = (r % 2) * (w / 4);
          for (let x = offset; x < w; x += w / 2) {
            ctx.beginPath();
            ctx.moveTo(x, y);
            ctx.lineTo(x, y + rh);
            ctx.stroke();
          }
        }
      }),
      tile: this._makeCanvasTex((ctx, w, h) => {
        ctx.fillStyle = '#e2e8f0';
        ctx.fillRect(0, 0, w, h);
        ctx.strokeStyle = '#94a3b8';
        ctx.lineWidth = 2;
        ctx.strokeRect(0, 0, w / 2, h / 2);
        ctx.strokeRect(w / 2, 0, w / 2, h / 2);
        ctx.strokeRect(0, h / 2, w / 2, h / 2);
        ctx.strokeRect(w / 2, h / 2, w / 2, h / 2);
      }),
      crystal: this._makeCanvasTex((ctx, w, h) => {
        const grad = ctx.createLinearGradient(0, 0, w, h);
        grad.addColorStop(0, '#ffffff');
        grad.addColorStop(0.5, '#bae6fd');
        grad.addColorStop(1, '#e9d5ff');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, w, h);
        ctx.strokeStyle = 'rgba(255,255,255,0.85)';
        ctx.lineWidth = 2;
        for (let i = 0; i < 10; i++) {
          ctx.beginPath();
          ctx.moveTo(Math.random() * w, Math.random() * h);
          ctx.lineTo(Math.random() * w, Math.random() * h);
          ctx.stroke();
        }
      })
    };
  }

  _perspective(fov, aspect, near, far) {
    const f = 1.0 / Math.tan(fov / 2);
    const nf = 1 / (near - far);
    return new Float32Array([
      f / aspect, 0, 0, 0,
      0, f, 0, 0,
      0, 0, (far + near) * nf, -1,
      0, 0, (2 * far * near) * nf, 0
    ]);
  }

  _viewMatrix(cam) {
    const cy = Math.cos(cam.yaw), sy = Math.sin(cam.yaw);
    const cp = Math.cos(cam.pitch), sp = Math.sin(cam.pitch);
    const cr = Math.cos(cam.roll), sr = Math.sin(cam.roll);

    const bx = -sy * cp, by = -sp, bz = cy * cp;
    const r0x = cy, r0y = 0, r0z = sy;
    const u0x = -sp * sy, u0y = cp, u0z = sp * cy;

    const rx = cr * r0x + sr * u0x;
    const ry = cr * r0y + sr * u0y;
    const rz = cr * r0z + sr * u0z;

    const ux = -sr * r0x + cr * u0x;
    const uy = -sr * r0y + cr * u0y;
    const uz = -sr * r0z + cr * u0z;

    const tx = -(rx * cam.x + ry * cam.y + rz * cam.z);
    const ty = -(ux * cam.x + uy * cam.y + uz * cam.z);
    const tz = -(bx * cam.x + by * cam.y + bz * cam.z);

    return new Float32Array([
      rx, ux, bx, 0,
      ry, uy, by, 0,
      rz, uz, bz, 0,
      tx, ty, tz, 1
    ]);
  }

  _modelMatrix(x, y, z, sx, sy, sz, yaw = 0, pitch = 0) {
    const cy = Math.cos(yaw), syaw = Math.sin(yaw);
    const cp = Math.cos(pitch), sp = Math.sin(pitch);

    return new Float32Array([
      cy * sx,            sp * syaw * sx,  -cp * syaw * sx, 0,
      0,                  cp * sy,          sp * sy,        0,
      syaw * sz,         -sp * cy * sz,     cp * cy * sz,   0,
      x,                  y,                z,              1
    ]);
  }

  _drawBox(x, y, z, sx, sy, sz, color, texName = 'plain', emissive = 0, yaw = 0, pitch = 0, uvScale = [1, 1]) {
    const gl = this.gl;
    const m = this._modelMatrix(x, y, z, sx, sy, sz, yaw, pitch);
    gl.uniformMatrix4fv(this.uniforms.uModel, false, m);
    gl.uniform4fv(this.uniforms.uColor, color);
    gl.uniform1f(this.uniforms.uEmissive, emissive);
    gl.uniform2fv(this.uniforms.uUVScale, uvScale);
    gl.bindTexture(gl.TEXTURE_2D, this.textures[texName] || this.textures.plain);
    gl.drawArrays(gl.TRIANGLES, 0, 36);
  }

  getActorLimbBoxes(actor) {
    if (actor.dead) return [];
    const { x, z, yaw, walkPhase = 0, attackAnim = 0, blockActive = false } = actor;
    const cos = Math.cos(yaw), sin = Math.sin(yaw);
    const localToWorld = (lx, ly, lz) => ({
      x: x + lx * cos + lz * sin,
      y: ly,
      z: z - lx * sin + lz * cos
    });

    const legSwing = Math.sin(walkPhase) * 0.14 * (actor.injuries.leg > 0 ? 0.45 : 1.0);
    const limpDrop = actor.injuries.leg >= 2 ? -0.06 : 0;
    const atkForward = Math.sin(attackAnim * Math.PI) * 0.36;

    const headPos = localToWorld(0, 1.58 + limpDrop, 0);
    const torsoPos = localToWorld(0, 1.08 + limpDrop, 0);
    const armLPos = localToWorld(-0.34, 1.08 + limpDrop + (blockActive ? 0.22 : 0), blockActive ? 0.22 : -legSwing * 0.6);
    const armRPos = localToWorld(0.34, 1.08 + limpDrop + (blockActive ? 0.22 : 0), blockActive ? 0.22 : atkForward + legSwing * 0.6);
    const legLPos = localToWorld(-0.14, 0.40, legSwing);
    const legRPos = localToWorld(0.14, 0.40, -legSwing);

    return [
      { part: 'HEAD', label: 'Đầu', ...headPos, sx: 0.34, sy: 0.34, sz: 0.34, color: actor.skinColor || [0.88, 0.73, 0.62, 1], armored: !!actor.armor?.head },
      { part: 'TORSO', label: 'Thân', ...torsoPos, sx: 0.46, sy: 0.62, sz: 0.28, color: actor.shirtColor || [0.22, 0.28, 0.38, 1], armored: !!actor.armor?.torso },
      { part: 'ARM_L', label: 'Tay Trái', ...armLPos, sx: 0.17, sy: 0.54, sz: 0.17, color: actor.sleeveColor || actor.shirtColor || [0.22, 0.28, 0.38, 1], armored: !!actor.armor?.arms },
      { part: 'ARM_R', label: 'Tay Phải (Cầm Vũ Khí)', ...armRPos, sx: 0.18, sy: 0.54, sz: 0.18, color: actor.sleeveColor || actor.shirtColor || [0.22, 0.28, 0.38, 1], armored: !!actor.armor?.arms },
      { part: 'LEG_L', label: 'Chân Trái', ...legLPos, sx: 0.19, sy: 0.76, sz: 0.20, color: actor.pantsColor || [0.14, 0.17, 0.23, 1], armored: !!actor.armor?.legs },
      { part: 'LEG_R', label: 'Chân Phải', ...legRPos, sx: 0.19, sy: 0.76, sz: 0.20, color: actor.pantsColor || [0.14, 0.17, 0.23, 1], armored: !!actor.armor?.legs }
    ];
  }

  getForwardVector() {
    const cp = Math.cos(this.camera.pitch);
    return {
      x: Math.sin(this.camera.yaw) * cp,
      y: Math.sin(this.camera.pitch),
      z: -Math.cos(this.camera.yaw) * cp
    };
  }

  _rayIntersectAABB(ox, oy, oz, dx, dy, dz, bx, by, bz, sx, sy, sz) {
    const minX = bx - sx * 0.5, maxX = bx + sx * 0.5;
    const minY = by - sy * 0.5, maxY = by + sy * 0.5;
    const minZ = bz - sz * 0.5, maxZ = bz + sz * 0.5;

    let tmin = -Infinity, tmax = Infinity;
    const axes = [[ox, dx, minX, maxX], [oy, dy, minY, maxY], [oz, dz, minZ, maxZ]];

    for (const [o, d, mn, mx] of axes) {
      if (Math.abs(d) < 1e-6) {
        if (o < mn || o > mx) return null;
      } else {
        let t1 = (mn - o) / d;
        let t2 = (mx - o) / d;
        if (t1 > t2) [t1, t2] = [t2, t1];
        tmin = Math.max(tmin, t1);
        tmax = Math.min(tmax, t2);
        if (tmin > tmax) return null;
      }
    }
    if (tmax < 0) return null;
    return tmin >= 0 ? tmin : tmax;
  }

  raycastCrosshair(maxDist = 4.5) {
    const { x: ox, y: oy, z: oz } = this.camera;
    const { x: dx, y: dy, z: dz } = this.getForwardVector();

    let best = null;
    let bestDist = maxDist;

    for (const box of this.staticBoxes) {
      if (box.hidden) continue;
      const t = this._rayIntersectAABB(ox, oy, oz, dx, dy, dz, box.x, box.y, box.z, box.sx, box.sy, box.sz);
      if (t !== null && t < bestDist) {
        bestDist = t;
        best = { type: box.interactType ? 'prop' : 'wall', dist: t, box };
      }
    }

    for (const crate of this.lootCrates) {
      if (crate.expired) continue;
      const t = this._rayIntersectAABB(ox, oy, oz, dx, dy, dz, crate.x, crate.y, crate.z, 0.75, 0.55, 0.75);
      if (t !== null && t < bestDist) {
        bestDist = t;
        best = { type: 'crate', dist: t, crate };
      }
    }

    for (const actor of this.actors) {
      if (actor.dead || actor.hidden) continue;
      const limbs = this.getActorLimbBoxes(actor);
      for (const limb of limbs) {
        const t = this._rayIntersectAABB(
          ox, oy, oz, dx, dy, dz,
          limb.x, limb.y, limb.z,
          limb.sx + 0.08, limb.sy + 0.06, limb.sz + 0.08
        );
        if (t !== null && t < bestDist) {
          bestDist = t;
          best = { type: 'actor', dist: t, actor, part: limb.part, partLabel: limb.label, armored: limb.armored };
        }
      }
    }

    return best;
  }

  hasLineOfSight(x1, y1, z1, x2, y2, z2) {
    const dx = x2 - x1, dy = y2 - y1, dz = z2 - z1;
    const total = Math.hypot(dx, dy, dz);
    if (total < 0.01) return true;
    const nx = dx / total, ny = dy / total, nz = dz / total;

    for (const box of this.staticBoxes) {
      if (!box.solid || box.transparent || box.hidden) continue;
      const t = this._rayIntersectAABB(x1, y1, z1, nx, ny, nz, box.x, box.y, box.z, box.sx, box.sy, box.sz);
      if (t !== null && t > 0.05 && t < total - 0.1) {
        return false;
      }
    }
    return true;
  }

  addBeam(x1, y1, z1, x2, y2, z2, color = [0.22, 0.75, 0.98, 0.85], duration = 0.25) {
    this.beams.push({ x1, y1, z1, x2, y2, z2, color, ttl: duration });
  }

  render(dt) {
    this.time += dt;
    const gl = this.gl;
    const aspect = this.canvas.width / Math.max(1, this.canvas.height);

    const sky = [0.055, 0.075, 0.125];
    gl.clearColor(sky[0], sky[1], sky[2], 1.0);
    gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);

    const proj = this._perspective(this.camera.fov, aspect, 0.08, 150.0);
    const view = this._viewMatrix(this.camera);

    gl.uniformMatrix4fv(this.uniforms.uProj, false, proj);
    gl.uniformMatrix4fv(this.uniforms.uView, false, view);
    gl.uniform3fv(this.uniforms.uCamPos, [this.camera.x, this.camera.y, this.camera.z]);
    gl.uniform3fv(this.uniforms.uFogColor, sky);
    gl.uniform1f(this.uniforms.uFogDensity, 0.00058);

    for (const b of this.staticBoxes) {
      if (b.hidden) continue;
      const pulse = b.pulse ? 0.14 * Math.sin(this.time * 3.5) : 0;
      this._drawBox(b.x, b.y, b.z, b.sx, b.sy, b.sz, b.color, b.tex || 'plain', (b.emissive || 0) + pulse, b.yaw || 0, 0, b.uv || [1, 1]);
    }

    for (const c of this.lootCrates) {
      if (c.expired) continue;
      const glow = 0.28 + 0.18 * Math.sin(this.time * 4.0);
      const col = c.isSecretCache ? [0.66, 0.33, 0.97, 1.0] : [0.92, 0.28, 0.28, 1.0];
      this._drawBox(c.x, c.y, c.z, 0.68, 0.45, 0.68, col, 'crystal', glow, this.time * 0.8);
    }

    for (const actor of this.actors) {
      if (actor.hidden) continue;
      if (actor.dead) {
        this._drawBox(actor.x, 0.18, actor.z, 0.55, 0.28, 1.55, actor.shirtColor || [0.3, 0.3, 0.35, 1], 'plain', 0, actor.yaw);
        continue;
      }

      const hitFlash = actor.hitFlash > 0 ? 0.45 : 0;
      const limbs = this.getActorLimbBoxes(actor);
      for (const limb of limbs) {
        let col = limb.color;
        if (actor.hitFlash > 0 && actor.lastHitPart === limb.part) col = [1.0, 0.25, 0.25, 1.0];
        this._drawBox(limb.x, limb.y, limb.z, limb.sx, limb.sy, limb.sz, col, 'plain', hitFlash, actor.yaw);

        if (limb.armored) {
          this._drawBox(limb.x, limb.y, limb.z, limb.sx + 0.04, limb.sy * 0.72, limb.sz + 0.04, [0.22, 0.65, 0.88, 0.78], 'crystal', 0.15, actor.yaw);
        }
      }

      if (actor.weapon) {
        const rightArm = limbs[3];
        const cos = Math.cos(actor.yaw), sin = Math.sin(actor.yaw);
        this._drawBox(rightArm.x + sin * 0.28, rightArm.y - 0.05, rightArm.z + cos * 0.28, 0.07, 0.07, 0.62, [0.75, 0.78, 0.84, 1.0], 'plain', actor.weapon === 'arcane_baton' ? 0.3 : 0.05, actor.yaw);
      }

      if (actor.role === 'proctor' && actor.patrolActive) {
        const sin = Math.sin(actor.yaw), cos = Math.cos(actor.yaw);
        this._drawBox(actor.x + sin * 3.4, 0.04, actor.z + cos * 3.4, 2.2, 0.02, 5.8, actor.jammedTimer > 0 ? [0.2, 0.8, 0.95, 0.18] : [0.95, 0.25, 0.2, 0.26], 'plain', 0.35, actor.yaw);
      }
    }

    for (let i = this.beams.length - 1; i >= 0; i--) {
      const bm = this.beams[i];
      bm.ttl -= dt;
      if (bm.ttl <= 0) {
        this.beams.splice(i, 1);
        continue;
      }
      const mx = (bm.x1 + bm.x2) * 0.5, my = (bm.y1 + bm.y2) * 0.5, mz = (bm.z1 + bm.z2) * 0.5;
      const dx = bm.x2 - bm.x1, dy = bm.y2 - bm.y1, dz = bm.z2 - bm.z1;
      const len = Math.hypot(dx, dy, dz);
      const yaw = Math.atan2(dx, dz);
      const pitch = -Math.asin(dy / Math.max(0.001, len));
      this._drawBox(mx, my, mz, 0.06, 0.06, len, bm.color, 'crystal', 0.85, yaw, pitch);
    }

    this._renderViewmodel(aspect);
  }

  _renderViewmodel(aspect) {
    const gl = this.gl;
    gl.clear(gl.DEPTH_BUFFER_BIT);
    const identity = new Float32Array([1,0,0,0, 0,1,0,0, 0,0,1,0, 0,0,0,1]);
    const proj = this._perspective((60 * Math.PI) / 180, aspect, 0.05, 5.0);
    gl.uniformMatrix4fv(this.uniforms.uProj, false, proj);
    gl.uniformMatrix4fv(this.uniforms.uView, false, identity);
    gl.uniform3fv(this.uniforms.uCamPos, [0, 0, 0]);

    const swing = Math.sin(this.swingAnim * Math.PI);
    const block = this.blockRatio;

    const hx = 0.28 - block * 0.16 - swing * 0.12;
    const hy = -0.26 + block * 0.14 - swing * 0.06;
    const hz = -0.48 - swing * 0.18;

    this._drawBox(hx, hy - 0.08, hz + 0.12, 0.09, 0.09, 0.32, [0.85, 0.70, 0.58, 1.0], 'plain', 0.08, -0.2 + block * 0.5, 0.25);

    if (this.heldMode === 'pickaxe') {
      this._drawBox(hx, hy + 0.06, hz - 0.06, 0.04, 0.36, 0.04, [0.45, 0.32, 0.2, 1], 'plain', 0.05, 0, -swing * 0.9);
      this._drawBox(hx, hy + 0.22, hz - 0.08, 0.24, 0.05, 0.06, [0.68, 0.76, 0.85, 1], 'plain', 0.15, 0, -swing * 0.9);
    } else if (this.heldMode === 'baton') {
      this._drawBox(hx, hy + 0.08, hz - 0.12, 0.045, 0.045, 0.52, [0.22, 0.68, 0.92, 1], 'crystal', 0.35, block * 0.9, 0.55 - swing * 0.95);
    } else if (this.heldMode === 'magic') {
      const pulse = 0.45 + 0.25 * Math.sin(this.time * 6);
      this._drawBox(hx - 0.02, hy + 0.05, hz - 0.08, 0.11, 0.11, 0.11, [0.35, 0.82, 1.0, 0.9], 'crystal', pulse, this.time * 2.2, this.time * 1.5);
    } else if (this.heldMode === 'recorder') {
      this._drawBox(hx, hy + 0.03, hz - 0.04, 0.08, 0.14, 0.03, [0.15, 0.2, 0.28, 1], 'plain', 0.15);
      this._drawBox(hx, hy + 0.08, hz - 0.06, 0.025, 0.025, 0.025, [0.95, 0.2, 0.2, 1], 'plain', 0.85);
    } else if (this.heldMode === 'prism') {
      this._drawBox(hx - 0.04, hy + 0.06, hz - 0.06, 0.13, 0.13, 0.05, [0.68, 0.88, 1.0, 0.78], 'crystal', 0.55, 0.3, 0.2);
    }
  }
}

window.Engine3D = Engine3D;
```

---

## 4. `world_data.js` — Kiến Trúc Bản Đồ 6 Khu Vực & NPC 3D

File gốc: [world_data.js](file:///C:/Users/acer/.gemini/antigravity/scratch/fractured-city-prototype/world_data.js)

```javascript
class WorldBuilder {
  static build(engine) {
    const boxes = [];
    const actors = [];

    const addBox = (x, y, z, sx, sy, sz, color, opts = {}) => {
      const b = {
        x, y, z, sx, sy, sz, color,
        solid: opts.solid !== undefined ? opts.solid : true,
        transparent: !!opts.transparent,
        tex: opts.tex || 'plain',
        emissive: opts.emissive || 0,
        pulse: !!opts.pulse,
        uv: opts.uv || [Math.max(1, Math.round(sx / 3)), Math.max(1, Math.round(sy / 3))],
        interactType: opts.interactType || null,
        interactId: opts.interactId || null,
        label: opts.label || '',
        yaw: opts.yaw || 0,
        hidden: !!opts.hidden,
        data: opts.data || {}
      };
      boxes.push(b);
      return b;
    };

    // 0. MAIN CITY GROUND & OUTER SKYLINE WALLS
    addBox(0, -0.15, 0, 112, 0.3, 112, [0.22, 0.25, 0.30, 1], { tex: 'asphalt', uv: [28, 28], solid: false });
    addBox(-2, 0.01, 0, 16, 0.02, 104, [0.16, 0.18, 0.22, 1], { tex: 'asphalt', uv: [4, 24], solid: false });
    for (let z = -44; z <= 44; z += 8) {
      addBox(-2, 0.02, z, 0.35, 0.02, 3.5, [0.92, 0.78, 0.25, 1], { solid: false, emissive: 0.2 });
    }

    addBox(0, 4, -54, 112, 8, 1.5, [0.15, 0.18, 0.24, 1], { tex: 'brick', uv: [24, 2] });
    addBox(0, 4, 54, 112, 8, 1.5, [0.15, 0.18, 0.24, 1], { tex: 'brick', uv: [24, 2] });
    addBox(-54, 4, 0, 1.5, 8, 112, [0.15, 0.18, 0.24, 1], { tex: 'brick', uv: [24, 2] });
    addBox(54, 4, 0, 1.5, 8, 112, [0.15, 0.18, 0.24, 1], { tex: 'brick', uv: [24, 2] });

    for (const z of [-32, -12, 8, 28]) {
      addBox(-10.5, 2.2, z, 0.18, 4.4, 0.18, [0.3, 0.35, 0.4, 1]);
      addBox(-9.8, 4.3, z, 1.4, 0.18, 0.32, [0.98, 0.85, 0.55, 1], { emissive: 0.85, solid: false });
      addBox(6.5, 2.2, z, 0.18, 4.4, 0.18, [0.3, 0.35, 0.4, 1]);
      addBox(5.8, 4.3, z, 1.4, 0.18, 0.32, [0.45, 0.85, 1.0, 1], { emissive: 0.85, solid: false });
    }

    addBox(-2, 1.15, -4, 2.4, 2.1, 0.35, [0.22, 0.32, 0.46, 1], {
      interactType: 'inspector_board', interactId: 'board_main',
      label: '[E] Bảng Tin Đô Thị & Hòm Tố Giác Thanh Tra Độc Lập', emissive: 0.18
    });
    addBox(-2, 2.45, -4, 2.6, 0.35, 0.45, [0.2, 0.78, 0.98, 1], { emissive: 0.7, solid: false });

    addBox(-13, 0.03, 2, 6, 0.06, 6, [0.82, 0.88, 0.92, 1], { tex: 'tile', solid: false });
    addBox(-13, 2.9, 2, 6.2, 0.25, 6.2, [0.15, 0.55, 0.52, 1], { emissive: 0.25 });
    addBox(-14.5, 0.55, 2, 1.1, 1.1, 3.6, [0.85, 0.92, 0.95, 1], {
      interactType: 'clinic_counter', label: '[E] Quầy Sơ Cứu & Trạm Y Tế Ngầm'
    });

    // 1. ZONE 1: CĂN HỘ 402 - GIA ĐÌNH
    addBox(-32, 0.02, -32, 24, 0.04, 20, [0.42, 0.34, 0.28, 1], { tex: 'tile', uv: [8, 8], solid: false });
    addBox(-32, 3.5, -32, 24.4, 0.25, 20.4, [0.25, 0.24, 0.26, 1]);
    addBox(-32, 1.75, -42, 24, 3.5, 0.5, [0.55, 0.52, 0.48, 1], { tex: 'brick' });
    addBox(-32, 1.75, -22, 24, 3.5, 0.5, [0.55, 0.52, 0.48, 1], { tex: 'brick' });
    addBox(-44, 1.75, -32, 0.5, 3.5, 20, [0.55, 0.52, 0.48, 1], { tex: 'brick' });
    addBox(-20, 1.75, -38, 0.5, 3.5, 8, [0.55, 0.52, 0.48, 1], { tex: 'brick' });
    addBox(-20, 1.75, -26, 0.5, 3.5, 8, [0.55, 0.52, 0.48, 1], { tex: 'brick' });
    addBox(-19.6, 2.85, -32, 0.3, 0.45, 4.2, [0.92, 0.45, 0.22, 1], { emissive: 0.5, solid: false });
    addBox(-35.5, 1.75, -39.0, 0.35, 3.5, 6.0, [0.48, 0.45, 0.42, 1]);
    addBox(-37.8, 0.52, -33.8, 1.1, 0.85, 0.9, [0.20, 0.58, 0.86, 1], {
      interactType: 'home_stash', interactId: 'home_backpack',
      label: '[E] Lấy Balo Cá Nhân, Tiền Làm Thêm & Sổ Ôn Thi', emissive: 0.32, pulse: true
    });
    addBox(-41.5, 0.3, -35, 2.2, 0.55, 3.2, [0.38, 0.42, 0.52, 1]);
    addBox(-29, 0.45, -31, 2.4, 0.85, 1.6, [0.45, 0.28, 0.18, 1]);
    addBox(-28.6, 1.02, -31.2, 0.22, 0.38, 0.22, [0.2, 0.72, 0.32, 0.9], { solid: false, emissive: 0.2 });

    // 2. ZONE 2: NHÀ TRỌ ĐỘC LẬP KHU B
    addBox(-33, 0.02, 24, 22, 0.04, 20, [0.72, 0.78, 0.84, 1], { tex: 'tile', uv: [8, 8], solid: false });
    addBox(-33, 3.6, 24, 22.4, 0.25, 20.4, [0.18, 0.26, 0.34, 1]);
    addBox(-33, 1.8, 14, 22, 3.6, 0.5, [0.32, 0.44, 0.56, 1], { tex: 'brick' });
    addBox(-33, 1.8, 34, 22, 3.6, 0.5, [0.32, 0.44, 0.56, 1], { tex: 'brick' });
    addBox(-44, 1.8, 24, 0.5, 3.6, 20, [0.32, 0.44, 0.56, 1], { tex: 'brick' });
    addBox(-22, 1.8, 17.75, 0.5, 3.6, 7.5, [0.32, 0.44, 0.56, 1], { tex: 'brick' });
    addBox(-22, 1.8, 30.25, 0.5, 3.6, 7.5, [0.32, 0.44, 0.56, 1], { tex: 'brick' });
    addBox(-21.6, 2.95, 24, 0.3, 0.5, 5.0, [0.12, 0.82, 0.58, 1], { emissive: 0.65, solid: false });
    addBox(-21.3, 1.2, 19.5, 0.4, 1.5, 1.1, [0.16, 0.68, 0.52, 1], {
      interactType: 'rent_hostel', label: '[E] Bảng Đăng Ký Thuê Phòng Tự Lập (500.000đ)', emissive: 0.35
    });
    addBox(-35, 0.55, 17.5, 3.2, 1.05, 1.4, [0.22, 0.55, 0.78, 1], {
      interactType: 'workbench', label: '[E] Bàn Thí Nghiệm Vật Lý & Chế Tạo Thiết Bị Ngầm', tex: 'crystal', emissive: 0.28
    });
    addBox(-40.5, 0.5, 29.5, 2.4, 0.9, 1.5, [0.55, 0.42, 0.28, 1], {
      interactType: 'study_desk', label: '[E] Bàn Ôn Luyện Quy Luật Vật Lý & Nghỉ Ngơi Hồi Phục'
    });
    addBox(-28, 0.9, 31.5, 1.4, 1.8, 1.1, [0.38, 0.46, 0.56, 1], {
      interactType: 'safe_locker', label: '[E] Két Lưu Trữ Bảo Toàn (Không mất khi chết)', emissive: 0.15
    });

    // 3. ZONE 3: HẺM KHOÁNG MẠCH NGẦM
    addBox(33, 0.02, -30, 30, 0.04, 28, [0.16, 0.15, 0.20, 1], { tex: 'asphalt', solid: false });
    addBox(33, 2.5, -44, 30, 5, 1.0, [0.22, 0.20, 0.26, 1], { tex: 'brick' });
    addBox(33, 2.5, -16, 30, 5, 1.0, [0.22, 0.20, 0.26, 1], { tex: 'brick' });
    addBox(48, 2.5, -30, 1.0, 5, 28, [0.22, 0.20, 0.26, 1], { tex: 'brick' });
    addBox(18, 2.5, -39, 0.8, 5, 10, [0.22, 0.20, 0.26, 1], { tex: 'brick' });
    addBox(18, 2.5, -20.5, 0.8, 5, 9, [0.22, 0.20, 0.26, 1], { tex: 'brick' });
    addBox(17.5, 3.4, -29.5, 0.35, 0.55, 6.5, [0.68, 0.32, 0.95, 1], { emissive: 0.7, solid: false });

    addBox(20.5, 0.55, -35.5, 1.1, 1.0, 1.1, [0.58, 0.42, 0.24, 1], {
      interactType: 'pickup_pickaxe', interactId: 'free_pickaxe',
      label: '[E] Nhặt Búa Khai Khoáng Cũ & Nẹp Ống Chân Bảo Hộ', emissive: 0.25, pulse: true
    });
    addBox(41, 0.95, -38, 1.9, 1.9, 1.9, [0.25, 0.85, 1.0, 0.95], {
      interactType: 'ore_vein', interactId: 'ore_lumen',
      label: '[Chuột Trái - Búa] Mạch Quặng Thấu Quang (Khúc xạ + Cộng hưởng Ma lực)',
      tex: 'crystal', emissive: 0.65, pulse: true,
      data: { oreType: 'lumen_quartz', name: 'Quặng Thấu Quang', hp: 3, maxHp: 3 }
    });
    addBox(43, 0.95, -25, 1.9, 1.9, 1.9, [0.72, 0.35, 0.98, 0.95], {
      interactType: 'ore_vein', interactId: 'ore_magne',
      label: '[Chuột Trái - Búa] Mạch Quặng Từ Trường (Cảm ứng điện từ + Xung lực)',
      tex: 'crystal', emissive: 0.65, pulse: true,
      data: { oreType: 'magne_ore', name: 'Quặng Từ Trường', hp: 3, maxHp: 3 }
    });
    addBox(30, 0.65, -39.5, 2.2, 1.3, 1.6, [0.62, 0.68, 0.76, 1], {
      interactType: 'ore_vein', interactId: 'ore_scrap',
      label: '[Chuột Trái - Búa] Phế Liệu Thép & Cuộn Đồng Dẫn Điện',
      tex: 'plain', emissive: 0.15,
      data: { oreType: 'scrap_metal', name: 'Thép & Đồng Dẫn Điện', hp: 2, maxHp: 2 }
    });

    // 4. ZONE 4: HỌC VIỆN QUỐC GIA & PHÒNG THI 3D
    addBox(32, 0.02, 26, 32, 0.04, 40, [0.86, 0.89, 0.94, 1], { tex: 'tile', uv: [14, 16], solid: false });
    addBox(32, 4.1, 26, 32.4, 0.25, 40.4, [0.20, 0.25, 0.34, 1]);
    addBox(32, 2.05, 6, 32, 4.1, 0.6, [0.68, 0.74, 0.82, 1], { tex: 'brick' });
    addBox(32, 2.05, 46, 32, 4.1, 0.6, [0.68, 0.74, 0.82, 1], { tex: 'brick' });
    addBox(48, 2.05, 26, 0.6, 4.1, 40, [0.68, 0.74, 0.82, 1], { tex: 'brick' });
    addBox(16, 2.05, 9.5, 0.6, 4.1, 7, [0.68, 0.74, 0.82, 1], { tex: 'brick' });
    addBox(16, 2.05, 32.5, 0.6, 4.1, 27, [0.68, 0.74, 0.82, 1], { tex: 'brick' });
    addBox(15.5, 3.3, 16, 0.35, 0.65, 7.5, [0.22, 0.68, 0.98, 1], { emissive: 0.75, solid: false });

    addBox(31, 2.05, 9.75, 0.45, 4.1, 7.5, [0.52, 0.58, 0.68, 1]);
    addBox(31, 2.05, 20.5, 0.45, 4.1, 7, [0.52, 0.58, 0.68, 1]);
    addBox(41, 0.5, 14, 1.8, 0.95, 3.0, [0.38, 0.22, 0.18, 1]);
    addBox(45.5, 1.05, 9.2, 1.2, 2.1, 1.2, [0.28, 0.34, 0.44, 1], {
      interactType: 'corrupt_cabinet', label: '[E] Tủ Hồ Sơ Mật Của Phó Giám Khảo Trương Vỹ', emissive: 0.2
    });

    addBox(18.75, 2.05, 24, 5.5, 4.1, 0.45, [0.52, 0.58, 0.68, 1]);
    addBox(37, 2.05, 24, 22, 4.1, 0.45, [0.52, 0.58, 0.68, 1]);

    const deskCoords = [[24, 30, false], [24, 35, true], [24, 40, false], [30, 30, false], [30, 35, false], [30, 40, false]];
    for (const [dx, dz, isPlayerDesk] of deskCoords) {
      addBox(dx, 0.48, dz, 1.5, 0.88, 1.1, isPlayerDesk ? [0.18, 0.58, 0.82, 1] : [0.52, 0.40, 0.28, 1], {
        interactType: isPlayerDesk ? 'exam_desk' : null,
        label: isPlayerDesk ? '[E] Bàn Thi Số 07 Của Bạn (Làm Bài / Nộp Bài Sát Hạch)' : '',
        emissive: isPlayerDesk ? 0.3 : 0
      });
    }

    addBox(39, 0.6, 43, 3.2, 1.15, 1.4, [0.35, 0.22, 0.25, 1], {
      interactType: 'sealed_matrix',
      label: '[Phong Ấn Đề Gốc] Bàn Giám Khảo - Chỉ đọc được qua góc khúc xạ 45° hoặc Lăng Kính',
      emissive: 0.25
    });
    addBox(39, 1.45, 43, 1.5, 0.65, 0.15, [0.95, 0.72, 0.22, 0.92], { tex: 'crystal', emissive: 0.75, pulse: true, solid: false });
    addBox(46.8, 1.65, 36.5, 0.25, 2.3, 4.2, [0.55, 0.88, 1.0, 0.72], {
      interactType: 'optical_glass',
      label: '[Góc Phản Xạ 45°] Dùng Lăng Kính Thấu Quang [Phím 6 + Chuột Trái] để tự giải mã đề gốc!',
      tex: 'crystal', emissive: 0.55, transparent: true
    });
    addBox(45.5, 3.2, 26.5, 0.8, 0.6, 0.8, [0.92, 0.2, 0.2, 1], {
      interactType: 'exam_camera',
      label: '[E] Camera Giám Sát Phòng Thi (Có thể gây nhiễu bằng Bộ Nhiễu Từ Mini)',
      emissive: 0.75, pulse: true
    });

    // 5. ZONE 5: ĐẤU TRƯỜNG NGẦM BẾN CẢNG
    addBox(-2, 0.03, 36, 20, 0.06, 20, [0.26, 0.18, 0.18, 1], { tex: 'asphalt', solid: false });
    addBox(-2, 1.1, 46, 20, 2.2, 0.5, [0.35, 0.22, 0.22, 1], { tex: 'brick' });
    addBox(-12, 1.1, 36, 0.5, 2.2, 20, [0.35, 0.22, 0.22, 1], { tex: 'brick' });
    addBox(8, 1.1, 36, 0.5, 2.2, 20, [0.35, 0.22, 0.22, 1], { tex: 'brick' });
    addBox(-8, 1.1, 26, 8, 2.2, 0.5, [0.35, 0.22, 0.22, 1], { tex: 'brick' });
    addBox(4, 1.1, 26, 8, 2.2, 0.5, [0.35, 0.22, 0.22, 1], { tex: 'brick' });
    addBox(-2, 2.8, 26, 5.5, 0.5, 0.4, [0.95, 0.28, 0.25, 1], { emissive: 0.75, solid: false });

    // 6. POPULATE ARTICULATED 3D NPCs
    const makeActor = (cfg) => ({
      id: cfg.id, name: cfg.name, role: cfg.role, x: cfg.x, z: cfg.z, homeX: cfg.x, homeZ: cfg.z,
      yaw: cfg.yaw || 0, hp: cfg.hp || 100, maxHp: cfg.maxHp || 100, hostile: !!cfg.hostile,
      dead: false, hidden: !!cfg.hidden, weapon: cfg.weapon || null, baseDamage: cfg.baseDamage || 12,
      speed: cfg.speed || 2.8, armor: cfg.armor || { head: false, torso: false, arms: false, legs: false },
      injuries: { head: 0, torso: 0, arm: 0, leg: 0 }, bleed: 0, walkPhase: 0, attackAnim: 0, attackCooldown: 0,
      blockActive: false, hitFlash: 0, lastHitPart: null,
      skinColor: cfg.skinColor || [0.90, 0.75, 0.64, 1],
      shirtColor: cfg.shirtColor || [0.3, 0.35, 0.45, 1],
      pantsColor: cfg.pantsColor || [0.16, 0.19, 0.25, 1],
      patrolActive: !!cfg.patrolActive, patrolZMin: cfg.patrolZMin || 28, patrolZMax: cfg.patrolZMax || 41,
      patrolDir: 1, jammedTimer: 0, recordedEvidence: false
    });

    actors.push(makeActor({ id: 'uncle_khai', name: 'Ông Khải (Chú Ruột - 45t)', role: 'domestic_abuser', x: -26.5, z: -32, yaw: -Math.PI / 2, hp: 95, maxHp: 95, weapon: 'bottle_club', baseDamage: 15, speed: 2.9, shirtColor: [0.58, 0.24, 0.20, 1], pantsColor: [0.22, 0.22, 0.20, 1] }));
    actors.push(makeActor({ id: 'dr_minh_anh', name: 'Bác Sĩ Ngầm Minh Anh (24t)', role: 'medic_ally', x: -12.5, z: 2.0, yaw: Math.PI / 2, hp: 100, shirtColor: [0.88, 0.94, 0.96, 1], pantsColor: [0.18, 0.36, 0.48, 1] }));
    actors.push(makeActor({ id: 'thug_leader', name: 'Gã Côn Đồ "Sẹo" (Bảo kê mỏ - 26t)', role: 'street_thug', x: 26.5, z: -29.0, yaw: -Math.PI / 2, hp: 115, maxHp: 115, hostile: true, weapon: 'iron_pipe', baseDamage: 16, speed: 3.15, armor: { head: false, torso: true, arms: false, legs: false }, shirtColor: [0.20, 0.20, 0.24, 1], pantsColor: [0.28, 0.18, 0.18, 1] }));
    actors.push(makeActor({ id: 'lam_ha', name: 'Lâm Hạ (Thí sinh Sát hạch - 20t)', role: 'student_ally', x: 21.5, z: 11.5, yaw: 0, hp: 90, shirtColor: [0.32, 0.56, 0.82, 1], pantsColor: [0.18, 0.22, 0.34, 1] }));
    actors.push(makeActor({ id: 'hoang_bach', name: 'Hoàng Bách (Con ông cháu cha - 21t)', role: 'nepotism_broker', x: 22.0, z: 20.5, yaw: Math.PI, hp: 95, shirtColor: [0.78, 0.62, 0.18, 1], pantsColor: [0.15, 0.15, 0.18, 1] }));
    actors.push(makeActor({ id: 'truong_vy', name: 'Phó Giám Khảo Trương Vỹ (42t)', role: 'corrupt_examiner', x: 39.0, z: 14.0, yaw: -Math.PI / 2, hp: 110, maxHp: 110, weapon: 'arcane_baton', baseDamage: 17, speed: 3.0, armor: { head: false, torso: true, arms: false, legs: false }, shirtColor: [0.36, 0.14, 0.44, 1], pantsColor: [0.12, 0.12, 0.16, 1] }));
    actors.push(makeActor({ id: 'exam_proctor', name: 'Giám Thị Phòng Thi Nghiêm Ngặt', role: 'proctor', x: 34.5, z: 30.0, yaw: 0, hp: 130, patrolActive: true, patrolZMin: 27.5, patrolZMax: 41.5, speed: 2.2, shirtColor: [0.14, 0.24, 0.38, 1], pantsColor: [0.10, 0.14, 0.22, 1] }));
    actors.push(makeActor({ id: 'arena_master', name: 'Quản Lý Đấu Trường "Búa Tạ" (35t)', role: 'arena_master', x: -5.5, z: 27.5, yaw: 0, hp: 140, shirtColor: [0.65, 0.32, 0.16, 1], pantsColor: [0.18, 0.16, 0.16, 1] }));
    actors.push(makeActor({ id: 'arena_champion', name: 'Võ Sĩ Lồng Sắt Hạng Nặng (28t)', role: 'arena_fighter', x: -2.0, z: 39.0, yaw: Math.PI, hp: 145, maxHp: 145, weapon: 'arcane_baton', baseDamage: 20, speed: 3.25, armor: { head: true, torso: true, arms: false, legs: false }, shirtColor: [0.72, 0.18, 0.18, 1], pantsColor: [0.22, 0.22, 0.26, 1] }));

    engine.staticBoxes = boxes;
    engine.actors = actors;
  }

  static getZoneName(x, z) {
    if (x < -19 && z < -21) return 'Căn Hộ 402 (Nhà Cũ - Vùng Nguy Cơ Bạo Hành)';
    if (x < -21 && z > 13) return 'Nhà Trọ Độc Lập Khu B (Nơi Tự Lập & Chế Tạo)';
    if (x > 17 && z < -15) return 'Hẻm Khoáng Mạch Ngầm (Khai Khoáng & Côn Đồ)';
    if (x > 30.5 && z >= 6 && z < 24) return 'Văn Phòng Riêng Phó Giám Khảo Trương Vỹ';
    if (x > 16 && z >= 24 && z <= 46) return 'Phòng Thi Sát Hạch Đại Học (Giám Sát 3D)';
    if (x > 15.5 && z >= 6 && z < 24) return 'Tiền Sảnh Học Viện Quốc Gia';
    if (x > -13 && x < 9 && z > 25) return 'Đấu Trường Ngầm Bến Cảng (PvP / Life Wager)';
    return 'Đại Lộ Khu Phố Xám (Trung Tâm Đô Thị)';
  }
}

window.WorldBuilder = WorldBuilder;
```

---

## 5. `systems.js` — Hệ Thống Khoáng Vật, Chế Tạo Magitech & Đề Thi Sát Hạch

File gốc: [systems.js](file:///C:/Users/acer/.gemini/antigravity/scratch/fractured-city-prototype/systems.js)

```javascript
const MATERIAL_DB = {
  lumen_quartz: {
    name: 'Quặng Thấu Quang (Lumen-Quartz)',
    props: ['Khúc xạ ánh sáng', 'Cộng hưởng ma lực'],
    desc: 'Khoáng vật ngầm bẻ cong tia sáng theo góc tới và khuếch đại sóng ma lực.'
  },
  magne_ore: {
    name: 'Quặng Từ Trường (Magne-Ore)',
    props: ['Cảm ứng điện từ', 'Xung động lượng'],
    desc: 'Quặng nặng sinh từ trường biến thiên, gây nhiễu mạch điện hoặc đẩy lùi vật chất.'
  },
  scrap_metal: {
    name: 'Thép & Cuộn Đồng Phế Liệu',
    props: ['Độ cứng cơ học', 'Dẫn điện'],
    desc: 'Vật liệu đời thực dùng làm khung vũ khí, giáp chắn hoặc cuộn cảm điện từ.'
  }
};

const EXPERIMENT_RECIPES = [
  {
    id: 'craft_prism_monocle',
    resultKey: 'prism_monocle',
    name: 'Lăng Kính Thấu Quang Tự Chế',
    req: { lumen_quartz: 1, scrap_metal: 1 },
    principle: 'Vật lý Quang học (Khúc xạ 45°) + Cộng hưởng Ma lực',
    desc: 'Cho phép tự đọc xuyên Phong Ấn Đề Gốc từ cửa kính phản xạ phòng thi mà KHÔNG cần nhờ vả hay dùng quan hệ với ai!'
  },
  {
    id: 'craft_emp_jammer',
    resultKey: 'emp_jammer',
    name: 'Bộ Nhiễu Từ Mini (x2)',
    req: { magne_ore: 1, scrap_metal: 1 },
    principle: 'Định luật Cảm ứng Điện từ Faraday + Quặng Từ Trường',
    desc: 'Làm tê liệt Camera giám sát và gây nhiễu thiết bị của Giám thị phòng thi trong 15 giây.'
  },
  {
    id: 'craft_aether_baton',
    resultKey: 'aether_baton',
    name: 'Đoản Côn Cộng Hưởng Từ Lực',
    req: { magne_ore: 1, lumen_quartz: 1, scrap_metal: 1 },
    principle: 'Magitech: Khung thép dẫn từ + Lõi xung động năng',
    desc: 'Vũ khí tự vệ cao cấp: tăng mạnh lực đánh trúng Tay/Chân và khả năng phá thế kẻ bạo hành.'
  },
  {
    id: 'craft_torso_vest',
    resultKey: 'torso_vest',
    name: 'Áo Khoác Gia Cố Mảnh Quặng (Giáp Thân)',
    req: { scrap_metal: 2 },
    principle: 'Phân tán xung lực va chạm vùng Ngực - Bụng',
    desc: 'Bảo vệ vùng THÂN trực tiếp: giảm 55% sát thương và chặn chảy máu khi trúng đòn vào thân.'
  },
  {
    id: 'craft_aether_salve',
    resultKey: 'aether_salve',
    name: 'Tinh Thể Hàn Mạch (Chữa Lành Sâu)',
    req: { lumen_quartz: 1, magne_ore: 1 },
    principle: 'Phép thuật sinh học: Khâu kín mô rách & phục hồi chấn thương xương khớp',
    desc: 'Khác với băng gạc thường chỉ cầm máu tạm thời, vật phẩm này chữa dứt điểm chấn thương Đầu/Tay/Chân!'
  }
];

const EXAM_QUESTIONS = [
  {
    q: 'Câu 1 [Vật lý Khúc xạ & Thực tế]: Để nhìn thấy mặt bảng đặt lệch sau vách chắn qua một tấm kính phẳng mà không đứng trực diện trước mặt giám thị, tia sáng phải thỏa mãn quy luật nào?',
    options: [
      'Góc phản xạ bằng góc tới (i\' = i) và nằm trong cùng mặt phẳng tới',
      'Tia sáng tự uốn cong ngẫu nhiên theo cấp độ nhân vật',
      'Cường độ sáng càng nhỏ thì góc phản xạ càng lớn'
    ],
    correct: 0,
    soloHint: '[Lăng Kính giải mã]: Đáp án niêm phong #1 -> i\' = i (Định luật phản xạ ánh sáng).'
  },
  {
    q: 'Câu 2 [Cơ học Va chạm & Tự vệ]: Khi một kẻ nặng cân lao tới vung gậy bổ từ trên xuống, vì sao đánh tạt vào cổ chân trụ hoặc khớp gối của hắn lại hiệu quả hơn đỡ cứng trực diện?',
    options: [
      'Vì chân không có máu nên đối phương bất tỉnh ngay',
      'Phá vỡ điểm tựa trọng tâm khi mô-men quán tính đang lớn khiến hắn mất thăng bằng và giảm tốc độ di chuyển',
      'Vì đánh vào chân tự động tăng chỉ số Level nhân vật'
    ],
    correct: 1,
    soloHint: '[Lăng Kính giải mã]: Đáp án niêm phong #2 -> Phá điểm tựa trọng tâm & mô-men quán tính.'
  },
  {
    q: 'Câu 3 [Điện từ & Khoáng vật Ngầm]: Khi cho từ thông của Quặng Từ Trường biến thiên nhanh qua cuộn dây đồng khép kín gần Camera giám sát, hiện tượng gì xảy ra?',
    options: [
      'Cuộn dây biến thành vàng nguyên chất',
      'Xuất hiện dòng điện cảm ứng và xung điện từ gây nhiễu mạch cảm biến',
      'Không có hiện tượng gì vì điện và từ hoàn toàn tách biệt'
    ],
    correct: 1,
    soloHint: '[Lăng Kính giải mã]: Đáp án niêm phong #3 -> Dòng điện cảm ứng & xung điện từ gây nhiễu.'
  }
];

window.MATERIAL_DB = MATERIAL_DB;
window.EXPERIMENT_RECIPES = EXPERIMENT_RECIPES;
window.EXAM_QUESTIONS = EXAM_QUESTIONS;
```

---

## 6. `game.js` — Vòng Lặp Vật Lý, Chiến Đấu, Chống Quấy Rối, Gian Lận Khúc Xạ 45° & Tái Sinh

File gốc: [game.js](file:///C:/Users/acer/.gemini/antigravity/scratch/fractured-city-prototype/game.js)

```javascript
class SoundFX {
  constructor() { this.ctx = null; }
  _ensure() {
    if (!this.ctx) {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (AC) this.ctx = new AC();
    }
    if (this.ctx && this.ctx.state === 'suspended') {
      this.ctx.resume().catch(() => {});
    }
  }
  tone(freq = 220, dur = 0.1, type = 'sine', vol = 0.12, slideTo = null) {
    try {
      this._ensure();
      if (!this.ctx) return;
      const t = this.ctx.currentTime;
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, t);
      if (slideTo) osc.frequency.exponentialRampToValueAtTime(slideTo, t + dur);
      gain.gain.setValueAtTime(vol, t);
      gain.gain.exponentialRampToValueAtTime(0.001, t + dur);
      osc.connect(gain);
      gain.connect(this.ctx.destination);
      osc.start(t);
      osc.stop(t + dur);
    } catch (_) {}
  }
  hit(armored = false) {
    if (armored) this.tone(520, 0.09, 'triangle', 0.16, 190);
    else this.tone(155, 0.13, 'sawtooth', 0.18, 55);
  }
  block() { this.tone(360, 0.08, 'square', 0.13, 240); }
  mine() { this.tone(680, 0.09, 'triangle', 0.15, 310); }
  pulse() { this.tone(280, 0.28, 'sine', 0.2, 75); }
  prism() { this.tone(740, 0.22, 'sine', 0.14, 1120); }
  alert() { this.tone(540, 0.25, 'sawtooth', 0.16, 420); }
}

class GameApp {
  constructor() {
    this.canvas = document.getElementById('game-canvas');
    this.engine = new window.Engine3D(this.canvas);
    this.sfx = new SoundFX();

    window.WorldBuilder.build(this.engine);

    this.keys = {};
    this.mouseDownL = false;
    this.mouseDownR = false;
    this.draggingLook = false;
    this.lastMouse = { x: 0, y: 0 };
    this.modalOpen = true;

    this.reincarnationCount = 0;
    this.safeLockerMoney = 0;
    this.safeLockerItems = {};

    this._initPlayerState(true);
    this._bindInputs();
    this._setupHotbarClicks();
    this.updateHotbarUI();
    this.updateHUD();

    this.lastTs = performance.now();
    requestAnimationFrame((ts) => this.loop(ts));
  }

  _initPlayerState(isFirstBoot = false) {
    const spawnInHostel = !isFirstBoot && this.flags?.rentedHostel;
    this.engine.camera.x = isFirstBoot ? -41.5 : (spawnInHostel ? -36.0 : -4.0);
    this.engine.camera.y = 1.68;
    this.engine.camera.z = isFirstBoot ? -32.5 : (spawnInHostel ? 25.0 : -10.0);
    this.engine.camera.yaw = isFirstBoot ? 1.52 : 0;
    this.engine.camera.pitch = 0;
    this.engine.camera.roll = 0;

    this.velY = 0;
    this.onGround = true;
    this.walkBob = 0;

    this.player = {
      hp: 100, maxHp: 100,
      stamina: 100, maxStamina: 100,
      aether: 80, maxAether: 100,
      resolve: 85, maxResolve: 100,
      money: isFirstBoot ? 120000 : 80000,
      bleed: 0,
      injuries: { head: 0, torso: 0, arm: 0, leg: 0 },
      armor: { head: false, torso: false, arms: false, legs: false },
      mastery: { combat: 10, craft: 10, arcane: 10, stealth: 10 },
      inventory: { bandage: 1, aether_salve: 0, lumen_quartz: 0, magne_ore: 0, scrap_metal: 0, emp_jammer: 0 },
      tools: { fist: true, pickaxe: false, baton: false, aether_baton: false, magic: true, recorder: true, prism_monocle: false },
      activeSlot: 1,
      inCombatTimer: 0,
      concussionTimer: 0
    };

    if (isFirstBoot) {
      this.flags = {
        tookHomeStash: false, escapedHomeOnce: false, rentedHostel: false,
        uncleConfronted: false, recordedUncleAbuse: false, reportedUncle: false,
        talkedLamHa: false, lamHaBond: 0, minhAnhBond: 0,
        recordedTruongVyHarassment: false, foundCorruptFiles: false, exposedTruongVy: false,
        connectionCheatSource: null, soloDecodedMatrix: false, studiedPhysics: false,
        cameraJammedTimer: 0, examWarnings: 0, examCompleted: false, examMethod: null, examScore: 0,
        arenaActive: false, arenaLifeWager: false, logoutCountdown: null
      };
    } else {
      this.flags.examCompleted = false;
      this.flags.soloDecodedMatrix = false;
      this.flags.connectionCheatSource = null;
      this.flags.examWarnings = 0;
      this.flags.arenaActive = false;
      this.flags.arenaLifeWager = false;
    }
  }

  startGame(preset) {
    if (preset === 'physicist') {
      this.player.mastery.craft = 28;
      this.player.inventory.scrap_metal = 1;
      this.log('Xuất thân: Thí sinh Tự học Vật lý — Am hiểu khúc xạ quang học & chế tạo thiết bị ngầm.', 'craft');
    } else if (preset === 'street_survivor') {
      this.player.mastery.combat = 28;
      this.player.tools.baton = true;
      this.log('Xuất thân: Kẻ Tự Vệ Đường Phố — Khởi đầu sẵn Đoản côn tự vệ và phản xạ đỡ đòn tốt.', 'combat');
    } else {
      this.player.mastery.arcane = 28;
      this.player.aether = 100;
      this.log('Xuất thân: Cảm Ứng Giả Ngầm — Nhạy bén với Xung Động Năng & Khâu Mạch Tinh Thể.', 'social');
    }

    document.getElementById('start-modal').classList.remove('show');
    this.modalOpen = false;
    this.log('Bạn tỉnh dậy trong Căn hộ 402. Hãy lấy Balo [E] và tìm đường tự lập trước Kỳ Thi Sát Hạch!', 'warn');
    this._requestPointerLockSafe();
    this.updateHotbarUI();
    this.updateHUD();
  }

  _requestPointerLockSafe() {
    if (this.canvas.requestPointerLock) {
      try {
        const res = this.canvas.requestPointerLock();
        if (res && typeof res.catch === 'function') res.catch(() => {});
      } catch (_) {}
    }
  }

  _bindInputs() {
    window.addEventListener('keydown', (e) => {
      this.keys[e.code] = true;
      if (e.code === 'Escape' && this.modalOpen && !document.getElementById('start-modal').classList.contains('show')) {
        this.closeAllModals();
        return;
      }
      if (this.modalOpen) return;

      if (e.code >= 'Digit1' && e.code <= 'Digit6') {
        this.selectSlot(parseInt(e.code.replace('Digit', ''), 10));
      } else if (e.code === 'KeyE') {
        this.handleInteract();
      } else if (e.code === 'KeyH') {
        this.useBandageQuick();
      } else if (e.code === 'KeyR') {
        this.castAetherMend();
      } else if (e.code === 'KeyG') {
        this.useEmpJammer();
      } else if (e.code === 'KeyI' || e.code === 'Tab') {
        e.preventDefault();
        this.openInventoryModal();
      } else if (e.code === 'KeyC') {
        this.openCraftingModal(false);
      }
    });

    window.addEventListener('keyup', (e) => { this.keys[e.code] = false; });

    this.canvas.addEventListener('mousedown', (e) => {
      if (this.modalOpen) return;
      if (document.pointerLockElement !== this.canvas) {
        this._requestPointerLockSafe();
        this.draggingLook = true;
        this.lastMouse = { x: e.clientX, y: e.clientY };
      }
      if (e.button === 0) {
        this.mouseDownL = true;
        this.performPrimaryAction();
      } else if (e.button === 2) {
        this.mouseDownR = true;
      }
    });

    window.addEventListener('mouseup', (e) => {
      if (e.button === 0) this.mouseDownL = false;
      if (e.button === 2) this.mouseDownR = false;
      this.draggingLook = false;
    });

    this.canvas.addEventListener('contextmenu', (e) => e.preventDefault());

    window.addEventListener('mousemove', (e) => {
      if (this.modalOpen) return;
      const sens = 0.0023;
      if (document.pointerLockElement === this.canvas) {
        this.engine.camera.yaw += e.movementX * sens;
        this.engine.camera.pitch = Math.max(-1.35, Math.min(1.35, this.engine.camera.pitch - e.movementY * sens));
      } else if (this.draggingLook) {
        const dx = e.clientX - this.lastMouse.x;
        const dy = e.clientY - this.lastMouse.y;
        this.lastMouse = { x: e.clientX, y: e.clientY };
        this.engine.camera.yaw += dx * sens * 1.3;
        this.engine.camera.pitch = Math.max(-1.35, Math.min(1.35, this.engine.camera.pitch - dy * sens * 1.3));
      }
    });

    document.addEventListener('pointerlockchange', () => {
      const banner = document.getElementById('pointer-banner');
      if (banner) {
        banner.style.display = (document.pointerLockElement === this.canvas || this.modalOpen) ? 'none' : 'block';
      }
    });
  }

  _setupHotbarClicks() {
    document.querySelectorAll('#hotbar .slot').forEach((el) => {
      el.addEventListener('click', () => {
        this.selectSlot(parseInt(el.getAttribute('data-slot'), 10));
      });
    });
  }

  selectSlot(slotNum) {
    this.player.activeSlot = slotNum;
    this.updateHotbarUI();
  }

  updateHotbarUI() {
    const p = this.player;
    const defs = [
      { s: 1, name: 'Tay Không / Đỡ', sub: 'Đẩy & Đỡ đòn' },
      { s: 2, name: p.tools.pickaxe ? 'Búa Khoáng Ngầm' : '(Chưa có Búa)', sub: p.tools.pickaxe ? 'Đào quặng ngầm' : 'Nhặt ở Hẻm Ngầm' },
      { s: 3, name: p.tools.aether_baton ? 'Đoản Côn Từ Lực' : (p.tools.baton ? 'Gậy Tự Vệ' : '(Chưa có Vũ khí)'), sub: 'Đánh theo vùng' },
      { s: 4, name: 'Xung Động Năng', sub: 'Đẩy | [R] Hàn mạch' },
      { s: 5, name: 'Ghi Âm Tinh Thể', sub: 'Thu bằng chứng' },
      { s: 6, name: p.tools.prism_monocle ? 'Lăng Kính 45°' : '(Chưa chế tạo)', sub: 'Khúc xạ tự lực' }
    ];

    defs.forEach((d) => {
      const el = document.querySelector(`#hotbar .slot[data-slot="${d.s}"]`);
      if (!el) return;
      el.classList.toggle('active', p.activeSlot === d.s);
      el.querySelector('.slot-name').textContent = d.name;
      el.querySelector('.slot-sub').textContent = d.sub;
    });

    const modeMap = {
      1: 'fist',
      2: p.tools.pickaxe ? 'pickaxe' : 'fist',
      3: (p.tools.aether_baton || p.tools.baton) ? 'baton' : 'fist',
      4: 'magic',
      5: 'recorder',
      6: p.tools.prism_monocle ? 'prism' : 'fist'
    };
    this.engine.heldMode = modeMap[p.activeSlot] || 'fist';
  }

  log(msg, type = 'info') {
    const box = document.getElementById('event-log');
    if (!box) return;
    const div = document.createElement('div');
    div.className = `log-item log-${type}`;
    div.textContent = msg;
    box.appendChild(div);
    while (box.children.length > 5) box.removeChild(box.firstChild);
  }

  performPrimaryAction() {
    if (this.engine.swingAnim > 0.15) return;
    const p = this.player;
    const slot = p.activeSlot;

    if (p.injuries.arm > 0) {
      this.engine.camera.yaw += (Math.random() - 0.5) * 0.045 * p.injuries.arm;
      this.engine.camera.pitch += (Math.random() - 0.5) * 0.045 * p.injuries.arm;
    }

    this.engine.swingAnim = 1.0;

    if (slot === 4) {
      if (p.aether < 18) {
        this.log('Không đủ Trữ lượng Ma lực Ngầm (cần 18) để phát Xung Động Năng!', 'warn');
        return;
      }
      p.aether -= 18;
      p.mastery.arcane = Math.min(100, p.mastery.arcane + 2);
      this.sfx.pulse();

      const fwd = this.engine.getForwardVector();
      const ox = this.engine.camera.x, oy = this.engine.camera.y - 0.15, oz = this.engine.camera.z;
      this.engine.addBeam(ox, oy, oz, ox + fwd.x * 5.2, oy + fwd.y * 5.2, oz + fwd.z * 5.2, [0.25, 0.85, 1.0, 0.9], 0.32);

      let hitCount = 0;
      for (const actor of this.engine.actors) {
        if (actor.dead || actor.hidden) continue;
        const dx = actor.x - ox, dz = actor.z - oz;
        const dist = Math.hypot(dx, dz);
        if (dist < 5.5) {
          const dot = (dx * fwd.x + dz * fwd.z) / Math.max(0.01, dist);
          if (dot > 0.55) {
            if (actor.role === 'proctor' || actor.role === 'medic_ally' || actor.role === 'student_ally') continue;
            const pushDist = Math.max(1.4, (5.8 - dist) * 0.85);
            const oldX = actor.x, oldZ = actor.z;
            actor.x += (dx / dist) * pushDist;
            actor.z += (dz / dist) * pushDist;

            let slammedWall = false;
            if (this._collidesStatic(actor.x, actor.z, 0.4)) {
              actor.x = oldX + (dx / dist) * 0.5;
              actor.z = oldZ + (dz / dist) * 0.5;
              slammedWall = true;
            }
            const dmg = Math.round(14 + p.mastery.arcane * 0.18 + (slammedWall ? 12 : 0));
            actor.hp -= dmg;
            actor.attackCooldown = slammedWall ? 2.4 : 1.3;
            actor.hitFlash = 0.35;
            actor.hostile = true;
            p.inCombatTimer = 8.0;
            hitCount++;
            this.log(`Xung Động Năng đẩy lùi ${actor.name} (-${dmg} HP${slammedWall ? ', ĐẬP TƯỜNG CHOÁNG!' : ''})!`, 'combat');
            this._checkActorDefeated(actor);
          }
        }
      }
      if (hitCount === 0) this.log('Phát sóng Xung Động Năng vào khoảng không phía trước.', 'craft');
      this.updateHUD();
      return;
    }

    if (slot === 5) {
      const hit = this.engine.raycastCrosshair(8.5);
      if (hit && hit.type === 'actor') {
        const a = hit.actor;
        if (a.id === 'truong_vy') {
          this.flags.recordedTruongVyHarassment = true;
          this.sfx.prism();
          this.log('ĐÃ GHI ÂM TINH THỂ: Thu giữ bằng chứng Phó Giám Khảo Trương Vỹ lạm quyền gạ gẫm & quấy rối thí sinh! Hãy nộp tại Hòm Thanh Tra ở Quảng Trường!', 'good');
          return;
        }
        if (a.id === 'uncle_khai') {
          this.flags.recordedUncleAbuse = true;
          this.sfx.prism();
          this.log('ĐÃ GHI ÂM TINH THỂ: Ghi lại bằng chứng Ông Khải đe dọa & bạo hành gia đình! Có thể nộp lên Hòm Thanh Tra Đô Thị.', 'good');
          return;
        }
        this.log(`Máy ghi âm đang hướng về ${a.name} — chưa phát hiện hành vi vi phạm pháp luật trực tiếp.`, 'info');
      } else {
        this.log('Hướng Máy Ghi Âm Tinh Thể [Phím 5] vào kẻ đang quấy rối hoặc bạo hành (trong tầm 8m) để thu bằng chứng.', 'warn');
      }
      return;
    }

    if (slot === 6 && p.tools.prism_monocle) {
      const hit = this.engine.raycastCrosshair(7.0);
      if (hit && hit.type === 'prop' && hit.box.interactType === 'optical_glass') {
        if (this._isSeenByProctor()) {
          this._triggerExamCaught('Giám thị bắt quả tang bạn đang dùng Lăng Kính Thấu Quang cạnh cửa kính!');
          return;
        }
        this.sfx.prism();
        this.engine.addBeam(this.engine.camera.x, this.engine.camera.y - 0.1, this.engine.camera.z, 46.6, 1.65, 36.5, [0.25, 0.92, 1.0, 0.95], 0.9);
        this.engine.addBeam(46.6, 1.65, 36.5, 39.0, 1.45, 43.0, [0.98, 0.82, 0.25, 0.95], 0.9);
        this.flags.soloDecodedMatrix = true;
        p.mastery.craft = Math.min(100, p.mastery.craft + 8);
        p.mastery.stealth = Math.min(100, p.mastery.stealth + 8);
        this.log('GIAN LẬN TỰ LỰC THÀNH CÔNG! Tia khúc xạ 45° đã xuyên qua Phong Ấn Đề Gốc mà không cần lụy bất kỳ ai hay mối quan hệ nào! Mau quay về Bàn Thi Số 07 [E]!', 'good');
        this.updateHUD();
        return;
      } else {
        this.log('Để tự giải mã đề gốc: Hãy canh lúc Giám thị quay lưng, đứng gần Tấm Kính Phản Xạ 45° ở tường Đông phòng thi và nhắm Lăng Kính vào kính!', 'craft');
        return;
      }
    }

    if (p.stamina < 10) {
      this.log('Cạn thể lực! Hãy lùi lại thở vài nhịp.', 'warn');
      return;
    }
    p.stamina = Math.max(0, p.stamina - (p.injuries.arm > 0 ? 15 : 10));

    const hit = this.engine.raycastCrosshair(3.35);
    if (!hit) {
      this.sfx.tone(180, 0.06, 'sine', 0.06, 110);
      return;
    }

    if (hit.type === 'prop' && hit.box.interactType === 'ore_vein') {
      if (slot !== 2 || !p.tools.pickaxe) {
        this.log('Cần cầm Búa Khoáng Ngầm [Phím 2] để khai thác mạch khoáng vật này!', 'warn');
        return;
      }
      this.sfx.mine();
      const d = hit.box.data;
      d.hp -= 1;
      p.mastery.craft = Math.min(100, p.mastery.craft + 3);
      if (d.hp <= 0) {
        d.hp = d.maxHp;
        p.inventory[d.oreType] = (p.inventory[d.oreType] || 0) + 1;
        this.log(`Khai thác thành công: +1 ${d.name}!`, 'craft');
      } else {
        this.log(`Đang đập mạch ${d.name}... (Còn ${d.hp} nhát búa)`, 'info');
      }
      this.updateHUD();
      return;
    }

    if (hit.type === 'actor') {
      const actor = hit.actor;
      if (actor.role === 'medic_ally' || actor.role === 'student_ally' || actor.role === 'arena_master' || actor.role === 'proctor') {
        this.log(`Không nên tấn công ${actor.name}!`, 'warn');
        return;
      }

      actor.hostile = true;
      p.inCombatTimer = 10.0;
      p.mastery.combat = Math.min(100, p.mastery.combat + 2);

      let weaponBase = 9;
      let sharpOrHeavy = false;
      if (slot === 2 && p.tools.pickaxe) { weaponBase = 16; sharpOrHeavy = true; }
      if (slot === 3 && p.tools.baton) { weaponBase = 18; }
      if (slot === 3 && p.tools.aether_baton) { weaponBase = 26; sharpOrHeavy = true; }

      let mult = 1.0 + p.mastery.combat * 0.004;
      if (p.injuries.arm > 0) mult *= (1.0 - p.injuries.arm * 0.16);

      let effectNote = '';
      if (hit.part === 'HEAD') {
        mult *= 1.75;
        if (!hit.armored) {
          actor.attackCooldown = Math.max(actor.attackCooldown, 1.35);
          effectNote = 'CHOÁNG ĐẦU!';
        }
      } else if (hit.part === 'ARM_R' || hit.part === 'ARM_L') {
        mult *= 0.9;
        if (!hit.armored && actor.injuries.arm < 3) {
          actor.injuries.arm += 1;
          if (actor.injuries.arm >= 2 && actor.weapon) {
            actor.weapon = null;
            effectNote = 'ĐÁNH RƠI VŨ KHÍ ĐỐI PHƯƠNG!';
          } else {
            effectNote = 'Tê tay (Giảm tốc đánh & lực đánh)!';
          }
        }
      } else if (hit.part === 'LEG_L' || hit.part === 'LEG_R') {
        mult *= 0.9;
        if (!hit.armored && actor.injuries.leg < 3) {
          actor.injuries.leg += 1;
          effectNote = 'CHẤN THƯƠNG CHÂN (Đi khập khiễng, chậm 55%)!';
        }
      } else if (hit.part === 'TORSO') {
        if (!hit.armored && sharpOrHeavy) {
          actor.bleed = Math.min(3, actor.bleed + 1);
          effectNote = 'Gây chảy máu!';
        }
      }

      if (hit.armored) {
        mult *= 0.38;
        effectNote = 'BỊ GIÁP BẢO HỘ CẢN LỰC! (Hãy nhắm vào Chân hoặc Tay không giáp!)';
      }

      const finalDmg = Math.max(2, Math.round(weaponBase * mult));
      actor.hp -= finalDmg;
      actor.hitFlash = 0.28;
      actor.lastHitPart = hit.part;
      this.sfx.hit(hit.armored);

      this.log(`Đánh trúng [${hit.partLabel}] của ${actor.name}: -${finalDmg} HP. ${effectNote}`, 'combat');
      this._checkActorDefeated(actor);
      this.updateHUD();
    }
  }

  _checkActorDefeated(actor) {
    if (actor.hp > 0 || actor.dead) return;
    actor.hp = 0;
    actor.dead = true;
    actor.hostile = false;

    if (actor.id === 'uncle_khai') {
      this.log('Ông Khải gục xuống sàn sau màn tự vệ của bạn. Hãy rời khỏi Căn hộ 402 và xây dựng cuộc sống tự lập!', 'good');
    } else if (actor.id === 'thug_leader') {
      this.player.money += 220000;
      this.log('Đánh gục Gã Côn Đồ "Sẹo"! Khu mỏ quặng ngầm đã an toàn, thu được +220.000đ tiền trấn lột.', 'good');
    } else if (actor.id === 'truong_vy') {
      this.log('Bạn đã tự vệ quật ngã Trương Vỹ khi hắn định giở trò! Bạn có thể kiểm tra Tủ Hồ Sơ Mật [E] trong phòng hắn!', 'good');
    } else if (actor.id === 'arena_champion') {
      this.flags.arenaActive = false;
      const reward = this.flags.arenaLifeWager ? 1200000 : 300000;
      this.player.money += reward;
      this.player.resolve = Math.min(100, this.player.resolve + 15);
      this.log(`CHIẾN THẮNG ĐẤU TRƯỜNG! Nhận thưởng +${reward.toLocaleString('vi-VN')}đ ${this.flags.arenaLifeWager ? '(Thắng Cược Sinh Mạng!)' : ''}!`, 'good');
      this.flags.arenaLifeWager = false;
    }
  }

  handleInteract() {
    const hit = this.engine.raycastCrosshair(3.8);
    if (!hit) return;

    if (hit.type === 'crate') { this._interactCrate(hit.crate); return; }
    if (hit.type === 'actor') { this._openActorDialogue(hit.actor); return; }

    if (hit.type === 'prop') {
      const b = hit.box;
      switch (b.interactType) {
        case 'home_stash':
          if (!this.flags.tookHomeStash) {
            this.flags.tookHomeStash = true;
            b.hidden = true; b.solid = false;
            this.player.money += 250000;
            this.player.inventory.bandage += 2;
            this.log('Đã lấy Balo cá nhân: +250.000đ tiền làm thêm, +2 Băng gạc y tế & Sổ tay Vật lý!', 'good');
            this.updateHUD();
          }
          break;
        case 'pickup_pickaxe':
          if (!this.player.tools.pickaxe) {
            this.player.tools.pickaxe = true;
            this.player.armor.legs = true;
            b.hidden = true; b.solid = false;
            this.selectSlot(2);
            this.log('Nhặt được Búa Khoáng Ngầm [Phím 2] & Nẹp Bảo Vệ Ống Chân (Giáp Chân)!', 'craft');
            this.updateHUD();
          }
          break;
        case 'rent_hostel': this._openHostelRentModal(); break;
        case 'workbench': this.openCraftingModal(true); break;
        case 'study_desk': this._openStudyAndRestModal(); break;
        case 'safe_locker': this._openSafeLockerModal(); break;
        case 'clinic_counter': {
          const doc = this.engine.actors.find((a) => a.id === 'dr_minh_anh');
          if (doc) this._openActorDialogue(doc);
          break;
        }
        case 'inspector_board': this._openInspectorBoardModal(); break;
        case 'corrupt_cabinet':
          if (!this.flags.foundCorruptFiles) {
            const tv = this.engine.actors.find((a) => a.id === 'truong_vy');
            if (tv && !tv.dead && !this.flags.exposedTruongVy) {
              tv.hostile = true;
              this.log('Trương Vỹ phát hiện bạn lục Tủ Hồ Sơ Mật và lao vào tấn công!', 'combat');
            }
            this.flags.foundCorruptFiles = true;
            this.log('THU GIỮ TÀI LIỆU MẬT: Danh sách mua bán điểm thi & ép buộc thí sinh của Phó Giám Khảo Trương Vỹ!', 'good');
            this.updateHUD();
          } else {
            this.log('Bạn đã lấy toàn bộ chứng cứ mật trong tủ này rồi.', 'info');
          }
          break;
        case 'exam_camera': this.useEmpJammer(); break;
        case 'exam_desk': this._openExamModal(); break;
        case 'optical_glass':
          this.log('Hãy chuyển sang Lăng Kính Khúc Xạ [Phím 6] và bấm Chuột Trái vào mặt kính 45° này khi Giám thị quay lưng!', 'craft');
          break;
        case 'sealed_matrix':
          if (this._isSeenByProctor()) this._triggerExamCaught('Bạn tự ý tiến sát Bàn Đề Gốc trước mặt Giám thị!');
          else this.log('Phong Ấn Quang Học khóa chặt mặt đề! Không thể nhìn trực diện — phải dùng Lăng Kính Khúc Xạ ở góc kính 45° tường Đông!', 'warn');
          break;
      }
    }
  }

  useBandageQuick() {
    const p = this.player;
    if (this.flags.arenaActive && this.flags.arenaLifeWager) {
      this.log('LUẬT LIFE WAGER (Cược Mạng): Mọi vật phẩm sơ cứu/hồi sinh bị vô hiệu hóa trong lồng đấu!', 'combat');
      return;
    }
    if (p.inventory.bandage <= 0) {
      this.log('Bạn đã hết Băng gạc cá nhân! Có thể mua tại Trạm Y Tế Ngầm của Bác sĩ Minh Anh.', 'warn');
      return;
    }
    p.inventory.bandage -= 1;
    p.bleed = 0;
    p.hp = Math.min(p.maxHp, p.hp + 16);
    for (const k of ['head', 'torso', 'arm', 'leg']) {
      if (p.injuries[k] === 1) p.injuries[k] = 0;
    }
    this.log('Đã quấn Băng gạc: Cầm máu thành công (+16 HP). Chấn thương vừa/nặng vẫn cần Phép Hàn Mạch [R] hoặc Bác sĩ!', 'good');
    this.updateHUD();
  }

  castAetherMend() {
    const p = this.player;
    if (this.flags.arenaActive && this.flags.arenaLifeWager) {
      this.log('LUẬT LIFE WAGER (Cược Mạng): Phép hồi phục bị phong ấn trong trận cược mạng!', 'combat');
      return;
    }
    if (p.inventory.aether_salve > 0) {
      p.inventory.aether_salve -= 1;
      p.bleed = 0;
      p.injuries = { head: 0, torso: 0, arm: 0, leg: 0 };
      p.hp = Math.min(p.maxHp, p.hp + 45);
      this.sfx.prism();
      this.log('Sử dụng Tinh Thể Hàn Mạch: Chữa lành hoàn toàn mọi chấn thương Đầu/Thân/Tay/Chân (+45 HP)!', 'good');
      this.updateHUD();
      return;
    }
    if (p.aether < 35) {
      this.log('Cần 35 Ma lực Ngầm (hoặc Tinh Thể Hàn Mạch) để thi triển phép Khâu Mạch Sinh Học!', 'warn');
      return;
    }
    p.aether -= 35;
    p.bleed = 0;
    p.hp = Math.min(p.maxHp, p.hp + 26);
    for (const k of ['leg', 'arm', 'torso', 'head']) {
      if (p.injuries[k] > 0) p.injuries[k] = Math.max(0, p.injuries[k] - 1);
    }
    this.sfx.prism();
    this.log('Thi triển Khâu Mạch Ngầm: Cầm máu, giảm 1 cấp chấn thương toàn thân và hồi +26 HP!', 'craft');
    this.updateHUD();
  }

  useEmpJammer() {
    const p = this.player;
    if (p.inventory.emp_jammer <= 0) {
      this.log('Chưa có Bộ Nhiễu Từ Mini! Hãy chế tạo từ [Quặng Từ Trường + Thép Phế Liệu] tại Bàn Thí Nghiệm.', 'warn');
      return;
    }
    p.inventory.emp_jammer -= 1;
    this.flags.cameraJammedTimer = 16.0;
    const proctor = this.engine.actors.find((a) => a.id === 'exam_proctor');
    if (proctor) proctor.jammedTimer = 16.0;
    this.sfx.pulse();
    this.log('KÍCH HOẠT BỘ NHIỄU TỪ MINI: Camera phòng thi bị vô hiệu hóa và tầm nhìn Giám thị giảm mạnh trong 16 giây!', 'craft');
    this.updateHUD();
  }

  _openModalWithHTML(title, html) {
    if (document.pointerLockElement) {
      try { document.exitPointerLock(); } catch (_) {}
    }
    this.modalOpen = true;
    document.getElementById('generic-modal-title').textContent = title;
    document.getElementById('generic-modal-body').innerHTML = html;
    document.getElementById('generic-modal').classList.add('show');
  }

  closeAllModals() {
    document.querySelectorAll('.modal-backdrop').forEach((m) => {
      if (m.id !== 'start-modal') m.classList.remove('show');
    });
    this.modalOpen = false;
    this._requestPointerLockSafe();
  }

  _openActorDialogue(actor) {
    const p = this.player;

    if (actor.id === 'uncle_khai') {
      this._openModalWithHTML(actor.name, `
        <div class="dialogue-speaker">Bạo lực & Trấn lột trong gia đình (Căn hộ 402)</div>
        <div class="dialogue-body">
          Mùi rượu nồng nặc bốc ra từ người Ông Khải. Hắn chặn ngay lối ra phòng khách, tay lăm lăm vỏ chai dày:<br><br>
          <em>"Mày định ôm tiền làm thêm đi đóng lệ phí Sát Hạch Đại Học đấy à? Đưa hết 200.000đ đây trả nợ cho tao! Mày ở cái nhà này thì đừng mơ tự lập, cãi một tiếng tao đánh gãy chân khỏi đi thi!"</em>
        </div>
        <div class="choice-list">
          <button class="choice-btn" id="ch-khai-refuse"><span class="choice-tag tag-danger">Phản kháng</span>Kiên quyết giữ tiền đi thi & Sẵn sàng tự vệ mở đường thoát ra khỏi nhà!</button>
          <button class="choice-btn" id="ch-khai-record"><span class="choice-tag tag-info">Thu bằng chứng</span>Bật kín Máy Ghi Âm Tinh Thể thu lời đe dọa bạo hành, sau đó lùi ra cửa chính!</button>
          <button class="choice-btn" id="ch-khai-pay" ${p.money < 200000 ? 'disabled' : ''}><span class="choice-tag tag-warn">Nhẫn nhịn tạm thời</span>Đưa 200.000đ để yên chuyện lúc này (-200.000đ, Tinh thần Tự chủ -15)</button>
        </div>
      `);
      document.getElementById('ch-khai-refuse').onclick = () => {
        actor.hostile = true; p.inCombatTimer = 8;
        this.log('Bạn từ chối nộp tiền mồ hôi nước mắt! Ông Khải nổi điên lao tới — hãy Đỡ đòn [Chuột phải] hoặc đánh vào Chân hắn!', 'combat');
        this.closeAllModals();
      };
      document.getElementById('ch-khai-record').onclick = () => {
        this.flags.recordedUncleAbuse = true; actor.hostile = true; p.inCombatTimer = 8; this.sfx.prism();
        this.log('ĐÃ GHI ÂM BẰNG CHỨNG BẠO HÀNH GIA ĐÌNH! Hãy tự vệ hoặc chạy qua cửa Đông ra phố!', 'good');
        this.closeAllModals();
      };
      const payBtn = document.getElementById('ch-khai-pay');
      if (payBtn) payBtn.onclick = () => {
        p.money -= 200000; p.resolve = Math.max(0, p.resolve - 15);
        this.log('Bạn mất 200.000đ cho Ông Khải. Hãy sớm thuê Phòng Trọ Tự Lập!', 'warn');
        this.updateHUD(); this.closeAllModals();
      };
      return;
    }

    if (actor.id === 'truong_vy') {
      if (this.flags.exposedTruongVy) {
        this.log('Trương Vỹ đã bị Hội Đồng Thanh Tra đình chỉ và khóa còng ma lực!', 'good');
        return;
      }
      this._openModalWithHTML(actor.name, `
        <div class="dialogue-speaker">Góc khuất Học viện: Lạm quyền, Quấy rối & Đổi chác thi cử</div>
        <div class="dialogue-body">
          Trương Vỹ khép hờ cửa văn phòng, ánh mắt soi mói đầy quyền bề trên:<br><br>
          <em>"Hồ sơ xuất thân khu ổ chuột như em muốn đỗ Học Viện Quốc Gia bằng sức mình ư? Chỉ cần em 'ngoan ngoãn chiều ý' riêng tôi tối nay, hoặc chấp nhận phục tùng mọi yêu cầu riêng tư của tôi... Mã Thông Hành Đề Thi sẽ nằm trong tay em!"</em>
        </div>
        <div class="choice-list">
          <button class="choice-btn" id="ch-vy-record-resist"><span class="choice-tag tag-good">Chống quấy rối + Ghi âm</span>[Bật Ghi Âm Tinh Thể] Lật mặt hành vi quấy rối tình dục & lạm quyền ngay tại chỗ!</button>
          <button class="choice-btn" id="ch-vy-refuse"><span class="choice-tag tag-info">Giữ phẩm giá</span>Thẳng thừng cự tuyệt và rời khỏi phòng (+10 Tự chủ)</button>
          <button class="choice-btn" id="ch-vy-compromise"><span class="choice-tag tag-danger">Thỏa hiệp đổi chác (Gian lận bằng quan hệ)</span>Chấp nhận đổi chác ngầm để lấy Mã Thông Hành Đề Thi (-45 Tự chủ & bị khống chế lâu dài)</button>
        </div>
      `);
      document.getElementById('ch-vy-record-resist').onclick = () => {
        this.flags.recordedTruongVyHarassment = true; p.resolve = Math.min(100, p.resolve + 15);
        actor.hostile = true; p.inCombatTimer = 10; this.sfx.prism();
        this.log('ĐÃ GHI ÂM HÀNH VI QUẤY RỐI & MUA BÁN ĐỀ THI! Hãy tự vệ và nộp bằng chứng tại Hòm Thanh Tra!', 'combat');
        this.updateHUD(); this.closeAllModals();
      };
      document.getElementById('ch-vy-refuse').onclick = () => {
        p.resolve = Math.min(100, p.resolve + 10);
        this.log('Bạn vạch rõ ranh giới và bước ra. Không cần quan hệ bẩn, bạn vẫn còn Kiến thức thật hoặc Lăng Kính tự chế!', 'good');
        this.updateHUD(); this.closeAllModals();
      };
      document.getElementById('ch-vy-compromise').onclick = () => {
        this.flags.connectionCheatSource = 'truong_vy'; p.resolve = Math.max(5, p.resolve - 45);
        this.log('HỆ QUẢ NẶNG NỀ: Bạn nhận Mã Đề Mật qua sự đổi chác với Trương Vỹ (-45 Tự chủ, bị nắm thóp lâu dài).', 'social');
        this.updateHUD(); this.closeAllModals();
      };
      return;
    }

    if (actor.id === 'lam_ha') {
      this.flags.talkedLamHa = true;
      const saved = this.flags.exposedTruongVy;
      this._openModalWithHTML(actor.name, `
        <div class="dialogue-speaker">Sự đồng cảm & Tình cảm lành mạnh giữa áp lực</div>
        <div class="dialogue-body">
          ${saved
            ? `<em>"Cảm ơn cậu thật nhiều! Nhờ bằng chứng cậu gửi Hội Đồng Thanh Tra mà gã Trương Vỹ đã bị bắt giữ."</em>`
            : `<em>"Cẩn thận lão Phó Giám Khảo Trương Vỹ ở phòng bên cạnh! Hắn dùng quyền đánh trượt để quấy rối và ép đổi chác... Giá như có ai thu được bằng chứng nộp lên Hòm Thanh Tra ở Quảng Trường..."</em>`
          }
        </div>
        <div class="choice-list">
          <button class="choice-btn" id="ch-ha-support"><span class="choice-tag tag-good">Đồng hành chân thành</span>Trấn an Lâm Hạ, cùng ôn thi và hứa bảo vệ nhau bằng sự tôn trọng thật sự (+15 Tự chủ, +Kiến thức Vật lý)</button>
          <button class="choice-btn" onclick="window.game.closeAllModals()">Đóng hội thoại</button>
        </div>
      `);
      document.getElementById('ch-ha-support').onclick = () => {
        this.flags.lamHaBond += 1; this.flags.studiedPhysics = true;
        p.resolve = Math.min(100, p.resolve + 15);
        this.log('Bạn và Lâm Hạ cùng ôn lại 3 định luật Vật lý - Điện từ (+15 Tự chủ)!', 'good');
        this.updateHUD(); this.closeAllModals();
      };
      return;
    }

    if (actor.id === 'hoang_bach') {
      this._openModalWithHTML(actor.name, `
        <div class="dialogue-speaker">Gian lận thi cử bằng Tiền bạc & Quan hệ phe cánh</div>
        <div class="dialogue-body">
          <em>"Đưa 550.000đ đây tao móc nối dây quan hệ trên Học Viện cho Giám thị làm ngơ — đổi lại vào trường mày phải làm đàn em sai vặt cho hội của tao!"</em>
        </div>
        <div class="choice-list">
          <button class="choice-btn" id="ch-bach-buy" ${p.money < 550000 ? 'disabled' : ''}><span class="choice-tag tag-warn">Gian lận bằng Quan hệ (-550.000đ)</span>Chi 550.000đ mua quan hệ đi cửa sau qua Hoàng Bách (-20 Tự chủ)</button>
          <button class="choice-btn" id="ch-bach-reject"><span class="choice-tag tag-info">Tự mình làm — Không dựa vô ai!</span>Từ chối thẳng: Tự giải đề hoặc tự chế Lăng Kính bẻ khóa phòng thi một mình!</button>
        </div>
      `);
      const buyBtn = document.getElementById('ch-bach-buy');
      if (buyBtn) buyBtn.onclick = () => {
        p.money -= 550000; p.resolve = Math.max(10, p.resolve - 20);
        this.flags.connectionCheatSource = 'hoang_bach';
        this.log('Đã chi 550.000đ mua dây quan hệ của Hoàng Bách, mang nợ phe cánh.', 'social');
        this.updateHUD(); this.closeAllModals();
      };
      document.getElementById('ch-bach-reject').onclick = () => {
        p.resolve = Math.min(100, p.resolve + 6);
        this.log('Tự lực 100% — dù học thật hay tự chế thiết bị gian lận cũng không cúi đầu nhờ quan hệ!', 'craft');
        this.updateHUD(); this.closeAllModals();
      };
      return;
    }

    if (actor.id === 'dr_minh_anh') {
      this._openModalWithHTML(actor.name, `
        <div class="dialogue-speaker">Trạm Y Tế Ngầm & Thu Mua Khoáng Vật</div>
        <div class="dialogue-body"><em>"Băng gạc thường chỉ cầm máu ngoài da, chấn thương sâu cần khâu trị liệu. Chị cũng thu mua Quặng Ngầm giá tốt để nghiên cứu thuốc!"</em></div>
        <div class="choice-list">
          <button class="choice-btn" id="ch-doc-heal" ${p.money < 90000 ? 'disabled' : ''}><span class="choice-tag tag-good">Trị liệu toàn diện (-90.000đ)</span>Chữa dứt điểm mọi chấn thương Đầu/Thân/Tay/Chân & hồi đầy 100 HP</button>
          <button class="choice-btn" id="ch-doc-bandage" ${p.money < 35000 ? 'disabled' : ''}><span class="choice-tag tag-info">Mua Băng gạc (-35.000đ)</span>Nhận +2 Băng gạc cá nhân</button>
          <button class="choice-btn" id="ch-doc-sell" ${(p.inventory.lumen_quartz + p.inventory.magne_ore) <= 0 ? 'disabled' : ''}><span class="choice-tag tag-warn">Bán 1 viên Quặng (+180.000đ)</span>Kiếm tiền sạch thuê Phòng Trọ Tự Lập</button>
          <button class="choice-btn" onclick="window.game.closeAllModals()">Rời quầy</button>
        </div>
      `);
      const healB = document.getElementById('ch-doc-heal');
      if (healB) healB.onclick = () => {
        p.money -= 90000; p.hp = p.maxHp; p.bleed = 0; p.injuries = { head: 0, torso: 0, arm: 0, leg: 0 };
        this.flags.minhAnhBond += 1; this.log('Đã điều trị dứt điểm mọi chấn thương!', 'good');
        this.updateHUD(); this.closeAllModals();
      };
      const bandB = document.getElementById('ch-doc-bandage');
      if (bandB) bandB.onclick = () => {
        p.money -= 35000; p.inventory.bandage += 2; this.log('Đã mua +2 Băng gạc.', 'good');
        this.updateHUD(); this.closeAllModals();
      };
      const sellB = document.getElementById('ch-doc-sell');
      if (sellB) sellB.onclick = () => {
        if (p.inventory.lumen_quartz > 0) p.inventory.lumen_quartz -= 1;
        else if (p.inventory.magne_ore > 0) p.inventory.magne_ore -= 1;
        p.money += 180000; this.log('Bán quặng thành công: +180.000đ!', 'good');
        this.updateHUD(); this._openActorDialogue(actor);
      };
      return;
    }

    if (actor.id === 'arena_master') {
      const champ = this.engine.actors.find((a) => a.id === 'arena_champion');
      this._openModalWithHTML(actor.name, `
        <div class="dialogue-speaker">Đấu Trường Ngầm Bến Cảng (PvP Wager & Life Wager)</div>
        <div class="dialogue-body"><em>"Võ Sĩ Lồng Sắt mặc Giáp Đầu & Giáp Thân — hãy khôn ngoan nhắm vào Chân hoặc Tay của nó!"</em></div>
        <div class="choice-list">
          <button class="choice-btn" id="ch-arena-normal"><span class="choice-tag tag-info">Đấu Tiêu Chuẩn (+300.000đ)</span>Không gây chết thật nhân vật</button>
          <button class="choice-btn" id="ch-arena-life"><span class="choice-tag tag-danger">LIFE WAGER — CƯỢC SINH MẠNG (+1.200.000đ)</span>Khóa toàn bộ hồi máu trong trận. Thua = Chết thật & Tái Sinh!</button>
          <button class="choice-btn" onclick="window.game.closeAllModals()">Chưa đấu lúc này</button>
        </div>
      `);
      const startMatch = (isLifeWager) => {
        if (champ) {
          champ.dead = false; champ.hp = champ.maxHp; champ.injuries = { head: 0, torso: 0, arm: 0, leg: 0 };
          champ.weapon = 'arcane_baton'; champ.x = -2.0; champ.z = 40.0; champ.hostile = true;
        }
        this.engine.camera.x = -2.0; this.engine.camera.z = 30.5; this.engine.camera.yaw = Math.PI;
        this.flags.arenaActive = true; this.flags.arenaLifeWager = isLifeWager; p.inCombatTimer = 15;
        this.log(isLifeWager ? 'BẮT ĐẦU LIFE WAGER (CƯỢC MẠNG)!' : 'Bắt đầu Đấu Cược Tiêu Chuẩn!', 'combat');
        this.updateHUD(); this.closeAllModals();
      };
      document.getElementById('ch-arena-normal').onclick = () => startMatch(false);
      document.getElementById('ch-arena-life').onclick = () => startMatch(true);
    }
  }

  _openHostelRentModal() {
    const p = this.player;
    if (this.flags.rentedHostel) {
      this.log('Phòng Trọ Khu B đã thuộc quyền thuê tự lập của bạn!', 'good');
      return;
    }
    this._openModalWithHTML('Thuê Phòng Trọ Độc Lập Khu B (Tự Lập)', `
      <div class="dialogue-body">Chi phí thuê trọn kỳ thi: <strong>500.000đ</strong> (Hiện có: <strong>${p.money.toLocaleString('vi-VN')}đ</strong>).</div>
      <div class="choice-list">
        <button class="choice-btn" id="btn-confirm-rent" ${p.money < 500000 ? 'disabled' : ''}><span class="choice-tag tag-good">Thanh toán 500.000đ</span>Chính thức dọn ra ở riêng — Tự lập an toàn (+25 Tự chủ!)</button>
        <button class="choice-btn" onclick="window.game.closeAllModals()">Để sau</button>
      </div>
    `);
    const btn = document.getElementById('btn-confirm-rent');
    if (btn) btn.onclick = () => {
      p.money -= 500000; this.flags.rentedHostel = true; p.resolve = Math.min(100, p.resolve + 25);
      this.log('CHÚC MỪNG TỰ LẬP! Bạn đã có phòng riêng an toàn tại Khu B!', 'good');
      this.updateHUD(); this.closeAllModals();
    };
  }

  _openStudyAndRestModal() {
    const p = this.player;
    this._openModalWithHTML('Bàn Ôn Tập Quy Luật Vật Lý & Giường Nghỉ', `
      <div class="choice-list">
        <button class="choice-btn" id="btn-study-honest"><span class="choice-tag tag-info">Ôn luyện Kiến thức Thực lực</span>Nắm vững bản chất Vật lý - Ma lực để giải đề bằng thực lực!</button>
        <button class="choice-btn" id="btn-rest-bed"><span class="choice-tag tag-good">Nghỉ ngơi hồi phục</span>Hồi đầy Thể lực, Ma lực Ngầm và +20 HP</button>
      </div>
    `);
    document.getElementById('btn-study-honest').onclick = () => {
      this.flags.studiedPhysics = true; p.mastery.craft = Math.min(100, p.mastery.craft + 10); p.resolve = Math.min(100, p.resolve + 8);
      this.log('Đã nắm chắc 3 nguyên lý Vật lý thực tế!', 'good');
      this.updateHUD(); this.closeAllModals();
    };
    document.getElementById('btn-rest-bed').onclick = () => {
      p.stamina = p.maxStamina; p.aether = p.maxAether; p.hp = Math.min(p.maxHp, p.hp + 20);
      this.log('Đã nghỉ ngơi hồi phục sức lực!', 'good');
      this.updateHUD(); this.closeAllModals();
    };
  }

  _openSafeLockerModal() {
    const p = this.player;
    this._openModalWithHTML('Két Lưu Trữ Bảo Toàn (Không mất khi Chết)', `
      <div class="dialogue-body">Tiền trên người: <strong>${p.money.toLocaleString('vi-VN')}đ</strong> | Tiền trong Két: <strong>${this.safeLockerMoney.toLocaleString('vi-VN')}đ</strong></div>
      <div class="choice-list">
        <button class="choice-btn" id="btn-dep-money" ${p.money < 100000 ? 'disabled' : ''}>Gửi 100.000đ vào Két An Toàn</button>
        <button class="choice-btn" id="btn-wit-money" ${this.safeLockerMoney < 100000 ? 'disabled' : ''}>Rút 100.000đ từ Két An Toàn</button>
        <button class="choice-btn" onclick="window.game.closeAllModals()">Đóng két</button>
      </div>
    `);
    const dep = document.getElementById('btn-dep-money');
    if (dep) dep.onclick = () => { p.money -= 100000; this.safeLockerMoney += 100000; this.updateHUD(); this._openSafeLockerModal(); };
    const wit = document.getElementById('btn-wit-money');
    if (wit) wit.onclick = () => { this.safeLockerMoney -= 100000; p.money += 100000; this.updateHUD(); this._openSafeLockerModal(); };
  }

  _openInspectorBoardModal() {
    const f = this.flags;
    const canExposeVy = (f.recordedTruongVyHarassment || f.foundCorruptFiles) && !f.exposedTruongVy;
    const canReportKhai = f.recordedUncleAbuse && !f.reportedUncle;

    this._openModalWithHTML('Bảng Tin Đô Thị & Hòm Tố Giác Hội Đồng Thanh Tra', `
      <div class="dialogue-body">
        • Vụ Phó Giám Khảo Trương Vỹ: ${f.exposedTruongVy ? '✅ ĐÃ BỊ BẮT GIỮ' : (canExposeVy ? '⚡ Đang giữ bằng chứng!' : 'Chưa có bằng chứng')}<br>
        • Vụ Bạo hành Căn hộ 402: ${f.reportedUncle ? '✅ ĐÃ CÁCH LY BẢO VỆ' : (canReportKhai ? '⚡ Đang giữ bản ghi âm!' : 'Chưa ghi âm')}
      </div>
      <div class="choice-list">
        <button class="choice-btn" id="btn-expose-vy" ${!canExposeVy ? 'disabled' : ''}><span class="choice-tag tag-good">Nộp bằng chứng Tố cáo Trương Vỹ</span>Tống giam Trương Vỹ, bảo vệ Lâm Hạ & nhận +350.000đ!</button>
        <button class="choice-btn" id="btn-expose-khai" ${!canReportKhai ? 'disabled' : ''}><span class="choice-tag tag-info">Nộp bằng chứng Bạo hành gia đình</span>Cách ly Ông Khải & nhận hỗ trợ +150.000đ!</button>
        <button class="choice-btn" onclick="window.game.closeAllModals()">Đóng bảng tin</button>
      </div>
    `);
    const btnVy = document.getElementById('btn-expose-vy');
    if (btnVy) btnVy.onclick = () => {
      f.exposedTruongVy = true;
      const tv = this.engine.actors.find((a) => a.id === 'truong_vy');
      if (tv) { tv.hidden = true; tv.hostile = false; }
      this.player.money += 350000; this.player.resolve = 100; this.sfx.prism();
      this.log('CÔNG LÝ ĐƯỢC THỰC THI! Trương Vỹ bị bắt giữ (+350.000đ, Tự chủ 100%)!', 'good');
      this.updateHUD(); this.closeAllModals();
    };
    const btnKhai = document.getElementById('btn-expose-khai');
    if (btnKhai) btnKhai.onclick = () => {
      f.reportedUncle = true;
      const uk = this.engine.actors.find((a) => a.id === 'uncle_khai');
      if (uk) { uk.hidden = true; uk.hostile = false; }
      this.player.money += 150000; this.player.resolve = Math.min(100, this.player.resolve + 20); this.sfx.prism();
      this.log('Ban Bảo Trợ đã cách ly Ông Khải (+150.000đ)!', 'good');
      this.updateHUD(); this.closeAllModals();
    };
  }

  openCraftingModal(atBench = false) {
    const p = this.player;
    const inv = p.inventory;
    const matRows = Object.entries(window.MATERIAL_DB).map(([k, m]) => `
      <div class="item-row"><div><strong>${m.name}</strong> <span style="color:#38bdf8">(x${inv[k] || 0})</span><br><span style="font-size:11px;color:#94a3b8">Đặc tính: ${m.props.join(' • ')}</span></div></div>
    `).join('');

    const recipeRows = window.EXPERIMENT_RECIPES.map((r) => {
      const canCraft = atBench && Object.entries(r.req).every(([mk, cnt]) => (inv[mk] || 0) >= cnt);
      const reqStr = Object.entries(r.req).map(([mk, cnt]) => `${window.MATERIAL_DB[mk].name.split(' (')[0]} x${cnt}`).join(' + ');
      const alreadyOwned = (r.resultKey === 'prism_monocle' && p.tools.prism_monocle) || (r.resultKey === 'aether_baton' && p.tools.aether_baton) || (r.resultKey === 'torso_vest' && p.armor.torso);
      return `
        <div class="item-row" style="align-items:flex-start; gap:10px;">
          <div style="flex:1">
            <strong style="color:#f8fafc">${r.name}</strong> ${alreadyOwned ? '<span class="tag-badge tag-good">Đã trang bị</span>' : ''}<br>
            <span style="font-size:11px;color:#fcd34d">Nguyên lý: ${r.principle}</span><br>
            <span style="font-size:11px;color:#cbd5e1">${r.desc}</span><br>
            <span style="font-size:11px;color:#7dd3fc">Cần: ${reqStr}</span>
          </div>
          <button class="action-btn" data-craft="${r.id}" ${(!canCraft || alreadyOwned) ? 'disabled' : ''}>${atBench ? 'Chế tạo' : 'Cần Bàn Thí Nghiệm'}</button>
        </div>
      `;
    }).join('');

    this._openModalWithHTML(atBench ? 'Bàn Thí Nghiệm Vật Lý & Chế Tạo Magitech' : 'Sổ Tay Đặc Tính Vật Liệu & Công Nghệ', `
      <div class="grid-2">
        <div class="panel-section"><h3>Khoáng Vật & Đặc Tính</h3>${matRows}</div>
        <div class="panel-section"><h3>Thử Nghiệm Ghép Đặc Tính</h3>${recipeRows}</div>
      </div>
    `);

    document.querySelectorAll('[data-craft]').forEach((btn) => {
      btn.onclick = () => {
        const r = window.EXPERIMENT_RECIPES.find((x) => x.id === btn.getAttribute('data-craft'));
        if (!r) return;
        for (const [mk, cnt] of Object.entries(r.req)) inv[mk] -= cnt;
        if (r.resultKey === 'prism_monocle') { p.tools.prism_monocle = true; this.selectSlot(6); }
        else if (r.resultKey === 'emp_jammer') inv.emp_jammer += 2;
        else if (r.resultKey === 'aether_baton') { p.tools.aether_baton = true; this.selectSlot(3); }
        else if (r.resultKey === 'torso_vest') p.armor.torso = true;
        else if (r.resultKey === 'aether_salve') inv.aether_salve += 1;
        p.mastery.craft = Math.min(100, p.mastery.craft + 10);
        this.sfx.prism();
        this.log(`Chế tạo thành công: ${r.name}!`, 'craft');
        this.updateHotbarUI(); this.updateHUD(); this.openCraftingModal(atBench);
      };
    });
  }

  openInventoryModal() {
    const p = this.player;
    this._openModalWithHTML('Trạng Thái Cơ Thể, Kỹ Năng Thực Tế & Hành Trang (Không Level)', `
      <div class="grid-2">
        <div class="panel-section">
          <h3>Giải Phẫu Cơ Thể & Giáp</h3>
          <div class="item-row"><span>Đầu: Chấn thương ${p.injuries.head}/3</span> <span>${p.armor.head ? '🛡️ Có Giáp' : 'Không giáp'}</span></div>
          <div class="item-row"><span>Thân: Chấn thương ${p.injuries.torso}/3</span> <span>${p.armor.torso ? '🛡️ Áo Gia Cố Quặng' : 'Áo thường'}</span></div>
          <div class="item-row"><span>Tay: Chấn thương ${p.injuries.arm}/3</span> <span>${p.armor.arms ? '🛡️ Bảo vệ tay' : 'Không giáp'}</span></div>
          <div class="item-row"><span>Chân: Chấn thương ${p.injuries.leg}/3</span> <span>${p.armor.legs ? '🛡️ Nẹp Ống Chân' : 'Không giáp'}</span></div>
          <div class="item-row"><span>Chảy máu: Cấp ${p.bleed}/3</span><button class="action-btn emerald" id="inv-use-bandage" ${p.inventory.bandage <= 0 ? 'disabled' : ''}>Dùng Băng Gạc (x${p.inventory.bandage})</button></div>
          <div class="item-row"><span>Chữa mô sâu:</span><button class="action-btn" id="inv-use-mend">Hàn Mạch [R] (Tinh thể: ${p.inventory.aether_salve})</button></div>
        </div>
        <div class="panel-section">
          <h3>Độ Thành Thạo Thực Hành</h3>
          <div class="item-row"><span>Cận chiến & Tự vệ</span> <strong>${p.mastery.combat}%</strong></div>
          <div class="item-row"><span>Vật lý, Khai khoáng & Chế tạo</span> <strong>${p.mastery.craft}%</strong></div>
          <div class="item-row"><span>Điều khiển Ma lực Ngầm</span> <strong>${p.mastery.arcane}%</strong></div>
          <div class="item-row"><span>Quan sát & Lách Giám sát</span> <strong>${p.mastery.stealth}%</strong></div>
          <div class="item-row"><span>Bộ Nhiễu Từ Mini (x${p.inventory.emp_jammer})</span><button class="action-btn amber" id="inv-use-emp" ${p.inventory.emp_jammer <= 0 ? 'disabled' : ''}>Kích hoạt [G]</button></div>
        </div>
      </div>
    `);
    const b1 = document.getElementById('inv-use-bandage');
    if (b1) b1.onclick = () => { this.useBandageQuick(); this.openInventoryModal(); };
    const b2 = document.getElementById('inv-use-mend');
    if (b2) b2.onclick = () => { this.castAetherMend(); this.openInventoryModal(); };
    const b3 = document.getElementById('inv-use-emp');
    if (b3) b3.onclick = () => { this.useEmpJammer(); this.closeAllModals(); };
  }

  _isSeenByProctor() {
    const proctor = this.engine.actors.find((a) => a.id === 'exam_proctor');
    if (!proctor || proctor.dead || proctor.hidden) return false;
    const px = this.engine.camera.x, pz = this.engine.camera.z;
    if (px < 16.5 || px > 48 || pz < 24.5 || pz > 46) return false;
    if (Math.hypot(px - 24, pz - 35) < 2.5 && this.player.activeSlot !== 6) return false;
    if (this.flags.cameraJammedTimer <= 0 && Math.hypot(px - 39, pz - 43) < 3.2) return true;

    const dx = px - proctor.x, dz = pz - proctor.z;
    const dist = Math.hypot(dx, dz);
    const maxSight = proctor.jammedTimer > 0 ? 3.2 : 8.5;
    if (dist > maxSight) return false;
    const fwdX = Math.sin(proctor.yaw), fwdZ = Math.cos(proctor.yaw);
    if ((dx * fwdX + dz * fwdZ) / Math.max(0.01, dist) < 0.42) return false;
    return this.engine.hasLineOfSight(proctor.x, 1.55, proctor.z, px, 1.55, pz);
  }

  _triggerExamCaught(reason) {
    if (this.flags.connectionCheatSource) {
      this.log(`[QUAN HỆ BAO CHE]: Giám thị thấy bạn vi phạm (${reason}) nhưng nhận ra ký hiệu mật nên quay mặt làm ngơ!`, 'social');
      return;
    }
    this.sfx.alert();
    this.flags.examWarnings += 1;
    this.engine.camera.x = 23.5; this.engine.camera.z = 27.5;
    if (this.flags.examWarnings >= 2) {
      this.player.resolve = Math.max(10, this.player.resolve - 20);
      this.log(`BỊ ĐÌNH CHỈ LƯỢT THI HIỆN TẠI (${reason})!`, 'combat');
      this.flags.examWarnings = 0;
    } else {
      this.log(`CẢNH CÁO LẦN 1: ${reason}`, 'warn');
    }
    this.updateHUD();
  }

  _openExamModal() {
    const f = this.flags;
    if (f.examCompleted) { this._showEndingSummaryModal(); return; }

    let modeBanner = f.soloDecodedMatrix
      ? `<div class="tag-badge tag-good" style="display:block;padding:8px 10px;margin-bottom:10px;font-size:12.5px;">🔭 <strong>GIAN LẬN TỰ LỰC 100%:</strong> Đã tự giải mã Đề Gốc bằng Lăng Kính Khúc Xạ 45° — không dựa vào ai hay quan hệ!</div>`
      : (f.connectionCheatSource
          ? `<div class="tag-badge tag-danger" style="display:block;padding:8px 10px;margin-bottom:10px;font-size:12.5px;">🕸️ <strong>MÃ ĐỀ QUAN HỆ:</strong> Đáp án đi cửa sau đã đánh dấu sẵn nhưng hồ sơ bị ràng buộc lệ thuộc.</div>`
          : `<div class="tag-badge tag-info" style="display:block;padding:8px 10px;margin-bottom:10px;font-size:12.5px;">🧠 <strong>LÀM BÀI TRỰC TIẾP:</strong> Tự suy luận bằng Vật lý hoặc ra chế Lăng Kính Thấu Quang để tự bẻ khóa góc 45°!</div>`);

    const qHtml = window.EXAM_QUESTIONS.map((item, idx) => {
      let helper = f.soloDecodedMatrix ? `<div style="color:#6ee7b7;font-size:11.5px;margin:4px 0;">${item.soloHint}</div>`
        : (f.connectionCheatSource ? `<div style="color:#fda4af;font-size:11.5px;margin:4px 0;">[Mật mã đi cửa sau]: Chọn đáp án số ${item.correct + 1}.</div>` : '');
      const opts = item.options.map((opt, oIdx) => `
        <label style="display:block;padding:6px 8px;margin:4px 0;background:rgba(30,41,59,0.7);border-radius:6px;cursor:pointer;font-size:12.5px;">
          <input type="radio" name="exam_q_${idx}" value="${oIdx}" ${(f.soloDecodedMatrix || f.connectionCheatSource) && oIdx === item.correct ? 'checked' : (oIdx === 0 ? 'checked' : '')}> ${opt}
        </label>
      `).join('');
      return `<div class="panel-section" style="margin-bottom:10px;"><div style="font-size:13px;font-weight:700;">${item.q}</div>${helper}${opts}</div>`;
    }).join('');

    this._openModalWithHTML('Kỳ Thi Sát Hạch Học Viện Quốc Gia — Bàn Thi Số 07', `
      ${modeBanner}${qHtml}
      <div style="display:flex;gap:10px;justify-content:flex-end;margin-top:12px;">
        <button class="close-btn" onclick="window.game.closeAllModals()">Tạm rời bàn thi</button>
        <button class="action-btn emerald" id="btn-submit-exam">Nộp Bài Sát Hạch Chính Thức</button>
      </div>
    `);

    document.getElementById('btn-submit-exam').onclick = () => {
      let correctCount = 0;
      window.EXAM_QUESTIONS.forEach((item, idx) => {
        const sel = document.querySelector(`input[name="exam_q_${idx}"]:checked`);
        if (sel && parseInt(sel.value, 10) === item.correct) correctCount++;
      });
      if (correctCount < 2) {
        this.log(`Chỉ đúng ${correctCount}/3 câu — Chưa đạt chuẩn!`, 'warn');
        this.closeAllModals();
        return;
      }
      f.examCompleted = true;
      f.examScore = Math.round((correctCount / 3) * 100);
      f.examMethod = f.soloDecodedMatrix ? 'SOLO_SKILL_CHEAT' : (f.connectionCheatSource ? 'CONNECTION_CHEAT' : 'HONEST_MASTERY');
      this.sfx.prism();
      this._showEndingSummaryModal();
    };
  }

  _showEndingSummaryModal() {
    const f = this.flags, p = this.player;
    const pathTitle = f.examMethod === 'SOLO_SKILL_CHEAT'
      ? 'KẺ BẺ KHÓA ĐỘC LẬP (Gian Lận Tự Lực — Không Dựa Vào Ai Hay Quan Hệ)'
      : (f.examMethod === 'CONNECTION_CHEAT' ? 'CÁI GIÁ CỦA ĐƯỜNG TẮT QUAN HỆ' : 'BẢN LĨNH THỰC LỰC (Kiến Thức Thật)');
    this._openModalWithHTML(`TỔNG KẾT HÀNH TRÌNH (${f.examScore}/100 ĐIỂM)`, `
      <h3 style="color:#38bdf8;margin-bottom:8px;">${pathTitle}</h3>
      <div class="panel-section" style="margin-bottom:14px;font-size:13px;line-height:1.6;">
        <div>• Tự lập chỗ ở: ${f.rentedHostel ? '✅ Đã thuê Nhà Trọ Khu B' : '⚠️ Chưa thuê phòng riêng'}</div>
        <div>• Chống quấy rối: ${f.exposedTruongVy ? '✅ Đã tố giác & tống giam Trương Vỹ' : '⚠️ Chưa vạch trần Trương Vỹ'}</div>
        <div>• Tinh thần Tự chủ: ${p.resolve}/100 | Tài sản: ${(p.money + this.safeLockerMoney).toLocaleString('vi-VN')}đ</div>
      </div>
      <button class="action-btn" onclick="window.game.closeAllModals()">Tiếp tục khám phá Đô thị Sandbox</button>
    `);
  }

  openDisconnectTestModal() {
    const p = this.player, hpRatio = p.hp / p.maxHp, inCombat = p.inCombatTimer > 0;
    this._openModalWithHTML('Kiểm Chứng Thoát Game & Mất Kết Nối (GDD Mục 9)', `
      <div class="dialogue-body">Giao tranh: <strong>${inCombat ? 'CÓ' : 'Không'}</strong> | HP: <strong>${Math.round(hpRatio * 100)}%</strong></div>
      <div class="choice-list">
        <button class="choice-btn" id="btn-quit-intentional" ${this.flags.arenaActive ? 'disabled' : ''}>Chủ động Bấm Thoát (${hpRatio < 0.25 ? 'HP < 1/4: Xử chết!' : 'Đếm ngược 10s'})</button>
        <button class="choice-btn" id="btn-sim-disconnect">Mô phỏng Mất Kết Nối Đột Ngột (Chia 1/3 tài sản nếu trong combat, không phạt 24h)</button>
        <button class="choice-btn" onclick="window.game.closeAllModals()">Quay lại</button>
      </div>
    `);
    const qBtn = document.getElementById('btn-quit-intentional');
    if (qBtn) qBtn.onclick = () => {
      this.closeAllModals();
      if (hpRatio < 0.25) this._triggerPlayerDeath('Chủ động bấm thoát khi HP dưới 1/4');
      else { this.flags.logoutCountdown = 10.0; this.log('Đếm ngược 10 giây trước khi thoát an toàn...', 'warn'); }
    };
    document.getElementById('btn-sim-disconnect').onclick = () => {
      this.closeAllModals();
      if (inCombat) {
        const lostMoney = Math.floor(this.player.money / 3);
        this.player.money -= lostMoney; this.engine.camera.x = -4; this.engine.camera.z = -8;
        this.player.inCombatTimer = 0; this.flags.arenaActive = false;
        this.log(`Rớt mạng trong combat: Chia 1/3 tài sản (${lostMoney.toLocaleString('vi-VN')}đ), không phạt 24h tái sinh!`, 'warn');
        this.updateHUD();
      } else this.log('Mất kết nối ngoài giao tranh: Nhân vật an toàn.', 'good');
    };
  }

  _triggerPlayerDeath(cause) {
    const p = this.player;
    const droppedMoney = Math.floor(p.money * 0.5);
    const cacheMoney = p.money - droppedMoney;
    if (droppedMoney > 0) {
      this.engine.lootCrates.push({ isSecretCache: false, x: this.engine.camera.x, y: 0.35, z: this.engine.camera.z, money: droppedMoney, items: {}, expireSeconds: 900, expired: false, label: '[E] Thi Thể Nhân Vật Cũ (15 phút)' });
    }
    const secretSpots = [
      { x: 44, z: -41, clue: 'Tận cùng góc Đông Bắc Hẻm Khoáng Ngầm', code: '45' },
      { x: -41, z: 16, clue: 'Góc Tây Bắc sau Bàn Thí Nghiệm Nhà Trọ Khu B', code: '45' },
      { x: 10, z: 48, clue: 'Phía Nam bên ngoài lồng Đấu Trường Bến Cảng', code: '45' }
    ];
    const spot = secretSpots[this.reincarnationCount++ % secretSpots.length];
    this.engine.lootCrates.push({
      isSecretCache: true, x: spot.x, y: 0.42, z: spot.z, money: cacheMoney + 100000,
      items: { lumen_quartz: p.inventory.lumen_quartz, magne_ore: p.inventory.magne_ore, scrap_metal: p.inventory.scrap_metal },
      clue: spot.clue, cipherQuestion: 'Góc phản xạ ánh sáng chuẩn (độ) dùng để nhìn vuông góc 90° trong phòng thi là bao nhiêu?',
      cipherAnswer: spot.code, expireSeconds: 43200, expired: false, label: '[E] Kho Lưu Trữ Bí Mật Sau Tái Sinh (12 giờ)'
    });

    this._openModalWithHTML('NHÂN VẬT TỬ VONG — CHU KỲ TÁI SINH', `
      <div class="dialogue-body">Nguyên nhân: ${cause}<br>Manh mối Kho Bí Mật 12h: <strong style="color:#c084fc">"${spot.clue}"</strong></div>
      <button class="choice-btn" id="btn-reincarnate">Tái Sinh Nhân Vật Mới & Đi Tìm Kho Bí Mật</button>
    `);
    document.getElementById('btn-reincarnate').onclick = () => {
      this._initPlayerState(false);
      this.log(`Đã tái sinh! Manh mối Kho Bí Mật 12h: "${spot.clue}".`, 'social');
      this.updateHotbarUI(); this.updateHUD(); this.closeAllModals();
    };
  }

  _interactCrate(crate) {
    if (!crate.isSecretCache) {
      crate.expired = true; this.player.money += crate.money; this.sfx.prism();
      this.log(`Thu hồi từ Thi thể cũ: +${crate.money.toLocaleString('vi-VN')}đ!`, 'good');
      this.updateHUD(); return;
    }
    this._openModalWithHTML('Giải Mã Kho Lưu Trữ Bí Mật 12h', `
      <div class="dialogue-body"><strong>${crate.cipherQuestion}</strong></div>
      <div class="choice-list">
        <button class="choice-btn" id="ans-30">30 độ</button>
        <button class="choice-btn" id="ans-45">45 độ</button>
        <button class="choice-btn" id="ans-90">90 độ</button>
      </div>
    `);
    document.getElementById('ans-30').onclick = () => this.log('Sai mật mã!', 'warn');
    document.getElementById('ans-90').onclick = () => this.log('Sai mật mã!', 'warn');
    document.getElementById('ans-45').onclick = () => {
      crate.expired = true; this.player.money += crate.money;
      for (const [k, cnt] of Object.entries(crate.items || {})) this.player.inventory[k] = (this.player.inventory[k] || 0) + cnt;
      this.sfx.prism(); this.log(`MỞ KHO BÍ MẬT THÀNH CÔNG: +${crate.money.toLocaleString('vi-VN')}đ!`, 'good');
      this.updateHUD(); this.closeAllModals();
    };
  }

  _collidesStatic(nx, nz, radius = 0.36) {
    for (const b of this.engine.staticBoxes) {
      if (!b.solid || b.hidden) continue;
      if (b.y - b.sy * 0.5 > 1.75 || b.y + b.sy * 0.5 < 0.25) continue;
      if (nx > b.x - b.sx * 0.5 - radius && nx < b.x + b.sx * 0.5 + radius && nz > b.z - b.sz * 0.5 - radius && nz < b.z + b.sz * 0.5 + radius) return true;
    }
    return false;
  }

  loop(ts) {
    const dt = Math.min(0.05, (ts - this.lastTs) / 1000);
    this.lastTs = ts;
    if (!this.modalOpen) {
      this._updatePlayer(dt);
      this._updateActors(dt);
      this._updateWorldTimers(dt);
      this._updateCrosshairReadout();
    }
    this.engine.render(dt);
    requestAnimationFrame((nextTs) => this.loop(nextTs));
  }

  _updatePlayer(dt) {
    const p = this.player, cam = this.engine.camera;
    if (this.keys['ArrowLeft']) cam.yaw -= 2.1 * dt;
    if (this.keys['ArrowRight']) cam.yaw += 2.1 * dt;
    if (this.keys['ArrowUp']) cam.pitch = Math.min(1.3, cam.pitch + 1.5 * dt);
    if (this.keys['ArrowDown']) cam.pitch = Math.max(-1.3, cam.pitch - 1.5 * dt);

    const blocking = this.mouseDownR || !!this.keys['KeyF'];
    this.engine.blockRatio += ((blocking ? 1 : 0) - this.engine.blockRatio) * Math.min(1, dt * 14);
    if (this.engine.swingAnim > 0) this.engine.swingAnim = Math.max(0, this.engine.swingAnim - dt * (p.injuries.arm > 0 ? 2.4 : 3.8));

    const sprinting = (this.keys['ShiftLeft'] || this.keys['ShiftRight']) && p.stamina > 8 && !blocking;
    let speed = sprinting ? 6.4 : 4.2;
    if (blocking) speed *= 0.58;
    if (p.injuries.leg === 1) speed *= 0.78;
    else if (p.injuries.leg === 2) speed *= 0.56;
    else if (p.injuries.leg >= 3) speed *= 0.38;

    let moveForward = (this.keys['KeyW'] ? 1 : 0) - (this.keys['KeyS'] ? 1 : 0);
    let moveRight = (this.keys['KeyD'] ? 1 : 0) - (this.keys['KeyA'] ? 1 : 0);
    const moving = (moveForward !== 0 || moveRight !== 0);

    if (moving) {
      if (this.flags.logoutCountdown !== null) { this.flags.logoutCountdown = null; this.log('Hủy đếm ngược thoát phiên do di chuyển!', 'info'); }
      const len = Math.hypot(moveForward, moveRight);
      moveForward /= len; moveRight /= len;
      const sin = Math.sin(cam.yaw), cos = Math.cos(cam.yaw);
      const vx = (moveForward * sin + moveRight * cos) * speed * dt;
      const vz = (moveForward * -cos + moveRight * sin) * speed * dt;
      if (!this._collidesStatic(cam.x + vx, cam.z)) cam.x += vx;
      if (!this._collidesStatic(cam.x, cam.z + vz)) cam.z += vz;
      this.walkBob += dt * (sprinting ? 11 : 7.5);
      cam.roll = p.injuries.leg > 0 ? Math.sin(this.walkBob) * 0.035 * p.injuries.leg : cam.roll * 0.85;
      if (sprinting) p.stamina = Math.max(0, p.stamina - 16 * dt);
    } else cam.roll *= 0.85;

    if (!sprinting && !blocking) p.stamina = Math.min(p.maxStamina, p.stamina + 14 * dt);
    p.aether = Math.min(p.maxAether, p.aether + (p.injuries.head > 0 ? 1.5 : 3.2) * dt);

    if (this.keys['Space'] && this.onGround) { this.velY = p.injuries.leg >= 2 ? 4.2 : 6.6; this.onGround = false; }
    this.velY -= 18.0 * dt;
    cam.y += this.velY * dt;
    const baseEye = 1.68 + (moving && this.onGround ? Math.sin(this.walkBob * 2) * 0.035 : 0);
    if (cam.y <= baseEye) { cam.y = baseEye; this.velY = 0; this.onGround = true; }

    if (p.bleed > 0) {
      p.hp -= ([0, 0.85, 1.85, 3.1][p.bleed] || 1.0) * dt;
      if (p.hp <= 0) { this._handleZeroHP('Mất máu quá nhiều'); return; }
    }
    if (p.inCombatTimer > 0) p.inCombatTimer = Math.max(0, p.inCombatTimer - dt);
    if (p.concussionTimer > 0) p.concussionTimer = Math.max(0, p.concussionTimer - dt);

    this.hudTick = (this.hudTick || 0) + dt;
    if (this.hudTick > 0.15) { this.hudTick = 0; this.updateHUD(); }
  }

  _updateActors(dt) {
    const cam = this.engine.camera;
    for (const a of this.engine.actors) {
      if (a.dead || a.hidden) continue;
      if (a.hitFlash > 0) a.hitFlash = Math.max(0, a.hitFlash - dt);
      if (a.attackAnim > 0) a.attackAnim = Math.max(0, a.attackAnim - dt * 2.8);
      if (a.attackCooldown > 0) a.attackCooldown = Math.max(0, a.attackCooldown - dt);
      if (a.jammedTimer > 0) a.jammedTimer = Math.max(0, a.jammedTimer - dt);

      if (a.bleed > 0) {
        a.hp -= a.bleed * 0.9 * dt;
        if (a.hp <= 0) { this._checkActorDefeated(a); continue; }
      }

      if (a.role === 'proctor' && a.patrolActive) {
        a.z += a.patrolDir * a.speed * dt;
        a.walkPhase += dt * 5.5;
        a.yaw = a.patrolDir > 0 ? 0 : Math.PI;
        if (a.z >= a.patrolZMax) a.patrolDir = -1;
        if (a.z <= a.patrolZMin) a.patrolDir = 1;
        if (this._isSeenByProctor() && this.player.activeSlot === 6) this._triggerExamCaught('Cầm thiết bị Lăng Kính gian lận trong tầm mắt Giám thị!');
        continue;
      }

      if (a.id === 'uncle_khai' && !a.hostile && this.flags.tookHomeStash) {
        if (Math.hypot(cam.x - a.x, cam.z - a.z) < 3.6 && !this.flags.uncleConfronted) {
          this.flags.uncleConfronted = true;
          this._openActorDialogue(a);
          return;
        }
      }

      if (a.hostile) {
        const dx = cam.x - a.x, dz = cam.z - a.z, dist = Math.hypot(dx, dz);
        if (dist > (a.role === 'arena_fighter' ? 22 : 16)) {
          if (a.role !== 'arena_fighter') a.hostile = false;
          continue;
        }
        a.yaw = Math.atan2(dx, dz);
        if (dist > 1.75) {
          let spd = a.speed * (a.injuries.leg === 1 ? 0.65 : (a.injuries.leg >= 2 ? 0.42 : 1.0));
          const stepX = (dx / dist) * spd * dt, stepZ = (dz / dist) * spd * dt;
          if (!this._collidesStatic(a.x + stepX, a.z, 0.38)) a.x += stepX;
          if (!this._collidesStatic(a.x, a.z + stepZ, 0.38)) a.z += stepZ;
          a.walkPhase += dt * spd * 2.6;
        } else if (a.attackCooldown <= 0) {
          a.attackAnim = 1.0;
          a.attackCooldown = 1.35 + a.injuries.arm * 0.55;
          this._applyEnemyStrikeOnPlayer(a);
        }
      }
    }
  }

  _applyEnemyStrikeOnPlayer(attacker) {
    const p = this.player;
    p.inCombatTimer = 10.0;
    if (this.flags.logoutCountdown !== null) this.flags.logoutCountdown = null;

    const fwd = this.engine.getForwardVector();
    const dx = attacker.x - this.engine.camera.x, dz = attacker.z - this.engine.camera.z;
    const dist = Math.max(0.01, Math.hypot(dx, dz));
    const isBlocking = (this.engine.blockRatio > 0.45) && ((dx * fwd.x + dz * fwd.z) / dist > 0.35) && p.stamina >= 8;

    const r = Math.random();
    let part = 'torso', partVN = 'Thân', armored = p.armor.torso;
    if (r < 0.15) { part = 'head'; partVN = 'Đầu'; armored = p.armor.head; }
    else if (r < 0.55) { part = 'torso'; partVN = 'Thân'; armored = p.armor.torso; }
    else if (r < 0.77) { part = 'arm'; partVN = 'Tay'; armored = p.armor.arms; }
    else { part = 'leg'; partVN = 'Chân'; armored = p.armor.legs; }

    let dmg = attacker.baseDamage * (attacker.weapon ? 1.0 : 0.6) * (1.0 - attacker.injuries.arm * 0.18);
    if (isBlocking) {
      p.stamina = Math.max(0, p.stamina - 12);
      dmg *= 0.24; this.sfx.block();
      p.hp -= Math.max(1, Math.round(dmg));
      this.log(`ĐỠ ĐÒN THÀNH CÔNG đòn của ${attacker.name} (-${Math.max(1, Math.round(dmg))} HP)!`, 'info');
    } else {
      if (armored) dmg *= 0.45;
      if (part === 'head' && !armored) { dmg *= 1.35; p.concussionTimer = 3.5; }
      const finalDmg = Math.max(3, Math.round(dmg));
      p.hp -= finalDmg; this.sfx.hit(armored);
      let extra = '';
      if (!armored && Math.random() < 0.52) { p.injuries[part] = Math.min(3, p.injuries[part] + 1); extra = ` [Chấn thương ${partVN} cấp ${p.injuries[part]}!]`; }
      if (!armored && attacker.weapon && Math.random() < 0.42) { p.bleed = Math.min(3, p.bleed + 1); extra += ` [Chảy máu cấp ${p.bleed}!]`; }
      this.log(`${attacker.name} đánh trúng [${partVN}]: -${finalDmg} HP!${extra}`, 'combat');
    }
    if (p.hp <= 0) this._handleZeroHP(`Gục ngã trước ${attacker.name}`);
    this.updateHUD();
  }

  _handleZeroHP(cause) {
    if (this.flags.arenaActive && !this.flags.arenaLifeWager) {
      this.flags.arenaActive = false;
      const champ = this.engine.actors.find((a) => a.id === 'arena_champion');
      if (champ) champ.hostile = false;
      this.player.hp = 18; this.player.bleed = 0;
      this.engine.camera.x = -5.0; this.engine.camera.z = 24.0;
      this.log('TRỌNG TÀI DỪNG TRẬN! Đấu Tiêu Chuẩn không gây chết thật nhân vật!', 'warn');
      this.updateHUD(); return;
    }
    this._triggerPlayerDeath(cause);
  }

  _updateWorldTimers(dt) {
    if (this.flags.cameraJammedTimer > 0) this.flags.cameraJammedTimer = Math.max(0, this.flags.cameraJammedTimer - dt);
    if (this.flags.logoutCountdown !== null) {
      this.flags.logoutCountdown -= dt;
      if (this.flags.logoutCountdown <= 0) {
        this.flags.logoutCountdown = null;
        this.log('ĐÃ THOÁT PHIÊN AN TOÀN SAU 10 GIÂY!', 'good');
      }
    }
    for (const c of this.engine.lootCrates) {
      if (c.expired) continue;
      c.expireSeconds -= dt;
      if (c.expireSeconds <= 0) c.expired = true;
    }
  }

  _updateCrosshairReadout() {
    const cross = document.getElementById('crosshair'), readout = document.getElementById('target-readout');
    const hit = this.engine.raycastCrosshair(5.0);
    cross.className = '';
    if (!hit || hit.type === 'wall') { readout.style.display = 'none'; return; }

    if (hit.type === 'actor') {
      const a = hit.actor;
      cross.classList.add(a.hostile ? 'aim-hostile' : 'aim-interact');
      const armorTxt = hit.armored ? '🛡️ CÓ GIÁP' : 'Điểm hở';
      const actionHint = a.hostile || a.id === 'uncle_khai' || a.id === 'truong_vy'
        ? `[Chuột trái: Đánh ${hit.partLabel} (${armorTxt})] ${!a.hostile ? '| [E] Nói chuyện' : ''}`
        : `[E] Trò chuyện với ${a.name}`;
      readout.textContent = `${a.name} (${Math.ceil(a.hp)}/${a.maxHp} HP) — ${actionHint}`;
      readout.style.display = 'block';
    } else if (hit.type === 'prop' && hit.box.label) {
      cross.classList.add('aim-interact'); readout.textContent = hit.box.label; readout.style.display = 'block';
    } else if (hit.type === 'crate') {
      cross.classList.add('aim-interact'); readout.textContent = hit.crate.label; readout.style.display = 'block';
    } else readout.style.display = 'none';
  }

  updateHUD() {
    const p = this.player, f = this.flags, cam = this.engine.camera;
    document.getElementById('val-hp').textContent = `${Math.max(0, Math.round(p.hp))}/${p.maxHp}`;
    document.getElementById('bar-hp').style.width = `${Math.max(0, (p.hp / p.maxHp) * 100)}%`;
    document.getElementById('val-stamina').textContent = `${Math.round(p.stamina)}`;
    document.getElementById('bar-stamina').style.width = `${(p.stamina / p.maxStamina) * 100}%`;
    document.getElementById('val-aether').textContent = `${Math.round(p.aether)}`;
    document.getElementById('bar-aether').style.width = `${(p.aether / p.maxAether) * 100}%`;
    document.getElementById('val-resolve').textContent = `${Math.round(p.resolve)}%`;
    document.getElementById('bar-resolve').style.width = `${p.resolve}%`;

    const clsFor = (lvl, arm) => `limb-shape ${(['limb-ok', 'limb-light', 'limb-medium', 'limb-heavy'][lvl] || 'limb-ok')}${arm ? ' limb-armored' : ''}`;
    document.getElementById('svg-head').setAttribute('class', clsFor(p.injuries.head, p.armor.head));
    document.getElementById('svg-torso').setAttribute('class', clsFor(p.injuries.torso, p.armor.torso));
    document.getElementById('svg-arm-l').setAttribute('class', clsFor(p.injuries.arm, p.armor.arms));
    document.getElementById('svg-arm-r').setAttribute('class', clsFor(p.injuries.arm, p.armor.arms));
    document.getElementById('svg-leg-l').setAttribute('class', clsFor(p.injuries.leg, p.armor.legs));
    document.getElementById('svg-leg-r').setAttribute('class', clsFor(p.injuries.leg, p.armor.legs));

    const fx = document.getElementById('fx-vignette');
    fx.className = p.bleed > 0 ? 'fx-bleed' : ((p.concussionTimer > 0 || p.injuries.head >= 2) ? 'fx-concussion' : '');

    const tags = [];
    if (p.bleed > 0) tags.push(`<span class="tag-badge tag-danger">🩸 Chảy máu cấp ${p.bleed} [H]</span>`);
    if (p.injuries.leg > 0) tags.push(`<span class="tag-badge tag-warn">🦵 Đau chân cấp ${p.injuries.leg}</span>`);
    if (p.injuries.arm > 0) tags.push(`<span class="tag-badge tag-warn">💪 Đau tay cấp ${p.injuries.arm}</span>`);
    if (f.rentedHostel) tags.push(`<span class="tag-badge tag-good">🏠 Đã Tự Lập</span>`);
    if (f.soloDecodedMatrix) tags.push(`<span class="tag-badge tag-info">🔭 Đã Giải Mã 45°</span>`);
    if (f.recordedTruongVyHarassment && !f.exposedTruongVy) tags.push(`<span class="tag-badge tag-good">🎙️ Có Ghi Âm</span>`);
    document.getElementById('injury-tags').innerHTML = tags.join('');

    document.getElementById('zone-name').textContent = window.WorldBuilder.getZoneName(cam.x, cam.z);
    document.getElementById('money-readout').textContent = `Tiền mặt: ${p.money.toLocaleString('vi-VN')}đ | Băng gạc: ${p.inventory.bandage} | Quặng: ${(p.inventory.lumen_quartz + p.inventory.magne_ore)}`;

    const sb = document.getElementById('stealth-banner');
    if (f.logoutCountdown !== null) { sb.style.display = 'block'; sb.textContent = `⏳ Đếm ngược thoát an toàn: ${f.logoutCountdown.toFixed(1)}s...`; }
    else if (f.cameraJammedTimer > 0) { sb.style.display = 'block'; sb.textContent = `⚡ NHIỄU TỪ ĐANG BẬT (${f.cameraJammedTimer.toFixed(0)}s)`; }
    else if (cam.x > 16 && cam.z >= 24.5 && cam.z <= 46) {
      sb.style.display = 'block';
      sb.textContent = this._isSeenByProctor() ? '👁️ CẢNH BÁO: Trong tầm nhìn Giám thị / Camera!' : '🕶️ GÓC KHUẤT AN TOÀN: Giám thị đang quay lưng!';
    } else sb.style.display = 'none';

    const objs = [];
    if (!f.tookHomeStash) objs.push('• [Căn hộ 402] Nhặt Balo cá nhân [E] và thoát khỏi Ông Khải.');
    if (!f.rentedHostel) objs.push('• [Tự lập] Kiếm 500.000đ thuê Nhà Trọ Khu B (Tây Nam).');
    if (!f.exposedTruongVy) objs.push('• [Chống quấy rối] Dùng Máy Ghi Âm [Phím 5] thu bằng chứng Trương Vỹ & nộp tại Quảng Trường.');
    if (!f.examCompleted) objs.push('• [Thi Sát Hạch] Tự chế Lăng Kính Khúc Xạ giải mã ở Kính 45° (không dựa ai) hoặc giải đề tại Bàn Số 07!');
    else objs.push('✅ Đã hoàn thành Kỳ Sát Hạch!');
    document.getElementById('objective-list').innerHTML = objs.join('<br>');
    this._drawMinimap();
  }

  _drawMinimap() {
    const mc = document.getElementById('minimap-canvas');
    if (!mc) return;
    const ctx = mc.getContext('2d'), W = mc.width, H = mc.height;
    ctx.clearRect(0, 0, W, H);
    const toMap = (wx, wz) => [((wx + 54) / 108) * W, ((wz + 54) / 108) * H];
    const zones = [
      { x: -44, z: -42, w: 24, d: 20, col: 'rgba(239,68,68,0.22)', stroke: '#f87171', lbl: 'NHÀ 402' },
      { x: -44, z: 14,  w: 22, d: 20, col: 'rgba(16,185,129,0.22)', stroke: '#34d399', lbl: 'TRỌ KHU B' },
      { x: 18,  z: -44, w: 30, d: 28, col: 'rgba(168,85,247,0.22)', stroke: '#c084fc', lbl: 'MỎ QUẶNG' },
      { x: 16,  z: 6,   w: 32, d: 18, col: 'rgba(56,189,248,0.20)', stroke: '#38bdf8', lbl: 'HỌC VIỆN' },
      { x: 16,  z: 24,  w: 32, d: 22, col: 'rgba(245,158,11,0.20)', stroke: '#fbbf24', lbl: 'PHÒNG THI' },
      { x: -12, z: 26,  w: 20, d: 20, col: 'rgba(220,38,38,0.20)', stroke: '#ef4444', lbl: 'ĐẤU TRƯỜNG' }
    ];
    ctx.font = 'bold 7.2px Segoe UI, sans-serif';
    ctx.textAlign = 'center';
    for (const zn of zones) {
      const [mx, mz] = toMap(zn.x, zn.z), mw = (zn.w / 108) * W, md = (zn.d / 108) * H;
      ctx.fillStyle = zn.col; ctx.fillRect(mx, mz, mw, md);
      ctx.strokeStyle = zn.stroke; ctx.strokeRect(mx, mz, mw, md);
      ctx.fillStyle = '#e2e8f0';
      ctx.fillText(zn.lbl, mx + mw * 0.5, mz + (zn.lbl === 'ĐẤU TRƯỜNG' ? md * 0.72 : md * 0.52));
    }
    const [bx, bz] = toMap(-2, -4);
    ctx.fillStyle = '#38bdf8'; ctx.fillRect(bx - 2.5, bz - 2.5, 5, 5);
    for (const a of this.engine.actors) {
      if (a.dead || a.hidden) continue;
      const [ax, az] = toMap(a.x, a.z);
      ctx.fillStyle = a.hostile ? '#ef4444' : (a.role === 'proctor' ? '#f59e0b' : '#67e8f9');
      ctx.beginPath(); ctx.arc(ax, az, 2.5, 0, Math.PI * 2); ctx.fill();
    }
    const cam = this.engine.camera, [px, pz] = toMap(cam.x, cam.z);
    ctx.save(); ctx.translate(px, pz); ctx.rotate(cam.yaw);
    ctx.fillStyle = '#ffffff';
    ctx.beginPath(); ctx.moveTo(0, -5.5); ctx.lineTo(4, 4.5); ctx.lineTo(-4, 4.5); ctx.closePath(); ctx.fill();
    ctx.restore();
  }
}

window.addEventListener('DOMContentLoaded', () => {
  window.game = new GameApp();
});
```

