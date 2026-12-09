# 7th-grade
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Рабочий лист: Буквенные выражения — 7 класс</title>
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
    line-height: 1.5;
    margin-bottom: 10px;
    font-weight: 600;
  }
  .q-expression {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 14px 18px;
    border-radius: 8px;
    font-size: 20px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    font-style: italic;
    margin: 12px 0 18px;
    color: #2d3748;
    letter-spacing: 1px;
  }
  .q-hint {
    font-size: 13px;
    color: #718096;
    margin-bottom: 16px;
    font-style: italic;
  }
  .options { display: flex; flex-direction: column; gap: 10px; }
  .option {
    background: #f7fafc;
    border: 2px solid #e2e8f0;
    padding: 14px 18px;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.2s;
    font-size: 16px;
    text-align: left;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    font-style: italic;
  }
  .option:hover {
    border-color: #667eea;
    background: #edf2ff;
    transform: translateX(4px);
  }
  .option.selected {
    border-color: #667eea;
    background: #edf2ff;
    font-weight: 600;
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
  .input-answer:focus {
    outline: none;
    border-color: #667eea;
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
    line-height: 1.5;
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
  .form-group input:focus {
    outline: none;
    border-color: #667eea;
  }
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
  .success-notice a { color: #2f855a; font-weight: 700; }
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
    .q-expression { font-size: 18px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📝 Буквенные выражения</h1>
      <p>Рабочий лист • Раскрытие скобок и приведение подобных • 6 класс</p>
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
function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
function uniqueOptions(correct, wrongPool, count = 3) {
  const set = new Set([String(correct)]);
  const shuffled = shuffle(wrongPool);
  for (const w of shuffled) {
    if (set.size >= count + 1) break;
    if (String(w) !== String(correct)) set.add(String(w));
  }
  let extra = 1;
  while (set.size < count + 1) {
    const cand = `${correct} + ${extra}`;
    if (!set.has(cand)) set.add(cand);
    extra++;
  }
  return shuffle([...set]);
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
// Форматирование коэффициента перед переменной
function fmtCoef(c, v, first = false) {
  if (c === 0) return '';
  const absC = Math.abs(c);
  const sign = c < 0 ? '−' : (first ? '' : '+ ');
  const coefStr = absC === 1 ? '' : String(absC);
  return `${sign}${coefStr}${v}`;
}
// Форматирование линейного выражения ax + b
function fmtLinear(a, b, v = 'x') {
  let result = '';
  if (a !== 0) result += fmtCoef(a, v, true);
  if (b !== 0) {
    if (result === '') result += (b < 0 ? '−' + Math.abs(b) : String(b));
    else result += ' ' + (b < 0 ? '− ' + Math.abs(b) : '+ ' + b);
  }
  if (result === '') result = '0';
  return result;
}

// ============ ГЕНЕРАТОР ЗАДАНИЙ ============
function generateQuestions() {
  const questions = [];

  // ---------- Q1: Раскрыть скобки a(b + c) ----------
  const a1 = randInt(2, 6) * (Math.random() < 0.5 ? 1 : -1);
  const b1 = randInt(1, 7);
  const c1 = randInt(1, 7);
  const ab1 = a1 * b1;
  const ac1 = a1 * c1;
  const correct1 = `${fmtCoef(ab1, 'x', true)} ${ac1 >= 0 ? '+ ' + ac1 : '− ' + Math.abs(ac1)}`.trim();
  const wrong1 = [
    `${fmtCoef(ab1, 'x', true)} ${ac1 >= 0 ? '+ ' + (ac1+1) : '− ' + (Math.abs(ac1)+1)}`.trim(),
    `${fmtCoef(ab1+1, 'x', true)} ${ac1 >= 0 ? '+ ' + ac1 : '− ' + Math.abs(ac1)}`.trim(),
    `${fmtCoef(-ab1, 'x', true)} ${ac1 >= 0 ? '+ ' + ac1 : '− ' + Math.abs(ac1)}`.trim()
  ];
  const sign1 = c1 >= 0 ? '+' : '−';
  const absC1 = Math.abs(c1);
  questions.push({
    type: 'choice',
    topic: 'Раскрытие скобок',
    text: 'Раскрой скобки:',
    expression: `${a1 < 0 ? '(' + a1 + ')' : a1} · (x ${sign1} ${absC1})`,
    options: uniqueOptions(correct1, wrong1, 3),
    correct: correct1,
    explanation: `Раскрываем скобки: ${a1} · x ${sign1} ${a1} · ${absC1} = ${fmtCoef(ab1, 'x', true)} ${ac1 >= 0 ? '+ ' + ac1 : '− ' + Math.abs(ac1)}.`
  });

  // ---------- Q2: Раскрыть скобки с минусом: -(ax - b) ----------
  const a2 = randInt(2, 7);
  const b2 = randInt(1, 9);
  const correct2 = `${fmtCoef(-a2, 'x', true)} + ${b2}`;
  const wrong2 = [
    `${fmtCoef(-a2, 'x', true)} − ${b2}`,
    `${fmtCoef(a2, 'x', true)} − ${b2}`,
    `${fmtCoef(a2, 'x', true)} + ${b2}`
  ];
  questions.push({
    type: 'choice',
    topic: 'Раскрытие скобок',
    text: 'Раскрой скобки, меняя знаки:',
    expression: `−(${a2}x − ${b2})`,
    options: uniqueOptions(correct2, wrong2, 3),
    correct: correct2,
    explanation: `Минус перед скобками меняет знаки: −${a2}x + ${b2} = ${correct2}.`
  });

  // ---------- Q3: Привести подобные слагаемые ----------
  const c3a = randInt(2, 9);
  const c3b = randInt(2, 9);
  const c3c = randInt(1, 6);
  const sum3 = c3a + c3b - c3c;
  const correct3 = fmtLinear(sum3, 0);
  const wrong3 = [
    fmtLinear(sum3 + 1, 0),
    fmtLinear(sum3 - 1, 0),
    fmtLinear(c3a + c3b + c3c, 0)
  ];
  questions.push({
    type: 'choice',
    topic: 'Подобные слагаемые',
    text: 'Приведи подобные слагаемые:',
    expression: `${c3a}x + ${c3b}x − ${c3c}x`,
    options: uniqueOptions(correct3, wrong3, 3),
    correct: correct3,
    explanation: `Складываем коэффициенты при x: ${c3a} + ${c3b} − ${c3c} = ${sum3}. Ответ: ${correct3}.`
  });

  // ---------- Q4: Упростить: a(x + b) + cx ----------
  const a4 = randInt(2, 5);
  const b4 = randInt(1, 6);
  const c4 = randInt(1, 7);
  const xCoef4 = a4 + c4;
  const const4 = a4 * b4;
  const correct4 = fmtLinear(xCoef4, const4);
  const wrong4 = [
    fmtLinear(xCoef4 + 1, const4),
    fmtLinear(xCoef4, const4 + 1),
    fmtLinear(a4 * c4, const4)
  ];
  questions.push({
    type: 'choice',
    topic: 'Упрощение',
    text: 'Упрости выражение:',
    expression: `${a4}(x + ${b4}) + ${c4}x`,
    options: uniqueOptions(correct4, wrong4, 3),
    correct: correct4,
    explanation: `Раскрываем: ${a4}x + ${a4*b4} + ${c4}x. Приводим подобные: (${a4}+${c4})x + ${a4*b4} = ${correct4}.`
  });

  // ---------- Q5: Упростить: ax - (bx - c) ----------
  const a5 = randInt(5, 12);
  const b5 = randInt(2, a5 - 1);
  const c5 = randInt(1, 8);
  const xCoef5 = a5 - b5;
  const correct5 = fmtLinear(xCoef5, c5);
  const wrong5 = [
    fmtLinear(xCoef5, -c5),
    fmtLinear(a5 + b5, c5),
    fmtLinear(xCoef5 + 1, c5)
  ];
  questions.push({
    type: 'choice',
    topic: 'Упрощение',
    text: 'Упрости выражение:',
    expression: `${a5}x − (${b5}x − ${c5})`,
    options: uniqueOptions(correct5, wrong5, 3),
    correct: correct5,
    explanation: `Раскрываем скобки (минус меняет знаки): ${a5}x − ${b5}x + ${c5} = ${correct5}.`
  });

  // ---------- Q6: Найти значение выражения 1 ----------
  const a6 = randInt(2, 7);
  const b6 = randInt(1, 9);
  const xVal6 = randInt(2, 8);
  const ans6 = a6 * xVal6 + b6;
  questions.push({
    type: 'input',
    topic: 'Значение выражения',
    text: `Найди значение выражения при ${xVal6 === 1 ? '' : ''}x = ${xVal6}:`,
    expression: `${a6}x + ${b6}`,
    hint: `Подставь x = ${xVal6} и вычисли.`,
    correct: String(ans6),
    explanation: `Подставляем: ${a6} · ${xVal6} + ${b6} = ${a6*xVal6} + ${b6} = ${ans6}.`
  });

  // ---------- Q7: Раскрыть: -k(ax - b) ----------
  const k7 = randInt(2, 5);
  const a7 = randInt(2, 6);
  const b7 = randInt(1, 7);
  const ab7 = -k7 * a7;
  const kb7 = k7 * b7;
  const correct7 = `${fmtCoef(ab7, 'x', true)} + ${kb7}`;
  const wrong7 = [
    `${fmtCoef(ab7, 'x', true)} − ${kb7}`,
    `${fmtCoef(-ab7, 'x', true)} + ${kb7}`,
    `${fmtCoef(ab7, 'x', true)} + ${kb7 + 1}`
  ];
  questions.push({
    type: 'choice',
    topic: 'Раскрытие скобок',
    text: 'Раскрой скобки:',
    expression: `−${k7}(${a7}x − ${b7})`,
    options: uniqueOptions(correct7, wrong7, 3),
    correct: correct7,
    explanation: `Умножаем −${k7} на каждое слагаемое: −${k7}·${a7}x = ${ab7}x, −${k7}·(−${b7}) = +${kb7}. Ответ: ${correct7}.`
  });

  // ---------- Q8: Привести подобные с несколькими переменными ----------
  const c8a = randInt(2, 8);
  const c8b = randInt(1, 6);
  const c8c = randInt(2, 7);
  const c8d = randInt(1, 5);
  const sumX8 = c8a - c8b;
  const sumY8 = c8c - c8d;
  let correct8 = '';
  if (sumX8 !== 0 && sumY8 !== 0) {
    correct8 = `${fmtCoef(sumX8, 'x', true)} ${sumY8 >= 0 ? '+ ' + (sumY8 === 1 ? '' : sumY8) + 'y' : '− ' + (sumY8 === -1 ? '' : Math.abs(sumY8)) + 'y'}`;
  } else if (sumX8 !== 0) {
    correct8 = fmtCoef(sumX8, 'x', true);
  } else {
    correct8 = fmtCoef(sumY8, 'y', true);
  }
  correct8 = correct8.trim();
  const wrong8 = [
    `${fmtCoef(sumX8+1, 'x', true)} ${sumY8 >= 0 ? '+ ' + Math.abs(sumY8) + 'y' : '− ' + Math.abs(sumY8) + 'y'}`.trim(),
    `${fmtCoef(sumX8, 'x', true)} ${sumY8 >= 0 ? '+ ' + (Math.abs(sumY8)+1) + 'y' : '− ' + (Math.abs(sumY8)+1) + 'y'}`.trim(),
    `${fmtCoef(c8a + c8b, 'x', true)} ${sumY8 >= 0 ? '+ ' + Math.abs(sumY8) + 'y' : '− ' + Math.abs(sumY8) + 'y'}`.trim()
  ];
  questions.push({
    type: 'choice',
    topic: 'Подобные слагаемые',
    text: 'Приведи подобные слагаемые:',
    expression: `${c8a}x − ${c8b}x + ${c8c}y − ${c8d}y`,
    options: uniqueOptions(correct8, wrong8, 3),
    correct: correct8,
    explanation: `При x: ${c8a} − ${c8b} = ${sumX8}. При y: ${c8c} − ${c8d} = ${sumY8}. Ответ: ${correct8}.`
  });

  // ---------- Q9: Упростить: a(x - b) - c(x + d) ----------
  const a9 = randInt(3, 7);
  const b9 = randInt(1, 5);
  const c9 = randInt(2, a9 - 1);
  const d9 = randInt(1, 5);
  const xCoef9 = a9 - c9;
  const const9 = -a9 * b9 - c9 * d9;
  const correct9 = fmtLinear(xCoef9, const9);
  const wrong9 = [
    fmtLinear(xCoef9, -const9),
    fmtLinear(xCoef9 + 1, const9),
    fmtLinear(a9 + c9, const9)
  ];
  questions.push({
    type: 'choice',
    topic: 'Упрощение',
    text: 'Упрости выражение:',
    expression: `${a9}(x − ${b9}) − ${c9}(x + ${d9})`,
    options: uniqueOptions(correct9, wrong9, 3),
    correct: correct9,
    explanation: `Раскрываем: ${a9}x − ${a9*b9} − ${c9}x − ${c9*d9}. Приводим: (${a9}−${c9})x + (−${a9*b9}−${c9*d9}) = ${correct9}.`
  });

  // ---------- Q10: Найти значение выражения с двумя переменными ----------
  const a10 = randInt(2, 5);
  const b10 = randInt(1, 4);
  const c10 = randInt(1, 6);
  const xVal10 = randInt(2, 6);
  const yVal10 = randInt(2, 6);
  const ans10 = a10 * xVal10 - b10 * yVal10 + c10;
  questions.push({
    type: 'input',
    topic: 'Значение выражения',
    text: `Найди значение выражения при x = ${xVal10}, y = ${yVal10}:`,
    expression: `${a10}x − ${b10}y + ${c10}`,
    hint: `Подставь x = ${xVal10}, y = ${yVal10} и вычисли.`,
    correct: String(ans10),
    explanation: `Подставляем: ${a10}·${xVal10} − ${b10}·${yVal10} + ${c10} = ${a10*xVal10} − ${b10*yVal10} + ${c10} = ${ans10}.`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let selectedOption = null;
let answered = false;
let startTime = null;
let endTime = null;
let timerInterval = null;

// ============ ЭКРАНЫ ============
const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

function showRegistration() {
  progressWrap.style.display = 'none';
  timerEl.style.display = 'none';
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
        ⚠️ После завершения файл со статистикой будет <strong>автоматически сформирован и скачан</strong>. Имя файла — твоя фамилия и имя. Тебе останется загрузить его в общую папку Облака Mail.ru.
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

  startTime = new Date();
  progressWrap.style.display = 'block';
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);

  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  answered = false;
  selectedOption = null;
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задание ${current + 1}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-expression">${q.expression}</div>`;

  if (q.hint) html += `<div class="q-hint">💡 ${q.hint}</div>`;

  if (q.type === 'choice') {
    html += `<div class="options" id="options">`;
    q.options.forEach((opt) => {
      html += `<button class="option" data-val="${opt}">${opt}</button>`;
    });
    html += `</div>`;
  } else {
    html += `<input type="text" class="input-answer" id="userInput" placeholder="Введи числовой ответ..." autocomplete="off">`;
  }

  html += `<div class="btn-row">
    <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
  </div>
  <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  if (q.type === 'choice') {
    document.querySelectorAll('.option').forEach(btn => {
      btn.addEventListener('click', () => {
        if (answered) return;
        document.querySelectorAll('.option').forEach(b => b.classList.remove('selected'));
        btn.classList.add('selected');
        selectedOption = btn.dataset.val;
        document.getElementById('checkBtn').disabled = false;
      });
    });
  } else {
    const input = document.getElementById('userInput');
    const checkBtn = document.getElementById('checkBtn');
    input.addEventListener('input', () => {
      checkBtn.disabled = input.value.trim() === '';
    });
    input.addEventListener('keypress', (e) => {
      if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
    });
    input.focus();
  }

  document.getElementById('checkBtn').addEventListener('click', checkAnswer);
}

function checkAnswer() {
  if (answered) return;
  answered = true;
  const q = questions[current];
  let isCorrect = false;
  let userAnswer = '';

  if (q.type === 'choice') {
    userAnswer = selectedOption;
    isCorrect = userAnswer === q.correct;
    document.querySelectorAll('.option').forEach((btn) => {
      btn.style.pointerEvents = 'none';
      const val = btn.dataset.val;
      if (val === q.correct) {
        btn.style.background = '#c6f6d5';
        btn.style.borderColor = '#38a169';
      } else if (val === selectedOption && !isCorrect) {
        btn.style.background = '#fed7d7';
        btn.style.borderColor = '#e53e3e';
      }
    });
  } else {
    const input = document.getElementById('userInput');
    userAnswer = input.value.trim();
    input.disabled = true;
    isCorrect = userAnswer === q.correct;
    input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
    input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';
  }

  if (isCorrect) score++;
  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    question: `${q.text} ${q.expression}`,
    topic: q.topic
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect && q.type === 'input' ? `Твой ответ: ${userAnswer}. Правильный ответ: ${q.correct}.<br>` : ''}
    ${!isCorrect && q.type === 'choice' ? `Правильный ответ: ${q.correct}.<br>` : ''}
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

  let c = `========================================\n`;
  c += `  РАБОЧИЙ ЛИСТ — СТАТИСТИКА\n`;
  c += `  Тема: Преобразование буквенных выражений,\n`;
  c += `        раскрытие скобок и приведение подобных\n`;
  c += `  Класс: 6\n`;
  c += `========================================\n\n`;
  c += `УЧЕНИК\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Начало:       ${formatDateTime(startTime)}\n`;
  c += `  Окончание:    ${formatDateTime(endTime)}\n`;
  c += `  Длительность: ${formatTime(elapsedSec)}\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nЗадание ${i + 1} [${a.topic}]:\n`;
    c += `  ${a.question}\n`;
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

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все ответы верные! Ты отлично владеешь преобразованием буквенных выражений.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори правила раскрытия скобок.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить правила раскрытия скобок и приведения подобных.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию и попробуй ещё раз. У тебя всё получится!'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задание ${i + 1} <span style="color:#718096; font-size:12px;">(${a.topic})</span></span>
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
        <div><strong>Начало работы:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Окончание:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Время выполнения:</strong> ${formatTime(elapsedSec)}</div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
      </div>
      <div class="result-details">${details}</div>
      <div class="success-notice">
        <strong>✅ Файл со статистикой автоматически сформирован и скачан!</strong>
        Имя файла: <strong>${fileName}</strong><br><br>
        📌 <strong>Загрузи файл в общую папку Облака Mail.ru:</strong><br>
        1. Открой <a href="https://cloud.mail.ru/public/i5Pb/rSJ6bCG6b" target="_blank">общую папку в Облаке Mail.ru</a><br>
        2. Нажми кнопку «Загрузить» и выбери скачанный файл <strong>${fileName}</strong><br>
        3. Файл будет сохранён в общей папке.
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="downloadAgainBtn">📥 Скачать файл ещё раз</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз</button>
      </div>
    </div>
  `;

  document.getElementById('downloadAgainBtn').addEventListener('click', downloadResultFile);
  document.getElementById('restartBtn').addEventListener('click', () => {
    showRegistration();
  });
}

// ============ СТАРТ ============
showRegistration();
</script>
</body>
</html>
