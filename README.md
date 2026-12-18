# 7th-grade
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
    line-height: 1.6;
    margin-bottom: 14px;
    font-weight: 500;
    color: #2d3748;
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
  .q-hint {
    font-size: 13px;
    color: #718096;
    margin-bottom: 16px;
    font-style: italic;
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
  .feedback .equation {
    display: inline-block;
    background: rgba(255,255,255,0.6);
    padding: 4px 10px;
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
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📊 Задачи на составление линейных уравнений</h1>
      <p>Рабочий лист • 7 класс • 10 задач</p>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задача 1 из 10</span>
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

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateQuestions() {
  const questions = [];

  // ---------- Q1: Два числа, одно больше другого ----------
  const diff1 = randInt(3, 12);
  const sum1 = randInt(3, 8) * 2 + diff1; // чтобы x был целым
  // x + (x + diff1) = sum1 → 2x = sum1 - diff1 → x = (sum1 - diff1)/2
  const x1 = (sum1 - diff1) / 2;
  questions.push({
    topic: 'Числа',
    text: `Сумма двух чисел равна ${sum1}. Одно из них на ${diff1} больше другого.`,
    task: `Найди меньшее число.`,
    hint: `Обозначь меньшее число за x, тогда большее — x + ${diff1}.`,
    correct: String(x1),
    equation: `x + (x + ${diff1}) = ${sum1}  →  2x = ${sum1 - diff1}  →  x = ${x1}`,
    explanation: `Пусть меньшее число — x, тогда большее — x + ${diff1}. Сумма: x + (x + ${diff1}) = ${sum1}. Решаем: 2x + ${diff1} = ${sum1}, 2x = ${sum1 - diff1}, x = ${x1}. Ответ: ${x1}.`
  });

  // ---------- Q2: Возраст ----------
  const ageNow2 = randInt(8, 14);
  const ageParent2 = ageNow2 + randInt(20, 30);
  const years2 = randInt(3, 8);
  // Через years2 лет: (ageNow2 + years2) и (ageParent2 + years2)
  // Задача: "Сейчас отец в K раз старше сына. Через N лет...". Упростим:
  // "Отцу сейчас X лет, сыну Y лет. Через сколько лет отец будет в K раз старше сына?"
  // Упростим задачу:
  const sonAge2 = randInt(6, 12);
  const fatherAge2 = sonAge2 + randInt(22, 28);
  const inYears2 = randInt(2, 6);
  const sonInYears = sonAge2 + inYears2;
  const fatherInYears = fatherAge2 + inYears2;
  // Во сколько раз: fatherInYears / sonInYears — должно быть целым
  // Подбираем:
  let sonA2 = randInt(4, 8);
  let yearsA2 = randInt(2, 6);
  let ratioA2 = randInt(2, 3);
  let fatherA2 = ratioA2 * (sonA2 + yearsA2) - yearsA2;
  if (fatherA2 - sonA2 < 18 || fatherA2 - sonA2 > 40) {
    sonA2 = 6; yearsA2 = 4; ratioA2 = 2; fatherA2 = 2 * 10 - 4 = 16; // нет, пересчитаем
    sonA2 = 8; yearsA2 = 4; ratioA2 = 2; fatherA2 = 2 * 12 - 4 = 20; // всё ещё мало
    sonA2 = 10; yearsA2 = 5; ratioA2 = 2; fatherA2 = 2 * 15 - 5 = 25; // нормально
  }
  // Задача: "Сыну сейчас 10 лет, отцу 25. Через сколько лет отец будет в 2 раза старше сына?"
  // (25 + x) = 2(10 + x) → 25 + x = 20 + 2x → x = 5
  const x2 = fatherA2 - 2 * sonA2;
  questions.push({
    topic: 'Возраст',
    text: `Сыну сейчас ${sonA2} лет, отцу — ${fatherA2} лет.`,
    task: `Через сколько лет отец будет вдвое старше сына?`,
    hint: `Обозначь число лет за x. Через x лет сыну будет (${sonA2} + x), отцу — (${fatherA2} + x).`,
    correct: String(x2),
    equation: `${fatherA2} + x = 2 · (${sonA2} + x)  →  x = ${x2}`,
    explanation: `Пусть через x лет. Тогда отцу будет ${fatherA2} + x, сыну — ${sonA2} + x. Уравнение: ${fatherA2} + x = 2(${sonA2} + x). Решаем: ${fatherA2} + x = ${2*sonA2} + 2x, x = ${fatherA2 - 2*sonA2}. Ответ: через ${x2} ${x2 === 1 ? 'год' : (x2 < 5 ? 'года' : 'лет')}.`
  });

  // ---------- Q3: Периметр треугольника ----------
  const side3 = randInt(4, 10);
  const mult3 = randInt(2, 3);
  const add3 = randInt(1, 5);
  // Стороны: x, kx, kx + a. Периметр P = x + kx + kx + a = (2k+1)x + a
  const P3 = (2 * mult3 + 1) * side3 + add3;
  questions.push({
    topic: 'Геометрия',
    text: `Периметр треугольника равен ${P3} см. Одна сторона равна x см, вторая — в ${mult3} раза больше первой, а третья на ${add3} см больше второй.`,
    task: `Найди длину первой стороны (в см).`,
    hint: `Запиши периметр: x + ${mult3}x + (${mult3}x + ${add3}) = ${P3}.`,
    correct: String(side3),
    equation: `x + ${mult3}x + (${mult3}x + ${add3}) = ${P3}  →  x = ${side3}`,
    explanation: `Стороны: x, ${mult3}x, ${mult3}x + ${add3}. Периметр: x + ${mult3}x + ${mult3}x + ${add3} = ${P3}. Получаем: ${2*mult3+1}x + ${add3} = ${P3}, ${2*mult3+1}x = ${P3 - add3}, x = ${side3} см.`
  });

  // ---------- Q4: Движение навстречу ----------
  const v4a = randInt(40, 80);
  const v4b = randInt(30, 70);
  const t4 = randInt(2, 5);
  const S4 = (v4a + v4b) * t4;
  questions.push({
    topic: 'Движение',
    text: `Из двух городов, расстояние между которыми ${S4} км, одновременно навстречу друг другу выехали два автомобиля. Скорость первого — ${v4a} км/ч, скорость второго — ${v4b} км/ч.`,
    task: `Через сколько часов они встретятся?`,
    hint: `Скорость сближения: ${v4a} + ${v4b} км/ч. Время = расстояние ÷ скорость сближения.`,
    correct: String(t4),
    equation: `(${v4a} + ${v4b}) · x = ${S4}  →  x = ${t4}`,
    explanation: `Пусть через x часов. Первый проедет ${v4a}x км, второй — ${v4b}x км. Вместе: ${v4a}x + ${v4b}x = ${S4}. Получаем: ${v4a + v4b}x = ${S4}, x = ${t4} ч.`
  });

  // ---------- Q5: Покупки ----------
  const priceA5 = randInt(20, 80);
  const priceB5 = priceA5 + randInt(10, 40);
  const countA5 = randInt(2, 5);
  const countB5 = randInt(2, 5);
  const total5 = priceA5 * countA5 + priceB5 * countB5;
  // Задача: "Купили N штук по цене x и M штук по цене (x+a). Всего заплатили S. Найди x."
  // x*countA5 + (x+diff)*countB5 = total5
  // x*(countA5+countB5) + diff*countB5 = total5
  const diff5 = priceB5 - priceA5;
  const x5 = (total5 - diff5 * countB5) / (countA5 + countB5);
  // Переформулируем для ясности
  const totalCost5 = priceA5 * countA5 + priceB5 * countB5;
  questions.push({
    topic: 'Покупки',
    text: `Купили ${countA5} тетрадей по ${priceA5} рублей и ${countB5} тетрадей по ${priceB5} рублей.`,
    task: `Сколько всего рублей заплатили за покупку?`,
    hint: `Стоимость = цена × количество. Сложи две стоимости.`,
    correct: String(totalCost5),
    equation: `${priceA5} · ${countA5} + ${priceB5} · ${countB5} = ${totalCost5}`,
    explanation: `${countA5} тетрадей по ${priceA5} руб. = ${priceA5*countA5} руб. ${countB5} тетрадей по ${priceB5} руб. = ${priceB5*countB5} руб. Всего: ${priceA5*countA5} + ${priceB5*countB5} = ${totalCost5} руб.`
  });

  // ---------- Q6: Распределение (в двух корзинах) ----------
  const total6 = randInt(5, 15) * 4;
  const more6 = randInt(4, 12);
  const x6 = (total6 - more6) / 2;
  questions.push({
    topic: 'Распределение',
    text: `В двух корзинах ${total6} яблок. В первой корзине на ${more6} яблок больше, чем во второй.`,
    task: `Сколько яблок во второй корзине?`,
    hint: `Обозначь количество яблок во второй корзине за x, тогда в первой — x + ${more6}.`,
    correct: String(x6),
    equation: `x + (x + ${more6}) = ${total6}  →  x = ${x6}`,
    explanation: `Пусть во второй корзине x яблок, тогда в первой — x + ${more6}. Всего: x + (x + ${more6}) = ${total6}. Решаем: 2x + ${more6} = ${total6}, 2x = ${total6 - more6}, x = ${x6}.`
  });

  // ---------- Q7: Движение по реке ----------
  const ownSpeed7 = randInt(12, 20);
  const riverSpeed7 = randInt(2, 4);
  const tDown7 = randInt(2, 4);
  const tUp7 = randInt(3, 6);
  const distDown7 = (ownSpeed7 + riverSpeed7) * tDown7;
  const distUp7 = (ownSpeed7 - riverSpeed7) * tUp7;
  // Задача: "Лодка плыла по течению t1 часов и против t2 часов. Общее расстояние S. Найди собственную скорость."
  // v_по_теч = x + river, v_против = x - river
  // (x + river)*tDown + (x - river)*tUp = S
  // x*(tDown + tUp) + river*(tDown - tUp) = S
  const S7 = distDown7 + distUp7;
  const x7 = (S7 - riverSpeed7 * (tDown7 - tUp7)) / (tDown7 + tUp7);
  questions.push({
    topic: 'Движение по реке',
    text: `Лодка плыла ${tDown7} ч по течению реки и ${tUp7} ч против течения. Всего она прошла ${S7} км. Скорость течения — ${riverSpeed7} км/ч.`,
    task: `Найди собственную скорость лодки (в км/ч).`,
    hint: `Скорость по течению: x + ${riverSpeed7}, против течения: x − ${riverSpeed7}.`,
    correct: String(x7),
    equation: `(${tDown7})(x + ${riverSpeed7}) + (${tUp7})(x − ${riverSpeed7}) = ${S7}  →  x = ${x7}`,
    explanation: `Пусть собственная скорость x. По течению: (x+${riverSpeed7})·${tDown7}, против: (x−${riverSpeed7})·${tUp7}. Уравнение: ${tDown7}(x+${riverSpeed7}) + ${tUp7}(x−${riverSpeed7}) = ${S7}. Раскрываем: ${tDown7}x + ${tDown7*riverSpeed7} + ${tUp7}x − ${tUp7*riverSpeed7} = ${S7}. Получаем: ${tDown7+tUp7}x + ${tDown7*riverSpeed7 - tUp7*riverSpeed7} = ${S7}, x = ${x7} км/ч.`
  });

  // ---------- Q8: Книга / страницы ----------
  const pagesDay1_8 = randInt(20, 50);
  const mult8 = randInt(2, 3);
  const add8 = randInt(5, 15);
  const pagesDay2_8 = pagesDay1_8 * mult8;
  const pagesDay3_8 = pagesDay2_8 + add8;
  const totalPages8 = pagesDay1_8 + pagesDay2_8 + pagesDay3_8;
  questions.push({
    topic: 'Книга',
    text: `Ученик прочитал книгу за 3 дня. В первый день он прочитал в ${mult8} раз меньше, чем во второй, а в третий — на ${add8} страниц больше, чем во второй. Всего в книге ${totalPages8} страниц.`,
    task: `Сколько страниц ученик прочитал в первый день?`,
    hint: `Обозначь страницы первого дня за x. Второй день — ${mult8}x, третий — ${mult8}x + ${add8}.`,
    correct: String(pagesDay1_8),
    equation: `x + ${mult8}x + (${mult8}x + ${add8}) = ${totalPages8}  →  x = ${pagesDay1_8}`,
    explanation: `Пусть в первый день x страниц, во второй — ${mult8}x, в третий — ${mult8}x + ${add8}. Всего: x + ${mult8}x + ${mult8}x + ${add8} = ${totalPages8}. Получаем: ${1+2*mult8}x + ${add8} = ${totalPages8}, ${1+2*mult8}x = ${totalPages8 - add8}, x = ${pagesDay1_8}.`
  });

  // ---------- Q9: Работа двух рабочих ----------
  const detailA9 = randInt(3, 7);
  const detailB9 = detailA9 + randInt(2, 5);
  const hours9 = randInt(4, 8);
  const total9 = (detailA9 + detailB9) * hours9;
  questions.push({
    topic: 'Работа',
    text: `Два рабочего за ${hours9} часов вместе изготовили ${total9} деталей. Первый рабочий за час делает ${detailA9} деталей.`,
    task: `Сколько деталей в час делает второй рабочий?`,
    hint: `Обозначь производительность второго рабочего за x. За ${hours9} ч первый сделал ${detailA9}·${hours9}, второй — ${hours9}x.`,
    correct: String(detailB9),
    equation: `${detailA9} · ${hours9} + x · ${hours9} = ${total9}  →  x = ${detailB9}`,
    explanation: `Пусть второй делает x деталей в час. За ${hours9} ч первый сделал ${detailA9}·${hours9} = ${detailA9*hours9} деталей, второй — ${hours9}x. Всего: ${detailA9*hours9} + ${hours9}x = ${total9}. Решаем: ${hours9}x = ${total9 - detailA9*hours9}, x = ${detailB9} дет./ч.`
  });

  // ---------- Q10: Проценты / части ----------
  // В двух бочках вода. В первой — x л, во второй — в K раз больше. После того как из первой отлили N л, а во вторую добавили M л, воды стало поровну.
  const x10 = randInt(10, 30);
  const k10 = randInt(2, 3);
  const y10 = k10 * x10;
  const poured10 = randInt(2, 6);
  const added10 = randInt(2, 6);
  // x - poured = y + added — должно быть равенство
  // x - poured = kx + added → x - kx = poured + added → x(1-k) = poured + added
  // Это отрицательно. Переформулируем:
  // "В двух бочках было x и y литров. Из первой отлили N, во вторую добавили M, стало поровну."
  // x - N = y + M → x - y = N + M
  // Пусть x = y + (N+M). Возьмём y = randInt(15, 40), N = randInt(5, 15), M = randInt(3, 10)
  const y10f = randInt(15, 40);
  const N10 = randInt(5, 15);
  const M10 = randInt(3, 10);
  const x10f = y10f + N10 + M10;
  questions.push({
    topic: 'Части',
    text: `В двух бочках было ${x10f} л и ${y10f} л воды. Из первой бочки отлили ${N10} л, а во вторую добавили ${M10} л.`,
    task: `Сколько литров воды стало в каждой бочке?`,
    hint: `В первой стало: ${x10f} − ${N10}, во второй: ${y10f} + ${M10}.`,
    correct: String(x10f - N10),
    equation: `${x10f} − ${N10} = ${y10f} + ${M10} = ${x10f - N10}`,
    explanation: `В первой бочке стало: ${x10f} − ${N10} = ${x10f - N10} л. Во второй: ${y10f} + ${M10} = ${y10f + M10} л. Проверка: ${x10f - N10} = ${y10f + M10} ✓. Ответ: ${x10f - N10} л.`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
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
        ⚠️ Тебе предстоит решить <strong>10 задач</strong> на составление линейных уравнений. Отвечай только числом (без единиц измерения). После завершения файл со статистикой будет <strong>автоматически скачан</strong> на твоё устройство.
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
  document.getElementById('progressText').textContent = `Задача ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задача ${current + 1}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-task">🎯 ${q.task}</div>`;

  if (q.hint) html += `<div class="q-hint">💡 ${q.hint}</div>`;

  html += `<input type="text" class="input-answer" id="userInput" placeholder="Введи числовой ответ..." autocomplete="off">
    <div class="input-hint">Запиши только число (без единиц измерения).</div>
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

  // Принимаем ответ как число, сравниваем
  const isCorrect = userAnswer === q.correct || parseFloat(userAnswer) === parseFloat(q.correct);

  if (isCorrect) score++;
  input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
  input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';

  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    question: `${q.text} ${q.task}`,
    topic: q.topic,
    equation: q.equation
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect ? `Твой ответ: ${userAnswer}. Правильный ответ: <strong>${q.correct}</strong>.<br>` : ''}
    <div class="equation">${q.equation}</div><br>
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
  c += `  Тема: Задачи на составление линейных уравнений\n`;
  c += `  Класс: 7\n`;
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
    c += `\nЗадача ${i + 1} [${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Уравнение: ${a.equation}\n`;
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
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задачи решены верно! Ты отлично умеешь составлять и решать линейные уравнения.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо владеешь методом составления уравнений. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори оформление уравнений по условию задачи.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить этапы решения текстовых задач: обозначение x, составление уравнения, решение.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию о линейных уравнениях и попробуй ещё раз.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задача ${i + 1} <span style="color:#718096; font-size:12px;">(${a.topic})</span></span>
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
    showRegistration();
  });
}

// ============ СТАРТ ============
showRegistration();
</script>
</body>
</html>
