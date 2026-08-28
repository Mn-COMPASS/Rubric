<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Everyday Leadership Moves: A Self-Audit</title>
<style>
  *{box-sizing:border-box}
  body{margin:0;padding:20px;font-family:'Brandon Text','Brandon Grotesque',Calibri,'Segoe UI',Lato,Helvetica,Arial,sans-serif;color:#53565A;background:#fff}
  .wrap{max-width:800px;margin:0 auto}
  h1{font-size:22px;color:#003865;margin:0 0 8px;line-height:1.3}
  .lede{font-size:16px;line-height:1.6;margin:0 0 24px}
  .domain{margin:0 0 28px}
  .dlabel{font-size:13px;font-weight:bold;letter-spacing:2px;text-transform:uppercase;color:#8D3F2B;margin:0 0 6px}
  h2{font-size:19px;color:#003865;margin:0 0 12px;line-height:1.3}
  table{width:100%;border-collapse:collapse;border:1px solid #CCD7E0}
  th{background:#003865;color:#fff;font-size:12px;letter-spacing:1px;text-transform:uppercase;padding:11px 14px;text-align:left}
  th.sc{text-align:center;width:16%}
  td{font-size:16px;line-height:1.55;color:#53565A;border-bottom:1px solid #CCD7E0;padding:0}
  tr:nth-child(even) td{background:#F7F7F6}
  .stmt{padding:14px 16px}
  td.opt{border-left:1px solid #CCD7E0;padding:0;text-align:center}
  td.opt label{display:flex;align-items:center;justify-content:center;min-height:52px;cursor:pointer;font-size:24px;line-height:1;color:#8D3F2B;-webkit-user-select:none;user-select:none}
  td.opt label::before{content:"\2610"}
  td.opt input:checked+label::before{content:"\2611"}
  td.opt input{position:absolute;opacity:0;width:0;height:0}
  td.opt label:hover{background:#E6EBF0}
  td.opt input:focus-visible+label{outline:3px solid #003865;outline-offset:-3px}
  td.opt input:checked+label{background:#8D3F2B;color:#fff;font-weight:bold}
  .bar{display:flex;flex-wrap:wrap;gap:10px;margin:0 0 26px}
  button{font-family:inherit;font-size:15px;font-weight:bold;padding:10px 22px;border-radius:4px;cursor:pointer;border:1px solid #003865;background:#003865;color:#fff}
  button.ghost{background:#fff;color:#003865}
  button:disabled{opacity:.45;cursor:default}
  .gap{background:#E6EBF0;border-left:6px solid #003865;padding:20px 24px;margin:0 0 24px}
  .gap p{margin:0;font-size:16px;line-height:1.65}
  .gap .k{font-size:13px;font-weight:bold;letter-spacing:2px;text-transform:uppercase;color:#003865;margin:0 0 8px}
  .shift{margin:0 0 26px}
  .shift label{display:block;font-size:13px;font-weight:bold;letter-spacing:2px;text-transform:uppercase;color:#003865;margin:0 0 8px}
  textarea{width:100%;min-height:80px;font-family:inherit;font-size:16px;line-height:1.6;color:#53565A;padding:12px 14px;border:1px solid #CCD7E0;border-radius:0;resize:vertical}
  textarea:focus{outline:2px solid #003865;outline-offset:-2px}
  .status{font-size:14px;color:#53565A;margin:0 0 20px}
  .note{font-size:14px;line-height:1.6;color:#53565A;background:#F1F8E7;border-left:6px solid #78BE21;padding:16px 20px;margin:0}
  .printonly{display:none}
  @media print{
    body{padding:0}
    .bar,.note,.hideprint{display:none!important}
    .printonly{display:block}
    td.opt label{min-height:36px;font-size:20px;color:#000}
    td.opt input:checked+label{background:#fff;color:#000;font-weight:bold}
    .domain{page-break-inside:avoid}
    h1{font-size:20px}
  }
</style>
</head>
<body>
<div class="wrap">
  <h1>Everyday Leadership Moves: A Self-Audit</h1>
  <p class="lede">Rate each statement honestly rather than aspirationally. Nothing is submitted or collected. Your ratings stay in this browser on this device.</p>

  <div class="bar hideprint">
    <button type="button" id="dl">Download my answers</button>
    <button type="button" class="ghost" id="pr">Print a clean rubric</button>
    <button type="button" class="ghost" id="er">Erase my answers</button>
  </div>

  <p class="status" id="status" role="status">Nothing rated yet.</p>

  <div id="domains"></div>

  <div class="gap">
    <p class="k">Find Your Gap</p>
    <p id="gaptext">Rate all nine statements and your widest gap will appear here.</p>
  </div>

  <div class="shift">
    <label for="shift">Name your one shift</label>
    <textarea id="shift" placeholder="In the domain where your gap is widest, what is the single move you will make differently this week? Not a goal, a move. Something a colleague could notice by Friday."></textarea>
  </div>

  <p class="note hideprint">This is private. Everything you enter stays in your own browser on this device. Use Download my answers if you would like a copy, and Erase my answers if you are on a shared computer.</p>
</div>

<script>
const DOMAINS = [
  ['Communication', [
    'Families hear from me before there is a problem, not only after one.',
    'I check who is missing from a conversation before I close it.',
    'Information goes out in the languages and formats families actually use.'
  ]],
  ['Decision-Making', [
    'People affected by a decision have a way to shape it before it is final.',
    'I can name whose interests a recent decision served, and whose it cost.',
    'When I reverse a decision, I say why out loud.'
  ]],
  ['Relationship-Building', [
    'I know something true about my staff beyond their job performance.',
    'Students who are not in trouble still have reasons to talk to me.',
    'I seek out the colleague most likely to disagree with me.'
  ]]
];
const SCALE = ['Not Yet', 'Sometimes', 'Consistently'];
const KEY = 'crsl-m2-selfaudit';

const host = document.getElementById('domains');
DOMAINS.forEach(([name, items], d) => {
  const sec = document.createElement('section');
  sec.className = 'domain';
  let rows = '';
  items.forEach((text, r) => {
    let opts = '';
    SCALE.forEach((sc, c) => {
      const id = 'r' + d + r + c;
      opts += '<td class="opt"><input type="radio" name="q' + d + r + '" id="' + id + '" value="' + c + '">' +
              '<label for="' + id + '">' +
              '<span class="sr" style="position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)">' + sc + '</span></label></td>';
    });
    rows += '<tr><td class="stmt">' + text + '</td>' + opts + '</tr>';
  });
  sec.innerHTML = '<p class="dlabel">Domain ' + (d + 1) + ' of 3</p><h2>' + name + '</h2>' +
    '<table><thead><tr><th scope="col">In my daily practice</th>' +
    SCALE.map(s => '<th scope="col" class="sc">' + s + '</th>').join('') +
    '</tr></thead><tbody>' + rows + '</tbody></table>';
  host.appendChild(sec);
});

function read() {
  const out = [];
  DOMAINS.forEach(([name, items], d) => {
    const scores = items.map((_, r) => {
      const el = document.querySelector('input[name="q' + d + r + '"]:checked');
      return el ? Number(el.value) : null;
    });
    out.push({ name: name, items: items, scores: scores });
  });
  return out;
}

function save() {
  const data = { answers: read().map(x => x.scores), shift: document.getElementById('shift').value };
  try { localStorage.setItem(KEY, JSON.stringify(data)); } catch (e) {}
}

function restore() {
  let data;
  try { data = JSON.parse(localStorage.getItem(KEY) || 'null'); } catch (e) { return; }
  if (!data) return;
  (data.answers || []).forEach((scores, d) => scores.forEach((v, r) => {
    if (v === null) return;
    const el = document.getElementById('r' + d + r + v);
    if (el) el.checked = true;
  }));
  if (data.shift) document.getElementById('shift').value = data.shift;
}

function update() {
  const data = read();
  const done = data.reduce((n, x) => n + x.scores.filter(v => v !== null).length, 0);
  document.getElementById('status').textContent =
    done === 9 ? 'All nine rated.' : done + ' of 9 rated.';
  document.getElementById('dl').disabled = done === 0;

  const gap = document.getElementById('gaptext');
  if (done < 9) {
    gap.textContent = 'Rate all nine statements and your widest gap will appear here.';
  } else {
    const totals = data.map(x => ({ name: x.name, sum: x.scores.reduce((a, b) => a + b, 0) }));
    const low = Math.min.apply(null, totals.map(t => t.sum));
    const names = totals.filter(t => t.sum === low).map(t => t.name);
    gap.textContent = names.length === 1
      ? 'Your lowest-rated domain is ' + names[0] + '. Now ask the harder question: is that also where the distance between what you believe and what you actually do is widest? That gap, not the score, is where your next shift belongs.'
      : 'Your lowest-rated domains are ' + names.join(' and ') + '. Ask which one holds the widest distance between what you believe and what you actually do. That gap, not the score, is where your next shift belongs.';
  }
  save();
}

document.addEventListener('change', update);
document.getElementById('shift').addEventListener('input', save);

document.getElementById('pr').addEventListener('click', () => window.print());

document.getElementById('er').addEventListener('click', () => {
  document.querySelectorAll('input[type=radio]').forEach(el => { el.checked = false; });
  document.getElementById('shift').value = '';
  try { localStorage.removeItem(KEY); } catch (e) {}
  update();
});

document.getElementById('dl').addEventListener('click', () => {
  const data = read();
  const lines = ['EVERYDAY LEADERSHIP MOVES: A SELF-AUDIT', ''];
  data.forEach(x => {
    lines.push(x.name.toUpperCase());
    x.items.forEach((t, i) => {
      const v = x.scores[i];
      lines.push('  [' + (v === null ? 'not rated' : SCALE[v]) + ']  ' + t);
    });
    lines.push('');
  });
  lines.push('MY ONE SHIFT');
  lines.push('  ' + (document.getElementById('shift').value.trim() || '(not yet written)'));
  lines.push('');
  const blob = new Blob([lines.join('\n')], { type: 'text/plain' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'leadership-self-audit.txt';
  a.click();
  URL.revokeObjectURL(a.href);
});

restore();
update();
</script>
</body>
</html>
