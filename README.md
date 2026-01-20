# ai-dca-calculator 
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <title>AI DCA & Compound Interest Calculator</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- ฟอนต์แนวโมเดิร์น -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600&display=swap"
    rel="stylesheet"
  />

  <style>
    :root {
      --bg: #050814;
      --bg-elevated: #0c1021;
      --bg-input: #11162a;
      --accent: #4f46e5;
      --accent-soft: rgba(79, 70, 229, 0.18);
      --accent-gradient: linear-gradient(135deg, #4f46e5, #22d3ee);
      --text-main: #f9fafb;
      --text-muted: #9ca3af;
      --border-subtle: rgba(148, 163, 184, 0.25);
      --error: #f97373;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: "Prompt", system-ui, -apple-system, BlinkMacSystemFont,
        "Segoe UI", sans-serif;
      background: radial-gradient(circle at top, #111827 0, #020617 55%, #000 100%);
      color: var(--text-main);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    .shell {
      width: 100%;
      max-width: 960px;
      margin: auto;
    }

    .glass {
      background: linear-gradient(
            135deg,
            rgba(148, 163, 184, 0.08),
            rgba(15, 23, 42, 0.85)
          )
          border-box;
      border-radius: 24px;
      border: 1px solid rgba(148, 163, 184, 0.35);
      box-shadow:
        0 24px 80px rgba(15, 23, 42, 0.85),
        0 0 0 1px rgba(15, 23, 42, 0.9);
      padding: 24px;
      display: grid;
      grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
      gap: 24px;
    }

    @media (max-width: 768px) {
      .glass {
        grid-template-columns: 1fr;
        padding: 20px;
      }
    }

    .header {
      margin-bottom: 16px;
    }

    .label-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.4);
      font-size: 11px;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .label-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 30%, #a5b4fc, #22d3ee);
      box-shadow: 0 0 12px #22d3ee;
    }

    h1 {
      margin: 10px 0 4px;
      font-size: 22px;
      font-weight: 600;
      letter-spacing: 0.02em;
    }

    .sub {
      font-size: 13px;
      color: var(--text-muted);
      max-width: 420px;
    }

    .tag-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }

    .tag {
      font-size: 11px;
      padding: 3px 9px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.35);
      color: var(--text-muted);
    }

    .form-card {
      margin-top: 12px;
      padding: 14px 16px 16px;
      border-radius: 18px;
      background: radial-gradient(circle at top left, #111827, #020617 60%);
      border: 1px solid rgba(55, 65, 81, 0.7);
    }

    .field {
      margin-bottom: 10px;
    }

    .field-label-row {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 4px;
    }

    .field label {
      font-size: 12px;
      color: #e5e7eb;
    }

    .field small {
      font-size: 11px;
      color: var(--text-muted);
    }

    .input-shell {
      position: relative;
    }

    .input-shell input {
      width: 100%;
      padding: 10px 12px;
      padding-right: 64px;
      border-radius: 10px;
      border: 1px solid rgba(75, 85, 99, 0.9);
      background: radial-gradient(circle at top left, #020617, #020617);
      color: var(--text-main);
      font-size: 13px;
      outline: none;
      transition: border 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    .input-shell input::placeholder {
      color: #6b7280;
    }

    .input-shell input:focus {
      border-color: #6366f1;
      box-shadow: 0 0 0 1px rgba(99, 102, 241, 0.75),
        0 0 24px rgba(79, 70, 229, 0.4);
      background: radial-gradient(circle at top, #020617, #020617);
    }

    .suffix {
      position: absolute;
      right: 10px;
      top: 50%;
      transform: translateY(-50%);
      font-size: 11px;
      color: #9ca3af;
      padding: 2px 6px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.4);
    }

    .action-row {
      display: flex;
      gap: 8px;
      align-items: center;
      margin-top: 10px;
      flex-wrap: wrap;
    }

    button#calculate-btn {
      position: relative;
      border: none;
      cursor: pointer;
      padding: 9px 18px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 500;
      color: white;
      background-image: var(--accent-gradient);
      box-shadow:
        0 18px 40px rgba(37, 99, 235, 0.45),
        0 0 0 1px rgba(15, 23, 42, 0.8);
      display: inline-flex;
      align-items: center;
      gap: 8px;
      transition: transform 0.15s ease, box-shadow 0.15s ease, opacity 0.15s ease;
    }

    button#calculate-btn span.icon {
      width: 18px;
      height: 18px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.86);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
    }

    button#calculate-btn:hover {
      transform: translateY(-1px);
      box-shadow:
        0 22px 55px rgba(37, 99, 235, 0.6),
        0 0 0 1px rgba(15, 23, 42, 0.9);
    }

    button#calculate-btn:active {
      transform: translateY(0);
      box-shadow:
        0 14px 30px rgba(37, 99, 235, 0.4),
        0 0 0 1px rgba(15, 23, 42, 0.9);
    }

    .ai-hint {
      font-size: 11px;
      color: var(--text-muted);
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .ai-dot {
      width: 6px;
      height: 6px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 30%, #a5b4fc, #22d3ee);
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.9);
    }

    .error-msg {
      margin-top: 6px;
      font-size: 11px;
      color: var(--error);
    }

    .result-card {
      padding: 16px 16px 18px;
      border-radius: 18px;
      background: radial-gradient(circle at top right, #111827, #020617 65%);
      border: 1px solid rgba(55, 65, 81, 0.8);
      position: relative;
      overflow: hidden;
    }

    .result-card::before {
      content: "";
      position: absolute;
      inset: -40%;
      background:
        radial-gradient(circle at top right, rgba(56, 189, 248, 0.12), transparent 60%),
        radial-gradient(circle at 10% 80%, rgba(129, 140, 248, 0.16), transparent 60%);
      opacity: 0.8;
      pointer-events: none;
    }

    .result-inner {
      position: relative;
      z-index: 1;
    }

    .result-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
    }

    .result-title {
      font-size: 13px;
      font-weight: 500;
      letter-spacing: 0.03em;
      text-transform: uppercase;
      color: #e5e7eb;
    }

    .result-tag {
      font-size: 11px;
      padding: 3px 8px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.92);
      border: 1px solid rgba(148, 163, 184, 0.35);
      color: var(--text-muted);
    }

    .result-main-number {
      font-size: 20px;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .result-main-label {
      font-size: 11px;
      color: var(--text-muted);
    }

    .result-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-top: 12px;
    }

    .metric {
      padding: 8px 10px;
      border-radius: 12px;
      background: rgba(15, 23, 42, 0.88);
      border: 1px solid rgba(55, 65, 81, 0.7);
    }

    .metric-label {
      font-size: 11px;
      color: var(--text-muted);
      margin-bottom: 2px;
    }

    .metric-value {
      font-size: 13px;
      font-weight: 500;
    }

    .metric-chip {
      margin-top: 4px;
      font-size: 10px;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 6px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.94);
      border: 1px solid rgba(148, 163, 184, 0.45);
      color: var(--text-muted);
    }

    .metric-chip span.dot {
      width: 5px;
      height: 5px;
      border-radius: 999px;
      background: #22c55e;
    }

    .projection-note {
      margin-top: 10px;
      font-size: 10px;
      color: var(--text-muted);
      line-height: 1.5;
    }

    .projection-note strong {
      color: #e5e7eb;
    }

    .empty-state {
      font-size: 12px;
      color: var(--text-muted);
      line-height: 1.6;
      margin-top: 6px;
    }

    .empty-state span {
      color: #e5e7eb;
      font-weight: 500;
    }
  </style>
