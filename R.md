<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tally &amp; Co. – Bookkeeping for small businesses</title>
<meta name="description" content="Monthly bookkeeping, payroll and tax prep for small businesses. Clear books by the 5th of every month.">
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>📒</text></svg>">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700;12..96,800&family=Public+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#F2F5F0; --ink:#1B2A2F; --green:#1F4D45; --gold:#F2B134; --line:#C9D3CC; --muted:#4E6068; --white:#fff;
  --display:'Bricolage Grotesque','Helvetica Neue',Arial,sans-serif;
  --body:'Public Sans','Helvetica Neue',Arial,sans-serif;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.0625rem/1.6 var(--body)}
a{color:inherit}
:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
.wrap{max-width:1080px;margin:0 auto;padding:0 24px}
h1,h2,h3{font-family:var(--display);line-height:1.05;margin:0;letter-spacing:-.02em}
h1{font-size:clamp(2.6rem,7vw,5rem);font-weight:800}
h2{font-size:clamp(1.8rem,4vw,2.6rem);font-weight:700;margin-bottom:12px}
h3{font-size:1.35rem;font-weight:700}
p{margin:0 0 1em;max-width:62ch}

header{padding:20px 0}
header .wrap{display:flex;justify-content:space-between;align-items:center;gap:16px}
.logo{font:800 1.35rem var(--display);text-decoration:none;letter-spacing:-.02em}
nav a{margin-left:22px;text-decoration:none;font-weight:500}
nav a:hover{text-decoration:underline;text-decoration-color:var(--gold);text-underline-offset:6px;text-decoration-thickness:3px}
.btn{display:inline-block;background:var(--green);color:var(--white);padding:14px 26px;border-radius:6px;font-weight:600;text-decoration:none;border:0;font:600 1rem var(--body);cursor:pointer}
.btn:hover{background:var(--ink)}
.btn.gold{background:var(--gold);color:var(--ink)}
.btn.gold:hover{background:#ffc552}

.hero{padding:56px 0 88px}
.hero .wrap{display:grid;grid-template-columns:1.15fr .85fr;gap:56px;align-items:center}
.hero p.lead{font-size:1.25rem;margin:24px 0 32px;color:var(--muted)}

/* the memorable element: a month-end close sheet */
.sheet{background:var(--white);border:2px solid var(--ink);border-radius:4px;padding:26px;box-shadow:10px 10px 0 var(--gold);transform:rotate(1.5deg)}
.sheet h3{font-size:1.1rem;margin-bottom:16px;display:flex;justify-content:space-between}
.sheet ul{list-style:none;margin:0;padding:0}
.sheet li{display:flex;justify-content:space-between;gap:12px;padding:11px 0;border-top:1px solid var(--line);font-size:.98rem}
.sheet li::before{content:"✓";color:var(--green);font-weight:700;margin-right:10px}
.sheet li span{flex:1}
.sheet li b{font-variant-numeric:tabular-nums}
.sheet .total{border-top:2px solid var(--ink);margin-top:6px;padding-top:14px;display:flex;justify-content:space-between;font:700 1.1rem var(--display)}

section{padding:80px 0}
.band{background:var(--green);color:var(--white)}
.band p{color:#D4E2DC}

.services{margin-top:36px;border-top:2px solid var(--ink)}
.row{display:grid;grid-template-columns:260px 1fr;gap:32px;padding:26px 0;border-bottom:1px solid var(--line)}
.row p{margin:0;color:var(--muted)}

ol.steps{list-style:none;margin:40px 0 0;padding:0;display:grid;grid-template-columns:repeat(3,1fr);gap:32px;counter-reset:s}
ol.steps li{counter-increment:s;border-top:3px solid var(--gold);padding-top:18px}
ol.steps li::before{content:"Step " counter(s);display:block;font-weight:600;color:var(--gold);margin-bottom:6px}
ol.steps h3{color:var(--white);margin-bottom:8px}
ol.steps p{margin:0}

.plans{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;margin-top:36px}
.plan{border:2px solid var(--ink);border-radius:4px;padding:28px;background:var(--white);display:flex;flex-direction:column}
.plan.pick{background:var(--ink);color:var(--white)}
.plan .price{font:800 2.6rem var(--display);margin:10px 0 2px}
.plan .price small{font:500 1rem var(--body)}
.plan ul{padding-left:20px;margin:18px 0 26px;flex:1}
.plan li{margin-bottom:6px}
.plan .btn{text-align:center}

.contact .wrap{display:grid;grid-template-columns:1fr 1fr;gap:56px}
form{display:grid;gap:16px}
label{font-weight:600;display:grid;gap:6px}
input,textarea{font:inherit;padding:12px 14px;border:2px solid var(--ink);border-radius:4px;background:var(--white);color:var(--ink)}
textarea{min-height:130px;resize:vertical}
footer{padding:32px 0;border-top:1px solid var(--line);color:var(--muted);font-size:.95rem}
footer .wrap{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px}

@media (max-width:820px){
  .hero .wrap,.contact .wrap,.plans,ol.steps{grid-template-columns:1fr}
  .row{grid-template-columns:1fr;gap:6px}
  nav a:not(.btn){display:none}
  .sheet{transform:none}
}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>

<header>
  <div class="wrap">
    <a class="logo" href="#top">Tally &amp; Co.</a>
    <nav aria-label="Main">
      <a href="#services">Services</a>
      <a href="#pricing">Pricing</a>
      <a class="btn" href="#contact">Book a call</a>
    </nav>
  </div>
</header>

<main id="top">
  <div class="hero">
    <div class="wrap">
      <div>
        <h1>Your books, closed by the 5th.</h1>
        <p class="lead">We handle bookkeeping, payroll and tax prep for small businesses, so you always know where the money went last month.</p>
        <a class="btn gold" href="#contact">Book a free 20-minute call</a>
      </div>
      <aside class="sheet" aria-label="Example month-end summary">
        <h3><span>June close</span><span>Done</span></h3>
        <ul>
          <li><span>Bank accounts reconciled</span><b>4 of 4</b></li>
          <li><span>Invoices matched</span><b>126</b></li>
          <li><span>Receipts filed</span><b>212</b></li>
          <li><span>Payroll posted</span><b>12 staff</b></li>
        </ul>
        <div class="total"><span>Profit this month</span><span>$18,420</span></div>
      </aside>
    </div>
  </div>

  <section id="services" aria-labelledby="s-h">
    <div class="wrap">
      <h2 id="s-h">What we take off your plate</h2>
      <p>Pick one service or all of them. Everything runs in the accounting software you already use.</p>
      <div class="services">
        <div class="row"><h3>Monthly bookkeeping</h3><p>Every transaction categorised and reconciled, with a one-page summary of income, costs and cash.</p></div>
        <div class="row"><h3>Payroll</h3><p>Salaries, payslips and statutory deductions paid on time, every pay period.</p></div>
        <div class="row"><h3>Tax preparation</h3><p>Returns filed before the deadline, with a clear list of what you owe and when.</p></div>
        <div class="row"><h3>Cleanup projects</h3><p>Behind on your books? We catch up the backlog and hand you a clean starting point.</p></div>
      </div>
    </div>
  </section>

  <section class="band" aria-labelledby="h-h">
    <div class="wrap">
      <h2 id="h-h">How it works</h2>
      <p>Most clients are fully set up within a week.</p>
      <ol class="steps">
        <li><h3>Connect</h3><p>Give us read-only access to your bank and accounting software.</p></li>
        <li><h3>Hand over</h3><p>Send receipts and invoices by photo or email. We do the rest.</p></li>
        <li><h3>Review</h3><p>Get your summary by the 5th and ask us anything about it.</p></li>
      </ol>
    </div>
  </section>

  <section id="pricing" aria-labelledby="p-h">
    <div class="wrap">
      <h2 id="p-h">Simple monthly pricing</h2>
      <p>No setup fees. Cancel any time with 30 days' notice.</p>
      <div class="plans">
        <div class="plan">
          <h3>Starter</h3>
          <div class="price">$199<small> /month</small></div>
          <p>For sole traders and new businesses.</p>
          <ul><li>Up to 100 transactions</li><li>Monthly summary</li><li>Email support</li></ul>
          <a class="btn" href="#contact">Choose Starter</a>
        </div>
        <div class="plan pick">
          <h3>Growth</h3>
          <div class="price">$449<small> /month</small></div>
          <p>For teams with staff and steady sales.</p>
          <ul><li>Up to 500 transactions</li><li>Payroll for 10 staff</li><li>Quarterly tax prep</li></ul>
          <a class="btn gold" href="#contact">Choose Growth</a>
        </div>
        <div class="plan">
          <h3>Full service</h3>
          <div class="price">$899<small> /month</small></div>
          <p>For businesses that want a finance team.</p>
          <ul><li>Unlimited transactions</li><li>Payroll for 30 staff</li><li>Monthly strategy call</li></ul>
          <a class="btn" href="#contact">Choose Full service</a>
        </div>
      </div>
    </div>
  </section>

  <section id="contact" class="contact" style="background:#E6ECE5" aria-labelledby="c-h">
    <div class="wrap">
      <div>
        <h2 id="c-h">Book a free call</h2>
        <p>Tell us about your business and we will reply within one working day.</p>
        <p><strong>hello@example.com</strong><br>+1 555 010 0199<br>Mon–Fri, 8am–5pm</p>
      </div>
      <!-- Replace the mailto action with your form handler when you have one -->
      <form action="mailto:hello@example.com" method="post" enctype="text/plain">
        <label>Your name<input name="name" required autocomplete="name"></label>
        <label>Email<input type="email" name="email" required autocomplete="email"></label>
        <label>How can we help?<textarea name="message" required></textarea></label>
        <button class="btn" type="submit">Send message</button>
      </form>
    </div>
  </section>
</main>

<footer>
  <div class="wrap">
    <span>&copy; <span id="y">2026</span> Tally &amp; Co.</span>
    <span>Bookkeeping for small businesses</span>
  </div>
</footer>
<script>document.getElementById('y').textContent=new Date().getFullYear()</script>
</body>
</html>
