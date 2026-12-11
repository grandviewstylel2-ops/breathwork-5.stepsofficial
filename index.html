<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Breathwork</title>
<style>
  body {
    margin: 0; min-height: 100vh;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    background: #1d2614; color: #f3e7b5; font-family: Georgia, serif;
  }
  #stage {
    width: 320px; height: 320px; position: relative;
    display: flex; align-items: center; justify-content: center;
  }
  #ring {
    position: absolute; inset: 0; border-radius: 50%;
    border: 6px solid #c9a227; box-sizing: border-box;
    background: radial-gradient(circle, #3b4a1f 0%, #263315 70%);
  }
  #orb {
    width: 200px; height: 200px; border-radius: 50%;
    background: radial-gradient(circle, #f2f7c4, #8fa052);
    box-shadow: 0 0 40px #e8eeb0; opacity: 0.85;
    transform: scale(0.35);
  }
  #label { font-size: 34px; letter-spacing: 2px; margin-top: 28px; text-transform: uppercase; text-align: center; min-height: 40px; }
  #sub   { font-size: 18px; opacity: 0.8; margin-top: 6px; min-height: 24px; text-align: center; }
  #count { font-size: 56px; margin-top: 10px; font-variant-numeric: tabular-nums; }
  button {
    margin-top: 24px; padding: 12px 30px; font-size: 18px;
    background: #c9a227; color: #1d2614; border: none; border-radius: 30px; cursor: pointer;
  }
  #cycles { margin-top: 12px; opacity: 0.7; }
</style>
</head>
<body>

<div id="stage">
  <div id="ring"></div>
  <div id="orb"></div>
</div>
<div id="label">Ready</div>
<div id="sub">Press start, then breathe with the sound</div>
<div id="count"></div>
<button id="toggle">Start</button>
<div id="cycles">Cycles completed: 0</div>

<script>
const EMPTY = 0.35;   // orb size when lungs are empty
const FULL  = 1.0;    // orb size when lungs are full
const HALF  = 0.8;    // size after the first 3-second inhale

const PHASES = [
  { label: 'Breathe in',        sub: '3 seconds',              dur: 3, from: EMPTY, to: HALF,  sound: () => breath('in', 3, 0.35) },
  { label: 'Another breath in', sub: 'Top-up',                 dur: 1, from: HALF,  to: FULL,  sound: () => breath('sniff', 1, 0.25) },
  { label: 'Hold',              sub: 'Lungs full — 3 seconds', dur: 3, from: FULL,  to: FULL,  sound: () => {} },
  { label: 'Breathe out',       sub: '6 seconds',              dur: 6, from: FULL,  to: EMPTY, sound: () => breath('out', 6, 0.3) },
  { label: 'Hold',              sub: 'No air — 5 seconds',     dur: 5, from: EMPTY, to: EMPTY, sound: () => {} }
];

const orb = document.getElementById('orb');
const label = document.getElementById('label');
const sub = document.getElementById('sub');
const count = document.getElementById('count');
const cyclesEl = document.getElementById('cycles');
const btn = document.getElementById('toggle');

let ctx = null, running = false, idx = 0, phaseStart = 0, cycles = 0, raf = null, noiseBuf = null;

// Two seconds of random noise, created once and looped
function getNoise() {
  if (!noiseBuf) {
    noiseBuf = ctx.createBuffer(1, ctx.sampleRate * 2, ctx.sampleRate);
    const d = noiseBuf.getChannelData(0);
    for (let i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1;
  }
  return noiseBuf;
}

// Breath sound: filtered noise shaped into a breath
// type: 'in' (long inhale), 'out' (long exhale), 'sniff' (quick top-up)
function breath(type, dur, vol) {
  const t = ctx.currentTime;

  const src = ctx.createBufferSource();
  src.buffer = getNoise();
  src.loop = true;

  // Bandpass filter: pitch rises as air is drawn in, falls as it leaves
  const filter = ctx.createBiquadFilter();
  filter.type = 'bandpass';
  filter.Q.value = 0.8;
  const [f1, f2] = type === 'out' ? [1400, 450]
                 : type === 'sniff' ? [900, 1800]
                 : [500, 1500];
  filter.frequency.setValueAtTime(f1, t);
  filter.frequency.linearRampToValueAtTime(f2, t + dur);

  // Loudness envelope: inhales peak late, exhales peak early, sniffs peak in the middle
  const k = type === 'out' ? 0.6 : type === 'sniff' ? 1 : 1.5;
  const N = 200;
  const curve = new Float32Array(N);
  for (let i = 0; i < N; i++) {
    const x = i / (N - 1);
    curve[i] = vol * Math.sin(Math.PI * Math.pow(x, k));
  }

  const gain = ctx.createGain();
  gain.gain.setValueCurveAtTime(curve, t, dur);

  src.connect(filter).connect(gain).connect(ctx.destination);
  src.start(t);
  src.stop(t + dur + 0.05);
}

const ease = t => t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2;

function startPhase(i, now) {
  idx = i;
  phaseStart = now;
  const p = PHASES[i];
  label.textContent = p.label;
  sub.textContent = p.sub;
  p.sound();
}

function frame(now) {
  if (!running) return;
  const p = PHASES[idx];
  const elapsed = (now - phaseStart) / 1000;
  const t = Math.min(1, elapsed / p.dur);

  const level = p.from + (p.to - p.from) * ease(t);
  orb.style.transform = `scale(${level})`;
  count.textContent = Math.max(0, Math.ceil(p.dur - elapsed));

  if (t >= 1) {
    const next = (idx + 1) % PHASES.length;
    if (next === 0) {
      cycles++;
      cyclesEl.textContent = `Cycles completed: ${cycles}`;
    }
    startPhase(next, now);
  }
  raf = requestAnimationFrame(frame);
}

btn.addEventListener('click', () => {
  if (!running) {
    ctx = new (window.AudioContext || window.webkitAudioContext)();
    noiseBuf = null;
    running = true;
    btn.textContent = 'Stop';
    idx = 0;
    startPhase(0, performance.now());
    raf = requestAnimationFrame(frame);
  } else {
    running = false;
    cancelAnimationFrame(raf);
    ctx.close();
    ctx = null;
    btn.textContent = 'Start';
    label.textContent = 'Ready';
    sub.textContent = 'Press start, then breathe with the sound';
    count.textContent = '';
    orb.style.transform = `scale(${EMPTY})`;
  }
});
</script>
</body>
</html>
