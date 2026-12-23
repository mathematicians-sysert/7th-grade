<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Рабочий лист: Линейные уравнения — 7 класс</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-400-normal.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-700-normal.css">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Inter', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
    color: #2d3748;
  }
  .container {
    max-width: 780px;
    margin: 0 auto;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
    overflow: hidden;
  }
  .header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #fff;
    padding: 30px 40px;
    text-align: center;
  }
  .header h1 { font-size: 24px; margin-bottom: 8px; }
  .header p { opacity: 0.9; font-size: 15px; }
  .structure-info {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-top: 14px;
    flex-wrap: wrap;
  }
  .structure-badge {
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
  }
  .level-base { background: #c6f6d5; color: #22543d; }
  .level-advanced { background: #feebc8; color: #744210; }
  .level-high { background: #fed7d7; color: #742a2a; }
  .progress-wrap {
    padding: 20px 40px 0;
    background: #f7fafc;
  }
  .progress-info {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    color: #718096;
    margin-bottom: 8px;
    font-weight: 700;
  }
  .progress-bar {
    height: 8px;
    background: #e2e8f0;
    border-radius: 4px;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #667eea, #764ba2);
    width: 0%;
    transition: width 0.4s ease;
  }
  .content { padding: 30px 40px 40px; }
  .question { animation: fadeIn 0.4s ease; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .q-number {
    display: inline-block;
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 14px;
  }
  .q-level {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-topic {
    display: inline-block;
    background: #edf2ff;
    color: #667eea;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-text {
    font-size: 17px;
    line-height: 1.6;
    margin-bottom: 14px;
    font-weight: 500;
    color: #2d3748;
  }
  .q-equation {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 20px 24px;
    border-radius: 8px;
    font-size: 22px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    font-style: italic;
    margin: 12px 0 18px;
    color: #2d3748;
    text-align: center;
    letter-spacing: 1px;
  }
  .q-task {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 14px 18px;
    border-radius: 8px;
    font-size: 15px;
    margin: 12px 0 18px;
    color: #2d3748;
    font-weight: 600;
  }
  .fraction {
    display: inline-block;
    vertical-align: middle;
    text-align: center;
    margin: 0 4px;
    font-style: normal;
  }
  .fraction .num {
    display: block;
    border-bottom: 2px solid #2d3748;
    padding: 0 8px 4px;
    font-size: 1em;
  }
  .fraction .den {
    display: block;
    padding: 4px 8px 0;
    font-size: 1em;
  }
  .input-answer {
    width: 100%;
    padding: 14px 18px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    font-size: 16px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .input-answer:focus { outline: none; border-color: #667eea; }
  .input-hint {
    font-size: 12px;
    color: #718096;
    margin-top: 6px;
  }
  .btn-row {
    display: flex;
    gap: 10px;
    margin-top: 24px;
    justify-content: flex-end;
    flex-wrap: wrap;
  }
  .btn {
    padding: 12px 28px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
    font-family: inherit;
  }
  .btn-primary {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
  }
  .btn-primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(102,126,234,0.4);
  }
  .btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
  .btn-secondary { background: #edf2f7; color: #4a5568; }
  .btn-secondary:hover { background: #e2e8f0; }
  .btn-success {
    background: linear-gradient(135deg, #38a169, #2f855a);
    color: #fff;
  }
  .btn-success:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(56,161,105,0.4); }
  .feedback {
    margin-top: 20px;
    padding: 16px 20px;
    border-radius: 12px;
    font-size: 14px;
    line-height: 1.6;
    animation: fadeIn 0.3s;
  }
  .feedback.correct {
    background: #c6f6d5;
    color: #22543d;
    border-left: 4px solid #38a169;
  }
  .feedback.wrong {
    background: #fed7d7;
    color: #742a2a;
    border-left: 4px solid #e53e3e;
  }
  .feedback strong { display: block; margin-bottom: 6px; font-size: 15px; }
  .feedback .formula {
    display: inline-block;
    background: rgba(255,255,255,0.6);
    padding: 6px 12px;
    border-radius: 6px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    font-style: italic;
    margin: 4px 0;
  }
  .result { text-align: center; animation: fadeIn 0.5s; }
  .result-emoji { font-size: 72px; margin-bottom: 10px; }
  .result-title {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 10px;
    background: linear-gradient(135deg, #667eea, #764ba2);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .result-score {
    font-size: 48px;
    font-weight: 700;
    margin: 20px 0;
    color: #2d3748;
  }
  .result-score span { color: #a0aec0; font-size: 24px; }
  .result-message {
    font-size: 16px;
    color: #4a5568;
    margin-bottom: 24px;
    line-height: 1.6;
  }
  .time-info {
    background: #edf2ff;
    padding: 14px 18px;
    border-radius: 12px;
    margin: 16px 0;
    font-size: 14px;
    color: #4a5568;
    text-align: left;
  }
  .time-info div { margin: 4px 0; }
  .time-info strong { color: #2d3748; }
  .result-details {
    background: #f7fafc;
    border-radius: 12px;
    padding: 20px;
    margin: 20px 0;
    text-align: left;
  }
  .result-item {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid #e2e8f0;
    font-size: 14px;
  }
  .result-item:last-child { border-bottom: none; }
  .result-item .status-ok { color: #38a169; font-weight: 700; }
  .result-item .status-no { color: #e53e3e; font-weight: 700; }
  .reg-form { max-width: 500px; margin: 0 auto; }
  .form-group { margin-bottom: 18px; text-align: left; }
  .form-group label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    margin-bottom: 6px;
    color: #4a5568;
  }
  .form-group input {
    width: 100%;
    padding: 12px 16px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 15px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .form-group input:focus { outline: none; border-color: #667eea; }
  .form-error {
    color: #e53e3e;
    font-size: 13px;
    margin-top: 6px;
    display: none;
  }
  .form-error.show { display: block; }
  .notice {
    background: #fef5e7;
    border-left: 4px solid #ed8936;
    padding: 12px 16px;
    border-radius: 8px;
    font-size: 13px;
    color: #744210;
    margin-top: 16px;
    text-align: left;
    line-height: 1.5;
  }
  .success-notice {
    background: #c6f6d5;
    border-left: 4px solid #38a169;
    padding: 16px 20px;
    border-radius: 10px;
    font-size: 14px;
    color: #22543d;
    margin-top: 16px;
    text-align: left;
    line-height: 1.6;
  }
  .success-notice strong { display: block; margin-bottom: 6px; }
  .timer {
    display: inline-block;
    background: rgba(255,255,255,0.2);
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    margin-top: 8px;
    font-weight: 700;
  }
  @media (max-width: 600px) {
    .header, .content, .progress-wrap { padding-left: 20px; padding-right: 20px; }
    .header h1 { font-size: 20px; }
    .q-text { font-size: 16px; }
    .q-equation { font-size: 19px; padding: 16px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📊 Линейные уравнения</h1>
      <p>Рабочий лист • 7 класс • 10 заданий</p>
      <div class="structure-info">
        <span class="structure-badge level-base">Базовый: 6</span>
        <span class="structure-badge level-advanced">Повышенный: 3</span>
        <span class="structure-badge level-high">Высокий: 1</span>
      </div>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задание 1 из 10</span>
        <span id="scoreText">Баллы: 0</span>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    </div>
    <div class="content" id="content"></div>
  </div>

<script>
// ============ УТИЛИТЫ ============
function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}
// Двухэтажная дробь HTML
function fracHTML(num, den) {
  return `<span class="fraction"><span class="num">${num}</span><span class="den">${den}</span></span>`;
}
// Дробь текстом
function fracText(num, den) {
  return `${num}/${den}`;
}

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateQuestions() {
  const questions = [];

  // ================= БАЗОВЫЙ УРОВЕНЬ (6 заданий) =================

  // ---------- Q1 (Б): ax = b ----------
  const a1 = randInt(2, 9);
  const x1 = randInt(-8, 8);
  const b1 = a1 * x1;
  questions.push({
    level: 'base',
    topic: 'Простейшее уравнение',
    text: `Реши уравнение:`,
    equation: `${a1}x = ${b1}`,
    task: `Найди корень уравнения.`,
    correct: String(x1),
    formulaHTML: `x = ${fracHTML(b1, a1)} = ${x1}`,
    formulaText: `x = ${fracText(b1, a1)} = ${x1}`,
    explanation: `Разделим обе части на ${a1}: x = ${fracText(b1, a1)} = ${x1}.`
  });

  // ---------- Q2 (Б): ax + b = 0 ----------
  const a2 = randInt(2, 8);
  const x2 = randInt(-7, 7);
  const b2 = -a2 * x2;
  const minusB2 = -b2;
  questions.push({
    level: 'base',
    topic: 'Линейное уравнение',
    text: `Реши уравнение:`,
    equation: `${a2}x ${b2 >= 0 ? '+ ' + b2 : '− ' + Math.abs(b2)} = 0`,
    task: `Найди корень уравнения.`,
    correct: String(x2),
    formulaHTML: `${a2}x = ${minusB2}<br>x = ${fracHTML(minusB2, a2)} = ${x2}`,
    formulaText: `${a2}x = ${minusB2}, x = ${fracText(minusB2, a2)} = ${x2}`,
    explanation: `Перенесём ${b2 >= 0 ? b2 : '('+b2+')'} в правую часть: ${a2}x = ${minusB2}. Разделим на ${a2}: x = ${fracText(minusB2, a2)} = ${x2}.`
  });

  // ---------- Q3 (Б): a(x − b) = c ----------
  const a3 = randInt(2, 6);
  const x3 = randInt(-5, 7);
  const b3 = randInt(1, 8);
  const c3 = a3 * (x3 - b3);
  const c3divA3 = c3 / a3;
  questions.push({
    level: 'base',
    topic: 'Раскрытие скобок',
    text: `Реши уравнение:`,
    equation: `${a3}(x − ${b3}) = ${c3}`,
    task: `Найди корень уравнения.`,
    correct: String(x3),
    formulaHTML: `x − ${b3} = ${fracHTML(c3, a3)} = ${c3divA3}<br>x = ${c3divA3} + ${b3} = ${x3}`,
    formulaText: `x − ${b3} = ${fracText(c3, a3)} = ${c3divA3}, x = ${x3}`,
    explanation: `Разделим обе части на ${a3}: x − ${b3} = ${fracText(c3, a3)} = ${c3divA3}. Перенесём −${b3} вправо: x = ${c3divA3} + ${b3} = ${x3}.`
  });

  // ---------- Q4 (Б): ax + b = cx + d ----------
  const x4 = randInt(-6, 6);
  const a4 = randInt(3, 9);
  const c4 = randInt(1, a4 - 1);
  const b4 = randInt(-10, 10);
  const d4 = (a4 - c4) * x4 + b4;
  const coefX4 = a4 - c4;
  const right4 = d4 - b4;
  questions.push({
    level: 'base',
    topic: 'Перенос слагаемых',
    text: `Реши уравнение:`,
    equation: `${a4}x ${b4 >= 0 ? '+ ' + b4 : '− ' + Math.abs(b4)} = ${c4}x + ${d4}`,
    task: `Найди корень уравнения.`,
    correct: String(x4),
    formulaHTML: `${coefX4}x = ${right4}<br>x = ${fracHTML(right4, coefX4)} = ${x4}`,
    formulaText: `${coefX4}x = ${right4}, x = ${fracText(right4, coefX4)} = ${x4}`,
    explanation: `Перенесём ${c4}x влево, ${b4 >= 0 ? b4 : '('+b4+')'} вправо: ${coefX4}x = ${right4}. Разделим на ${coefX4}: x = ${fracText(right4, coefX4)} = ${x4}.`
  });

  // ---------- Q5 (Б): (ax + b)/c = d ----------
  const c5 = randInt(2, 6);
  const a5 = randInt(2, 5);
  const x5 = randInt(-5, 7);
  const b5 = randInt(-8, 8);
  const d5 = (a5 * x5 + b5) / c5;
  let c5f = c5, a5f = a5, b5f = b5, x5f = x5, d5f = d5;
  if (!Number.isInteger(d5f)) {
    c5f = 3; a5f = 2; x5f = 4; b5f = 1; d5f = 3;
  }
  const num5 = d5f * c5f;
  const num5b = num5 - b5f;
  questions.push({
    level: 'base',
    topic: 'Уравнение с дробью',
    text: `Реши уравнение:`,
    equation: `${fracHTML(`${a5f}x ${b5f >= 0 ? '+ ' + b5f : '− ' + Math.abs(b5f)}`, c5f)} = ${d5f}`,
    task: `Найди корень уравнения.`,
    correct: String(x5f),
    formulaHTML: `${a5f}x ${b5f >= 0 ? '+ ' + b5f : '− ' + Math.abs(b5f)} = ${d5f} · ${c5f} = ${num5}<br>${a5f}x = ${num5b}<br>x = ${fracHTML(num5b, a5f)} = ${x5f}`,
    formulaText: `${a5f}x = ${num5b}, x = ${fracText(num5b, a5f)} = ${x5f}`,
    explanation: `Умножим обе части на ${c5f}: ${a5f}x ${b5f >= 0 ? '+ ' + b5f : '− ' + Math.abs(b5f)} = ${num5}. Перенесём ${b5f >= 0 ? b5f : '('+b5f+')'}: ${a5f}x = ${num5b}. Разделим на ${a5f}: x = ${fracText(num5b, a5f)} = ${x5f}.`
  });

  // ---------- Q6 (Б): Две скобки ----------
  const a6 = randInt(2, 5);
  const b6 = randInt(1, 6);
  const c6 = randInt(1, 4);
  const d6 = randInt(1, 6);
  const x6 = randInt(-5, 6);
  const e6 = a6 * (x6 + b6) + c6 * (x6 - d6);
  const coefX6 = a6 + c6;
  const free6 = a6 * b6 - c6 * d6;
  const right6 = e6 - free6;
  questions.push({
    level: 'base',
    topic: 'Раскрытие скобок',
    text: `Реши уравнение:`,
    equation: `${a6}(x + ${b6}) + ${c6}(x − ${d6}) = ${e6}`,
    task: `Найди корень уравнения.`,
    correct: String(x6),
    formulaHTML: `${coefX6}x + ${free6} = ${e6}<br>${coefX6}x = ${right6}<br>x = ${fracHTML(right6, coefX6)} = ${x6}`,
    formulaText: `${coefX6}x = ${right6}, x = ${fracText(right6, coefX6)} = ${x6}`,
    explanation: `Раскроем скобки: ${a6}x + ${a6*b6} + ${c6}x − ${c6*d6} = ${e6}. Приведём подобные: ${coefX6}x + ${free6} = ${e6}. Отсюда ${coefX6}x = ${right6}, x = ${fracText(right6, coefX6)} = ${x6}.`
  });

  // ================= ПОВЫШЕННЫЙ УРОВЕНЬ (3 задания) =================

  // ---------- Q7 (П): Задача на числа ----------
  const diff7 = randInt(3, 10);
  const x7 = randInt(4, 15);
  const S7 = 2 * x7 + diff7;
  const right7 = S7 - diff7;
  questions.push({
    level: 'advanced',
    topic: 'Задача на числа',
    text: `Сумма двух чисел равна ${S7}. Одно из них на ${diff7} больше другого.`,
    equation: `x + (x + ${diff7}) = ${S7}`,
    task: `Найди меньшее число.`,
    correct: String(x7),
    formulaHTML: `2x + ${diff7} = ${S7}<br>2x = ${right7}<br>x = ${fracHTML(right7, 2)} = ${x7}`,
    formulaText: `2x = ${right7}, x = ${fracText(right7, 2)} = ${x7}`,
    explanation: `Пусть меньшее число — x, тогда большее — x + ${diff7}. Сумма: x + (x + ${diff7}) = ${S7}. Решаем: 2x = ${right7}, x = ${fracText(right7, 2)} = ${x7}.`
  });

  // ---------- Q8 (П): Уравнение с дробями ----------
  // (x + a)/b − (x − c)/d = e
  // Подбираем так, чтобы все дроби были конечными (целыми)
  const b8 = randInt(2, 5);
  const d8 = randInt(2, 5);
  const x8 = randInt(-5, 8);
  // Выбираем k1, k2 — значения дробей (целые)
  const k1 = randInt(1, 5);
  const k2 = randInt(1, 5);
  // (x + a)/b = k1 → a = k1*b - x
  // (x - c)/d = k2 → c = x - k2*d
  const a8 = k1 * b8 - x8;
  const c8 = x8 - k2 * d8;
  const e8 = k1 - k2;
  const lcm8 = b8 * d8; // для простоты — произведение (не обязательно НОК, но работает)
  const right8 = e8 * lcm8;
  questions.push({
    level: 'advanced',
    topic: 'Уравнение с дробями',
    text: `Реши уравнение:`,
    equation: `${fracHTML(`x ${a8 >= 0 ? '+ ' + a8 : '− ' + Math.abs(a8)}`, b8)} − ${fracHTML(`x ${c8 >= 0 ? '− ' + c8 : '+ ' + Math.abs(c8)}`, d8)} = ${e8}`,
    task: `Найди корень уравнения.`,
    correct: String(x8),
    formulaHTML: `Умножим на ${lcm8}:<br>${d8}(x ${a8 >= 0 ? '+ ' + a8 : '− ' + Math.abs(a8)}) − ${b8}(x ${c8 >= 0 ? '− ' + c8 : '+ ' + Math.abs(c8)}) = ${right8}<br>x = ${x8}`,
    formulaText: `x = ${x8}`,
    explanation: `Умножим обе части на ${lcm8}: ${d8}(x ${a8 >= 0 ? '+' : '−'} ${Math.abs(a8)}) − ${b8}(x ${c8 >= 0 ? '−' : '+'} ${Math.abs(c8)}) = ${right8}. Раскроем и приведём подобные. Получим x = ${x8}.`
  });

  // ---------- Q9 (П): Задача на движение ----------
  const v1 = randInt(40, 80);
  const v2 = randInt(30, 70);
  const t9 = randInt(2, 5);
  const S9 = (v1 + v2) * t9;
  const sumV9 = v1 + v2;
  questions.push({
    level: 'advanced',
    topic: 'Задача на движение',
    text: `Из двух пунктов, расстояние между которыми ${S9} км, одновременно навстречу друг другу выехали два автомобиля. Скорость первого — ${v1} км/ч, скорость второго — ${v2} км/ч.`,
    equation: `${v1}t + ${v2}t = ${S9}`,
    task: `Через сколько часов они встретятся?`,
    correct: String(t9),
    formulaHTML: `(${v1} + ${v2})t = ${S9}<br>${sumV9}t = ${S9}<br>t = ${fracHTML(S9, sumV9)} = ${t9}`,
    formulaText: `${sumV9}t = ${S9}, t = ${fracText(S9, sumV9)} = ${t9}`,
    explanation: `Составим уравнение: ${v1}t + ${v2}t = ${S9}. Приведём подобные: ${sumV9}t = ${S9}. Отсюда t = ${fracText(S9, sumV9)} = ${t9} ч.`
  });

  // ================= ВЫСОКИЙ УРОВЕНЬ (1 задание) =================

  // ---------- Q10 (В): Сложное уравнение ----------
  // a(x + b) − c(d − x) = e(x + f) + g
  // (a + c - e)x = e*f + g - a*b - c*d
  const a10 = randInt(3, 6);
  const c10 = randInt(2, 5);
  const e10 = randInt(1, a10 + c10 - 2);
  const x10 = randInt(-5, 6);
  const b10 = randInt(1, 5);
  const d10 = randInt(1, 5);
  const f10 = randInt(1, 5);
  const coefX10 = a10 + c10 - e10;
  const g10 = coefX10 * x10 - a10 * b10 - c10 * d10 - e10 * f10;
  const right10 = e10 * f10 + g10 - a10 * b10 + c10 * d10;
  questions.push({
    level: 'high',
    topic: 'Сложное уравнение',
    text: `Реши уравнение:`,
    equation: `${a10}(x + ${b10}) − ${c10}(${d10} − x) = ${e10}(x + ${f10}) + ${g10}`,
    task: `Найди корень уравнения.`,
    correct: String(x10),
    formulaHTML: `${a10}x + ${a10*b10} − ${c10*d10} + ${c10}x = ${e10}x + ${e10*f10} + ${g10}<br>${coefX10}x = ${right10}<br>x = ${fracHTML(right10, coefX10)} = ${x10}`,
    formulaText: `${coefX10}x = ${right10}, x = ${fracText(right10, coefX10)} = ${x10}`,
    explanation: `Раскроем скобки: ${a10}x + ${a10*b10} − ${c10*d10} + ${c10}x = ${e10}x + ${e10*f10} + ${g10}. Перенесём x влево, числа вправо: ${coefX10}x = ${right10}. Отсюда x = ${fracText(right10, coefX10)} = ${x10}.`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let startTime = new Date();
let endTime = null;
let timerInterval = null;

function levelName(level) {
  if (level === 'base') return 'Базовый';
  if (level === 'advanced') return 'Повышенный';
  return 'Высокий';
}
function levelClass(level) {
  if (level === 'base') return 'level-base';
  if (level === 'advanced') return 'level-advanced';
  return 'level-high';
}

// ============ ЭКРАНЫ ============
const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

function startGlobalTimer() {
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);
}

function showRegistration() {
  progressWrap.style.display = 'none';
  content.innerHTML = `
    <div class="reg-form">
      <h2 style="margin-bottom:8px; text-align:center;">📝 Регистрация</h2>
      <p style="text-align:center; color:#718096; margin-bottom:24px; font-size:14px;">
        Укажи фамилию и имя перед началом работы
      </p>
      <div class="form-group">
        <label for="lastName">Фамилия *</label>
        <input type="text" id="lastName" placeholder="Иванов" autocomplete="off">
        <div class="form-error" id="lastNameError">Введи фамилию</div>
      </div>
      <div class="form-group">
        <label for="firstName">Имя *</label>
        <input type="text" id="firstName" placeholder="Иван" autocomplete="off">
        <div class="form-error" id="firstNameError">Введи имя</div>
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-primary" id="startBtn">Начать работу →</button>
      </div>
      <div class="notice">
        ⚠️ Тебе предстоит решить <strong>10 заданий</strong> по теме «Линейные уравнения»:<br>
        • <span class="structure-badge level-base">Базовый: 6 заданий</span><br>
        • <span class="structure-badge level-advanced">Повышенный: 3 задания</span><br>
        • <span class="structure-badge level-high">Высокий: 1 задание</span><br><br>
        Отвечай только числом. После завершения файл со статистикой будет <strong>автоматически скачан</strong>.<br><br>
        ⏱ <strong>Время отсчитывается с момента открытия страницы</strong>.
      </div>
    </div>
  `;
  document.getElementById('startBtn').addEventListener('click', startTest);
  document.getElementById('firstName').addEventListener('keypress', (e) => {
    if (e.key === 'Enter') startTest();
  });
}

function startTest() {
  const lastName = document.getElementById('lastName').value.trim();
  const firstName = document.getElementById('firstName').value.trim();

  let valid = true;
  if (lastName.length < 2) {
    document.getElementById('lastNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('lastNameError').classList.remove('show');
  }
  if (firstName.length < 2) {
    document.getElementById('firstNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('firstNameError').classList.remove('show');
  }
  if (!valid) return;

  student = { lastName, firstName };
  questions = generateQuestions();
  current = 0;
  score = 0;
  answers = [];

  progressWrap.style.display = 'block';
  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задание ${current + 1}</span>
      <span class="q-level ${levelClass(q.level)}">${levelName(q.level)}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-equation">${q.equation}</div>
    <div class="q-task">🎯 ${q.task}</div>
    <input type="text" class="input-answer" id="userInput" placeholder="Введи числовой ответ..." autocomplete="off">
    <div class="input-hint">Запиши только число.</div>
    <div class="btn-row">
      <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
    </div>
    <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  const input = document.getElementById('userInput');
  const checkBtn = document.getElementById('checkBtn');
  input.addEventListener('input', () => {
    checkBtn.disabled = input.value.trim() === '';
  });
  input.addEventListener('keypress', (e) => {
    if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
  });
  input.focus();
  checkBtn.addEventListener('click', checkAnswer);
}

function checkAnswer() {
  const q = questions[current];
  const input = document.getElementById('userInput');
  const userAnswer = input.value.trim().replace(',', '.');
  input.disabled = true;

  const isCorrect = userAnswer === q.correct || parseFloat(userAnswer) === parseFloat(q.correct);

  if (isCorrect) score++;
  input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
  input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';

  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    question: `${q.text} ${q.equation} ${q.task}`,
    topic: q.topic,
    level: q.level,
    formula: q.formulaText
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect ? `Твой ответ: ${userAnswer}. Правильный ответ: <strong>${q.correct}</strong>.<br>` : ''}
    <div class="formula">${q.formulaHTML}</div><br>
    ${q.explanation}`;

  const btnRow = document.querySelector('.btn-row');
  const isLast = current === questions.length - 1;
  btnRow.innerHTML = `<button class="btn btn-primary" id="nextBtn">${isLast ? 'Показать результат' : 'Далее →'}</button>`;
  document.getElementById('nextBtn').addEventListener('click', () => {
    current++;
    if (current < questions.length) renderQuestion();
    else showResult();
  });
}

// ============ ФОРМИРОВАНИЕ И СКАЧИВАНИЕ ФАЙЛА ============
function buildFileContent() {
  const elapsedSec = Math.floor((endTime - startTime) / 1000);
  const percent = (score / questions.length) * 100;

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  let c = `========================================\n`;
  c += `  РАБОЧИЙ ЛИСТ — СТАТИСТИКА\n`;
  c += `  Тема: Линейные уравнения\n`;
  c += `  Класс: 7\n`;
  c += `========================================\n\n`;
  c += `УЧЕНИК\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Страница открыта: ${formatDateTime(startTime)}\n`;
  c += `  Работа завершена: ${formatDateTime(endTime)}\n`;
  c += `  Общее время:      ${formatTime(elapsedSec)}\n`;
  c += `  (включая время регистрации)\n`;
  c += `\n`;
  c += `ОБЩИЙ РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТЫ ПО УРОВНЯМ\n`;
  c += `  Базовый (6 заданий):        ${byLevel.base.correct} / ${byLevel.base.total}\n`;
  c += `  Повышенный (3 задания):     ${byLevel.advanced.correct} / ${byLevel.advanced.total}\n`;
  c += `  Высокий (1 задание):        ${byLevel.high.correct} / ${byLevel.high.total}\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nЗадание ${i + 1} [${levelName(a.level)} / ${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Решение: ${a.formula}\n`;
    c += `  Ответ ученика:    ${a.userAnswer}\n`;
    c += `  Правильный ответ: ${a.correctAnswer}\n`;
    c += `  Статус: ${a.correct ? 'ВЕРНО' : 'НЕВЕРНО'}\n`;
  });
  c += `\n========================================\n`;
  c += `Файл сформирован: ${formatDateTime(new Date())}\n`;
  c += `========================================\n`;
  return c;
}

function downloadResultFile() {
  const fileContent = buildFileContent();
  const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const fileName = `${student.lastName}_${student.firstName}_результат.txt`;
  a.href = url;
  a.download = fileName;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  return fileName;
}

function showResult() {
  clearInterval(timerInterval);
  endTime = new Date();
  const elapsedSec = Math.floor((endTime - startTime) / 1000);

  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('progressText').textContent = 'Работа завершена';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const fileName = downloadResultFile();

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задания решены верно! Ты отлично владеешь темой «Линейные уравнения».'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори задания повышенного и высокого уровня.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить правила раскрытия скобок и переноса слагаемых.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию о линейных уравнениях и попробуй ещё раз.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задание ${i + 1} <span class="q-level ${levelClass(a.level)}" style="margin-left:6px; font-size:11px;">${levelName(a.level)}</span></span>
      <span class="${a.correct ? 'status-ok' : 'status-no'}">${a.correct ? '✓ Верно' : '✗ Неверно'}</span>
    </div>`).join('');

  content.innerHTML = `
    <div class="result">
      <div class="result-emoji">${emoji}</div>
      <div class="result-title">${title}</div>
      <div class="result-score">${score} <span>/ ${questions.length}</span></div>
      <div class="result-message">${message}</div>
      <div class="time-info">
        <div><strong>Ученик:</strong> ${student.lastName} ${student.firstName}</div>
        <div><strong>Страница открыта:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Работа завершена:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Общее время:</strong> ${formatTime(elapsedSec)} <span style="font-size:12px; color:#718096;">(включая регистрацию)</span></div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
        <div style="margin-top:8px; border-top:1px solid #cbd5e0; padding-top:8px;">
          <strong>По уровням:</strong><br>
          <span class="q-level level-base">Базовый</span> ${byLevel.base.correct} / ${byLevel.base.total} &nbsp;
          <span class="q-level level-advanced">Повышенный</span> ${byLevel.advanced.correct} / ${byLevel.advanced.total} &nbsp;
          <span class="q-level level-high">Высокий</span> ${byLevel.high.correct} / ${byLevel.high.total}
        </div>
      </div>
      <div class="result-details">${details}</div>
      <div class="success-notice">
        <strong>✅ Файл со статистикой автоматически сформирован и скачан!</strong>
        Имя файла: <strong>${fileName}</strong><br>
        Файл сохранён в папку «Загрузки» на твоём устройстве.
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="downloadAgainBtn">📥 Скачать файл ещё раз</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз</button>
      </div>
    </div>
  `;

  document.getElementById('downloadAgainBtn').addEventListener('click', downloadResultFile);
  document.getElementById('restartBtn').addEventListener('click', () => {
    startTime = new Date();
    startGlobalTimer();
    showRegistration();
  });
}

// ============ СТАРТ ============
startGlobalTimer();
showRegistration();
</script>
</body>
</html>