</head>
<body>
  <div class="shell">
    <div class="glass">
      <!-- ซ้าย: ฟอร์มกรอกข้อมูล -->
      <div>
        <div class="header">
          <div class="label-pill">
            <span class="label-dot"></span>
            AI-Ready • Wealth Projection
          </div>
          <h1>AI DCA & Compound Interest</h1>
          <p class="sub">
            ใส่สมมติฐานของคุณ แล้วดูว่าเงินโตได้แค่ไหนจาก
            <span style="color:#a5b4fc">ดอกเบี้ยทบต้น</span>
            หากต้องการ ขั้นต่อไปสามารถต่อยอดเชื่อมกับ AI โค้ชการเงินหรือตัวช่วยภาษีได้ในภายหลัง.
          </p>
          <div class="tag-row">
            <div class="tag">DCA Simulation</div>
            <div class="tag">Thai Baht</div>
            <div class="tag">Future Value</div>
          </div>
        </div>

        <div class="form-card">
          <div class="field">
            <div class="field-label-row">
              <label for="monthly">เงินลงทุนต่อเดือน</label>
              <small>เช่น 1,000 – 5,000 บาท</small>
            </div>
            <div class="input-shell">
              <input
                type="number"
                id="monthly"
                value="2000"
                placeholder="กรอกจำนวนเงินลงทุนต่อเดือน"
              />
              <span class="suffix">บาท/เดือน</span>
            </div>
          </div>

          <div class="field">
            <div class="field-label-row">
              <label for="annualReturn">ผลตอบแทนเฉลี่ยต่อปี</label>
              <small>ตัวอย่าง: พอร์ตเสี่ยงกลาง ~ 5–7%</small>
            </div>
            <div class="input-shell">
              <input
                type="number"
                id="annualReturn"
                value="6.5"
                step="0.1"
                placeholder="เช่น 6.5"
              />
              <span class="suffix">% ต่อปี</span>
            </div>
          </div>

          <div class="field">
            <div class="field-label-row">
              <label for="years">ระยะเวลาลงทุน</label>
              <small>คิดแบบรายเดือน</small>
            </div>
            <div class="input-shell">
              <input
                type="number"
                id="years"
                value="30"
                placeholder="เช่น 10, 20, 30"
              />
              <span class="suffix">ปี</span>
            </div>
          </div>

          <div class="action-row">
            <button id="calculate-btn" onclick="calculate()">
              <span class="icon">⏵</span>
              <span>คำนวณ Projection</span>
            </button>

            <div class="ai-hint">
              <span class="ai-dot"></span>
              พร้อมต่อยอดเชื่อม AI โค้ชการเงิน/ภาษีได้
            </div>
          </div>

          <div id="error" class="error-msg"></div>
        </div>
      </div>

      <!-- ขวา: แสดงผลลัพธ์ -->
      <div class="result-card">
        <div class="result-inner" id="result">
          <div class="result-header">
            <div>
              <div class="result-title">Wealth Projection</div>
              <div class="result-main-label">
                กด “คำนวณ Projection” เพื่อดูมูลค่าในอนาคต
              </div>
            </div>
            <div class="result-tag">THB • DCA</div>
          </div>

          <div class="empty-state">
            ระบบจะคำนวณโดยใช้สูตรดอกเบี้ยทบต้นจากเงินลงทุนรายเดือนของคุณ
            และผลตอบแทนเฉลี่ยต่อปีที่กำหนด
            <br />ตัวเลขทั้งหมดเป็น <span>ประมาณการ</span> เพื่อใช้วางแผนการเงินเท่านั้น
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    function formatMoney(value) {
      return value.toLocaleString("th-TH", {
        minimumFractionDigits: 0,
        maximumFractionDigits: 0,
      });
    }

    function calculate() {
      const errorEl = document.getElementById("error");
      const resultEl = document.getElementById("result");
      errorEl.textContent = "";

      const PMT = parseFloat(document.getElementById("monthly").value || 0);
      const rAnnual =
        parseFloat(document.getElementById("annualReturn").value || 0) / 100.0;
      const years = parseInt(
        document.getElementById("years").value || 0,
        10
      );

      if (PMT <= 0 || rAnnual < 0 || years <= 0) {
        errorEl.textContent = "กรุณากรอกตัวเลขให้ครบและถูกต้อง";
        return;
      }

      const n = years * 12;
      const rMonthly = Math.pow(1 + rAnnual, 1 / 12) - 1;

      const fv =
        PMT * ((Math.pow(1 + rMonthly, n) - 1) / rMonthly);
      const totalDeposit = PMT * n;
      const interest = fv - totalDeposit;

      const effectiveAnnual =
        Math.pow(1 + rMonthly, 12) - 1;

      resultEl.innerHTML = `
        <div class="result-header">
          <div>
            <div class="result-title">Wealth Projection</div>
            <div class="result-main-number">${formatMoney(fv)} บาท</div>
            <div class="result-main-label">มูลค่าพอร์ตในอนาคต (ประมาณการ)</div>
          </div>
          <div class="result-tag">
            ดอกเบี้ยทบต้น • ~${(effectiveAnnual * 100).toFixed(2)}% ต่อปี
          </div>
        </div>

        <div class="result-grid">
          <div class="metric">
            <div class="metric-label">เงินที่คุณลงทุนสะสม</div>
            <div class="metric-value">${formatMoney(totalDeposit)} บาท</div>
            <div class="metric-chip">
              <span class="dot"></span>
              DCA รายเดือน ${formatMoney(PMT)} บาท × ${n.toLocaleString(
                "th-TH"
              )} เดือน
            </div>
          </div>
          <div class="metric">
            <div class="metric-label">ดอกผลจากดอกเบี้ยทบต้น</div>
            <div class="metric-value">${formatMoney(interest)} บาท</div>
            <div class="metric-chip">
              <span class="dot" style="background:#06b6d4;"></span>
              ส่วนต่างที่เกิดจากการลงทุนแทนการเก็บเงินสด
            </div>
          </div>
        </div>

        <div class="projection-note">
          <strong>หมายเหตุ:</strong>
          ตัวเลขทั้งหมดเป็นการจำลองจากอัตราผลตอบแทนเฉลี่ย ${(
            rAnnual * 100
          ).toFixed(
            2
          )}% ต่อปี และสมมติว่าผลตอบแทนคงที่ในทุกปี ซึ่งในความเป็นจริงมูลค่าอาจผันผวนได้
          <br />
          ขั้นต่อไปสามารถต่อยอดให้ AI วิเคราะห์พอร์ต/ความเสี่ยง และช่วยออกแบบ
          Asset Allocation หรือแผนภาษีจากข้อมูลชุดนี้ได้.
        </div>
      `;
    }
  </script>
</body>
</html>
