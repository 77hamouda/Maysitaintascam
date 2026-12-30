<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>For Mays — A Gift Card</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&family=DM+Sans:ital,opsz,wght@0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; font-family: "DM Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; background: #F4F2EF; color: #1C191A; }
    body { background: #F4F2EF; color: #1C191A; line-height: 1.5; -webkit-font-smoothing: antialiased; }
    .serif { font-family: "Cormorant Garamond", Georgia, serif; }
    .serif-italic { font-family: "Cormorant Garamond", Georgia, serif; font-style: italic; }
    .container { max-width: 1120px; margin: 0 auto; padding: 0 24px; }
    .narrow { max-width: 860px; margin: 0 auto; padding: 0 24px; }

    header { position: sticky; top: 0; z-index: 30; border-bottom: 1px solid rgba(218, 212, 206, 0.85); background: rgba(244, 242, 239, 0.95); backdrop-filter: blur(6px); }
    .header-inner { display: flex; align-items: center; justify-content: space-between; gap: 24px; padding: 16px 24px; max-width: 1120px; margin: 0 auto; }
    .brand { font-family: "Cormorant Garamond", Georgia, serif; font-size: 24px; font-weight: 600; color: #1C191A; text-decoration: none; white-space: nowrap; }
    nav { display: flex; align-items: center; gap: 26px; }
    nav a { font-size: 14px; color: #5A5254; text-decoration: none; white-space: nowrap; }
    nav a:hover { color: #1C191A; text-decoration: underline; text-underline-offset: 4px; }

    .btn-primary { cursor: pointer; border: none; border-radius: 2px; background: #6D1A2B; color: #FAF8F6; font-family: inherit; font-size: 14px; font-weight: 500; padding: 10px 22px; white-space: nowrap; transition: background 200ms ease; }
    .btn-primary:hover { background: #541320; }
    .btn-dark { display: inline-flex; align-items: center; gap: 8px; cursor: pointer; border: none; border-radius: 2px; background: #1C191A; color: #FAF8F6; font-family: inherit; font-size: 14px; font-weight: 500; padding: 10px 20px; text-decoration: none; white-space: nowrap; }
    .btn-dark:hover { background: #6D1A2B; }
    .btn-ghost { cursor: pointer; border: none; background: transparent; color: #5A5254; font-family: inherit; font-size: 14px; padding: 8px; white-space: nowrap; }
    .btn-ghost:hover { color: #1C191A; text-decoration: underline; text-underline-offset: 4px; }
    .btn-outline-light { cursor: pointer; border: 1px solid #4B4345; border-radius: 2px; background: transparent; color: #E4DFDC; font-family: inherit; font-size: 14px; padding: 12px 24px; white-space: nowrap; }
    .btn-outline-light:hover { border-color: #FAF8F6; color: #FAF8F6; }

    .hero { padding: 64px 0 92px; }
    .hero-inner { max-width: 720px; margin: 0 auto; text-align: center; }
    .kicker { font-size: 12px; font-weight: 500; letter-spacing: 0.18em; color: #6D1A2B; }
    h1 { margin-top: 16px; font-family: "Cormorant Garamond", Georgia, serif; font-size: clamp(2.5rem, 5vw, 4.1rem); font-weight: 500; line-height: 1.06; color: #1C191A; text-wrap: balance; }
    .lead { margin: 18px auto 0; max-width: 560px; font-size: 16px; line-height: 1.65; color: #5A5254; }

    .envelope-wrap { max-width: 560px; width: 100%; margin: 44px auto 0; text-align: left; }
    .letter-slip { display: none; width: 92%; margin: 0 auto 16px; border: 1px solid #DAD4CE; border-radius: 2px; background: #FFFFFF; padding: 28px 32px; box-shadow: 0 12px 36px -18px rgba(28, 25, 26, 0.22); }
    .envelope-open .letter-slip { display: block; animation: riseIn 500ms cubic-bezier(0.16, 1, 0.3, 1) forwards; }
    @keyframes riseIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
    .slip-head { border-bottom: 1px solid #EAE6E1; padding-bottom: 14px; }
    .meta { font-size: 12px; color: #6E6567; }
    .slip-body { margin-top: 14px; font-size: 15px; line-height: 1.65; color: #463F41; }
    .slip-actions { margin-top: 20px; display: flex; flex-wrap: wrap; align-items: center; gap: 14px; }

    .envelope-box { position: relative; overflow: hidden; border: 1px solid #D4CCC4; border-radius: 2px; background: #ECE7E1; box-shadow: 0 18px 40px -24px rgba(28, 25, 26, 0.28); min-height: 270px; display: flex; align-items: center; justify-content: center; text-align: center; padding: 48px 24px; }
    .envelope-flap { position: absolute; inset: 0 0 auto 0; width: 100%; height: 56%; pointer-events: none; transform-origin: top center; transition: transform 650ms cubic-bezier(0.16, 1, 0.3, 1), opacity 400ms ease; }
    .envelope-open .envelope-flap { transform: perspective(1100px) rotateX(176deg); opacity: 0.4; }
    .envelope-lines { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; opacity: 0.7; }
    .seal-area { position: relative; z-index: 2; display: flex; flex-direction: column; align-items: center; gap: 16px; padding-top: 20px; }
    .envelope-open .seal-closed { display: none; }
    .seal-opened { display: none; position: relative; z-index: 2; padding-top: 24px; }
    .envelope-open .seal-opened { display: block; }
    .wax-seal { width: 82px; height: 82px; border-radius: 999px; border: none; cursor: pointer; background: #6D1A2B; color: #FAF5F0; display: flex; align-items: center; justify-content: center; box-shadow: 0 10px 24px -6px rgba(109, 26, 43, 0.65), inset 0 2px 4px rgba(255, 255, 255, 0.22), inset 0 -3px 6px rgba(40, 8, 15, 0.45); transition: transform 220ms cubic-bezier(0.16, 1, 0.3, 1), background 200ms ease; }
    .wax-seal:hover { transform: scale(1.06); background: #5B1423; }
    .wax-inner { width: 56px; height: 56px; border-radius: 999px; border: 1px solid rgba(250, 245, 240, 0.38); display: flex; align-items: center; justify-content: center; font-family: "Cormorant Garamond", Georgia, serif; font-size: 32px; font-style: italic; }

    .letter-section { border-top: 1px solid #DAD4CE; background: #FAF8F5; padding: 88px 0; }
    .section-head { display: flex; justify-content: space-between; align-items: flex-end; gap: 16px; border-bottom: 1px solid #DAD4CE; padding-bottom: 22px; margin-bottom: 44px; flex-wrap: wrap; }
    h2.serif-title { font-family: "Cormorant Garamond", Georgia, serif; font-size: clamp(2rem, 3.8vw, 3rem); font-weight: 500; line-height: 1.12; color: #1C191A; }
    .paper-card { border: 1px solid #DAD4CE; border-radius: 2px; background: #FFFFFF; padding: 48px; max-width: 780px; margin: 0 auto; }
    .card-meta-row { display: flex; justify-content: space-between; flex-wrap: wrap; gap: 8px; border-bottom: 1px solid #EAE6E1; padding-bottom: 16px; font-size: 12px; color: #6E6567; }
    .prose { margin-top: 24px; font-size: 16px; line-height: 1.82; color: #352F31; }
    .prose p + p { margin-top: 20px; }
    .dropcap::first-letter { float: left; margin: 4px 12px 0 0; font-family: "Cormorant Garamond", Georgia, serif; font-size: 62px; font-weight: 500; line-height: 0.82; color: #6D1A2B; }
    .pull-line { font-family: "Cormorant Garamond", Georgia, serif; font-style: italic; font-size: 26px; line-height: 1.32; color: #1C191A; }
    .card-sign { margin-top: 38px; border-top: 1px solid #EAE6E1; padding-top: 22px; display: flex; justify-content: space-between; align-items: center; gap: 16px; flex-wrap: wrap; }

    .notes-wrap { margin-top: 64px; border-top: 1px solid #DAD4CE; padding-top: 48px; }
    .notes-head { display: flex; justify-content: space-between; align-items: flex-end; gap: 16px; margin-bottom: 28px; flex-wrap: wrap; }
    .notes-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
    .note-card { cursor: pointer; display: flex; flex-direction: column; justify-content: space-between; min-height: 192px; border: 1px solid #DAD4CE; border-radius: 2px; background: #FFFFFF; padding: 26px; text-align: left; font-family: inherit; transition: border-color 200ms ease, background 200ms ease; }
    .note-card:hover { border-color: rgba(109, 26, 43, 0.5); }
    .note-card.revealed { border-color: rgba(109, 26, 43, 0.45); background: #FBF7F8; }
    .note-top { display: flex; justify-content: space-between; font-size: 12px; color: #6E6567; width: 100%; }
    .note-body { margin: 18px 0; font-size: 14px; font-weight: 500; color: #4A4244; }
    .note-card.revealed .note-body { font-family: "Cormorant Garamond", Georgia, serif; font-style: italic; font-size: 21px; font-weight: 400; line-height: 1.5; color: #1C191A; }
    .note-foot { font-size: 12px; color: #6D1A2B; }

    .questions-section { border-top: 1px solid #DAD4CE; background: #F4F2EF; padding: 88px 0; }
    .center-kicker { text-align: center; font-size: 12px; letter-spacing: 0.16em; color: #6E6567; }
    .question-quote { margin: 30px 0; border-top: 1px solid #CBC3BC; border-bottom: 1px solid #CBC3BC; padding: 44px 0; text-align: center; }
    .question-quote p { font-family: "Cormorant Garamond", Georgia, serif; font-style: italic; font-size: clamp(2rem, 4vw, 3.35rem); line-height: 1.18; color: #1C191A; }
    .center-sub { max-width: 560px; margin: 0 auto; text-align: center; font-size: 15px; line-height: 1.65; color: #5A5254; }
    .options-grid { margin-top: 44px; display: grid; grid-template-columns: repeat(2, 1fr); gap: 14px; }
    .option-btn { cursor: pointer; display: flex; align-items: center; justify-content: space-between; gap: 16px; min-height: 70px; border: 1px solid #DAD4CE; border-radius: 2px; background: #FFFFFF; padding: 16px 20px; text-align: left; font-family: inherit; font-size: 14px; color: #1C191A; transition: background 200ms ease, border-color 200ms ease, color 200ms ease; }
    .option-btn:hover { border-color: rgba(109, 26, 43, 0.5); }
    .option-btn.active { border-color: #6D1A2B; background: #6D1A2B; color: #FAF8F6; }
    .option-dot { width: 10px; height: 10px; border-radius: 999px; border: 1px solid #B8AFA8; flex-shrink: 0; }
    .option-btn.active .option-dot { border-color: #FAF8F6; background: #FAF8F6; }
    .custom-wrap { margin-top: 22px; }
    .custom-wrap label { display: block; font-size: 12px; color: #5A5254; }
    .custom-input { margin-top: 8px; width: 100%; border: 1px solid #DAD4CE; border-radius: 2px; background: #FFFFFF; padding: 12px 16px; font-family: inherit; font-size: 14px; color: #1C191A; }
    .custom-input:focus { outline: none; border-color: #6D1A2B; }

    .telegram-section { border-top: 1px solid #DAD4CE; background: #1C191A; color: #F4F2EF; padding: 92px 0; text-align: center; }
    .dark-kicker { font-size: 12px; letter-spacing: 0.18em; color: #C8BEB8; }
    .telegram-title { margin-top: 22px; font-family: "Cormorant Garamond", Georgia, serif; font-size: clamp(2rem, 4.2vw, 3.4rem); font-weight: 500; line-height: 1.15; color: #FAF8F6; text-wrap: balance; }
    .telegram-sub { max-width: 520px; margin: 18px auto 0; font-size: 15px; line-height: 1.65; color: #C8BEB8; }
    .reply-box { max-width: 660px; margin: 38px auto 0; border: 1px solid #3A3335; border-radius: 2px; background: #252122; padding: 24px 30px; text-align: left; }
    .reply-label { font-size: 12px; color: #B5AAA5; }
    .reply-text { margin-top: 10px; font-family: "Cormorant Garamond", Georgia, serif; font-style: italic; font-size: 24px; line-height: 1.45; color: #FAF8F6; }
    .telegram-actions { margin-top: 30px; display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 14px; }
    footer { margin-top: 60px; border-top: 1px solid #322C2E; padding-top: 28px; font-size: 12px; color: #A89E99; }

    @media (max-width: 820px) {
      nav { display: none; }
      .notes-grid, .options-grid { grid-template-columns: 1fr; }
      .paper-card { padding: 30px 22px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <a href="#envelope" class="brand">For Mays</a>
      <nav aria-label="Gift card sections">
        <a href="#envelope">Envelope</a>
        <a href="#letter">The Card</a>
        <a href="#questions">Questions</a>
        <a href="#telegram">Telegram</a>
      </nav>
      <button type="button" id="headerCta" class="btn-primary">Open Card</button>
    </div>
  </header>

  <main>
    <section id="envelope" class="hero">
      <div class="container">
        <div class="hero-inner">
          <p class="kicker">Personal Gift Card · Issued for Mays</p>
          <h1>I made you a gift card, because apparently words alone weren’t enough.</h1>
          <p class="lead">Consider this a polite little confrontation wrapped in nice paper. I’m confused, I miss you more than I’d like to admit, and I have one very honest question waiting inside.</p>
        </div>

        <div id="envelopeRoot" class="envelope-wrap">
          <div class="letter-slip">
            <div class="slip-head">
              <p class="meta">Gift Card · No. 01 · Redeemable Anytime</p>
              <h2 class="serif" style="margin-top:4px;font-size:30px;font-weight:500;">Dear Mays,</h2>
            </div>
            <p class="slip-body">You’ve been acting a little distant lately, and honestly, it’s confusing me. I miss talking to you the way we used to—and yes, even your chaotic replies.</p>
            <div class="slip-actions">
              <a href="#letter" class="btn-dark">Read the full card ↓</a>
              <button type="button" id="refoldBtn1" class="btn-ghost">Seal it back</button>
            </div>
          </div>

          <div class="envelope-box">
            <svg class="envelope-flap" viewBox="0 0 600 180" preserveAspectRatio="none" aria-hidden="true">
              <polygon points="0,0 600,0 300,175" fill="#F7F4F0" stroke="#D4CCC4" stroke-width="1.5" />
            </svg>
            <svg class="envelope-lines" viewBox="0 0 600 300" preserveAspectRatio="none" aria-hidden="true">
              <line x1="0" y1="300" x2="245" y2="155" stroke="#D4CCC4" stroke-width="1" />
              <line x1="600" y1="300" x2="355" y2="155" stroke="#D4CCC4" stroke-width="1" />
            </svg>

            <div class="seal-area seal-closed">
              <button type="button" id="sealBtn" class="wax-seal" aria-label="Break wax seal and open gift card for Mays">
                <span class="wax-inner">M</span>
              </button>
              <div>
                <p class="serif-italic" style="font-size:24px;color:#1C191A;">For Mays — Private Delivery</p>
                <p class="meta" style="margin-top:4px;">Click the wax seal to open your card</p>
              </div>
            </div>

            <div class="seal-opened">
              <p class="serif-italic" style="font-size:21px;color:#4A4244;">Seal broken · Unfolded for Mays</p>
              <p class="meta" style="margin-top:6px;">Scroll down whenever you’re ready for the flirting and the question</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="letter" class="letter-section">
      <div class="container">
        <div class="section-head">
          <div>
            <p class="meta">Gift Card Folio · Issued to Mays · Valid Forever</p>
            <h2 class="serif-title" style="margin-top:8px;">Honestly? I’m confused. And I miss you.</h2>
          </div>
          <p class="meta" style="font-size:14px;">Redeemable for one honest talk</p>
        </div>

        <article class="paper-card">
          <div class="card-meta-row">
            <span>To: Mays</span>
            <span>Value: My full attention · Zero games</span>
          </div>
          <div class="prose">
            <p class="dropcap">I tried to play it normal, tell myself maybe you’re just busy, maybe I’m reading too much into things. But the truth is a lot simpler than that—I miss you. I miss your vibe, the effortless way talking to you makes a normal day feel ten times better, and the little smirk I definitely get when your name pops up.</p>
            <p>Lately though, something feels different, and I genuinely don’t know what changed. One minute everything feels warm and easy between us, and the next I’m sitting here wondering if I missed a sign, said something dumb, or if you’re just testing my patience—which, to be fair, looks dangerously cute on you when it isn’t driving me crazy.</p>
            <p class="pull-line">I don’t want to guess what’s going on in that pretty head of yours. I’d rather just hear it from you.</p>
          </div>
          <div class="card-sign">
            <span class="serif-italic" style="font-size:21px;color:#1C191A;">Still a little too fond of you,</span>
            <span class="meta">Signed with zero dignity left</span>
          </div>
        </article>

        <div class="notes-wrap">
          <div class="notes-head">
            <div>
              <h3 class="serif" style="font-size:32px;font-weight:500;">Three small things I’m slightly too honest about</h3>
              <p class="meta" style="font-size:14px;margin-top:4px;">Click each note to reveal it.</p>
            </div>
            <button type="button" id="toggleAllNotes" class="btn-ghost" style="color:#6D1A2B;">Reveal all three</button>
          </div>

          <div class="notes-grid">
            <button type="button" class="note-card" data-prompt="Tap to flip: What I refuse to pretend" data-reveal="“I can act cool about a lot of things, Mays, but pretending I don’t miss hearing from you isn’t one of them.”">
              <div class="note-top"><span>Note 01</span><span>›</span></div>
              <p class="note-body">Tap to flip: What I refuse to pretend</p>
              <span class="note-foot">Open note</span>
            </button>
            <button type="button" class="note-card" data-prompt="Tap to flip: My current theory" data-reveal="“If you’re being quiet just to make me think about you more, congratulations—your strategy worked unfairly well.”">
              <div class="note-top"><span>Note 02</span><span>›</span></div>
              <p class="note-body">Tap to flip: My current theory</p>
              <span class="note-foot">Open note</span>
            </button>
            <button type="button" class="note-card" data-prompt="Tap to flip: Small honest truth" data-reveal="“You’re still ridiculously easy to like, even when you’re acting mysterious and making me guess what’s on your mind.”">
              <div class="note-top"><span>Note 03</span><span>›</span></div>
              <p class="note-body">Tap to flip: Small honest truth</p>
              <span class="note-foot">Open note</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <section id="questions" class="questions-section">
      <div class="narrow">
        <p class="center-kicker">The Part I Actually Need To Ask</p>
        <blockquote class="question-quote">
          <p>“why r u being like this? or what happened😔?”</p>
        </blockquote>
        <p class="center-sub">No trick question, no pressure—pick the closest answer below (or type your own) to prepare a ready-to-paste reply before you jump over to Telegram.</p>

        <div class="options-grid">
          <button type="button" class="option-btn active" data-reply="Okay I saw your gift card for me... nothing happened, I was just in a mood. Are you happy now?">
            <span>Nothing happened, I was just in a mood</span>
            <span class="option-dot"></span>
          </button>
          <button type="button" class="option-btn" data-reply="I read your website Mays edition. Something actually happened—come talk to me here properly.">
            <span>Something actually happened, let’s talk</span>
            <span class="option-dot"></span>
          </button>
          <button type="button" class="option-btn" data-reply="Fine, I saw the gift card. Maybe I just wanted to see if you’d miss me... and clearly it worked.">
            <span>I just wanted to see if you’d miss me</span>
            <span class="option-dot"></span>
          </button>
          <button type="button" class="option-btn" data-reply="Stop overthinking before you build a second website. I’ll explain everything right here.">
            <span>Don’t overthink, I’ll explain here</span>
            <span class="option-dot"></span>
          </button>
        </div>

        <div class="custom-wrap">
          <label for="customNote">Optional — add a sentence for your Telegram reply</label>
          <input id="customNote" class="custom-input" type="text" placeholder="e.g. also that gift card was actually kinda cute" />
        </div>
      </div>
    </section>

    <section id="telegram" class="telegram-section">
      <div class="narrow">
        <p class="dark-kicker">Final Instruction · Please Don’t Ignore</p>
        <h2 class="telegram-title">answer me fl telegram cus i dont love u enough to build 2 webs</h2>
        <p class="telegram-sub">(Okay, maybe I like you a tiny bit more than I’m letting on—still not building a second website just to read your reply.)</p>

        <div class="reply-box">
          <p class="reply-label">Ready-to-paste Telegram reply</p>
          <p id="replyPreview" class="reply-text">“Okay I saw your gift card for me... nothing happened, I was just in a mood. Are you happy now?”</p>
        </div>

        <div class="telegram-actions">
          <button type="button" id="copyBtn" class="btn-primary" style="padding:12px 28px;">Copy Reply for Telegram</button>
          <button type="button" id="refoldBtn2" class="btn-outline-light">Refold Envelope</button>
        </div>

        <footer>Made exclusively for Mays · One website limit strictly enforced</footer>
      </div>
    </section>
  </main>

  <script>
    (function () {
      var envelopeRoot = document.getElementById('envelopeRoot');
      var sealBtn = document.getElementById('sealBtn');
      var headerCta = document.getElementById('headerCta');
      var refoldBtn1 = document.getElementById('refoldBtn1');
      var refoldBtn2 = document.getElementById('refoldBtn2');
      var isOpen = false;

      function setOpen(next) {
        isOpen = next;
        envelopeRoot.classList.toggle('envelope-open', isOpen);
        headerCta.textContent = isOpen ? 'Reply Note' : 'Open Card';
      }

      sealBtn.addEventListener('click', function () { setOpen(true); });
      headerCta.addEventListener('click', function () {
        if (!isOpen) {
          setOpen(true);
          document.getElementById('envelope').scrollIntoView({ behavior: 'smooth' });
        } else {
          document.getElementById('telegram').scrollIntoView({ behavior: 'smooth' });
        }
      });
      refoldBtn1.addEventListener('click', function () { setOpen(false); });
      refoldBtn2.addEventListener('click', function () {
        setOpen(false);
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });

      var noteCards = Array.prototype.slice.call(document.querySelectorAll('.note-card'));
      var toggleAllNotes = document.getElementById('toggleAllNotes');

      function updateNoteUI(card, revealed) {
        card.classList.toggle('revealed', revealed);
        card.querySelector('.note-body').textContent = revealed
          ? card.getAttribute('data-reveal')
          : card.getAttribute('data-prompt');
        card.querySelector('.note-foot').textContent = revealed ? 'Click to fold' : 'Open note';
      }

      function syncAllBtn() {
        var allOpen = noteCards.every(function (c) { return c.classList.contains('revealed'); });
        toggleAllNotes.textContent = allOpen ? 'Fold all notes' : 'Reveal all three';
      }

      noteCards.forEach(function (card) {
        card.addEventListener('click', function () {
          updateNoteUI(card, !card.classList.contains('revealed'));
          syncAllBtn();
        });
      });

      toggleAllNotes.addEventListener('click', function () {
        var allOpen = noteCards.every(function (c) { return c.classList.contains('revealed'); });
        noteCards.forEach(function (card) { updateNoteUI(card, !allOpen); });
        syncAllBtn();
      });

      var optionBtns = Array.prototype.slice.call(document.querySelectorAll('.option-btn'));
      var customNote = document.getElementById('customNote');
      var replyPreview = document.getElementById('replyPreview');
      var selectedBase = optionBtns[0].getAttribute('data-reply');

      function getFullReply() {
        var extra = customNote.value.trim();
        return extra ? selectedBase + ' ' + extra : selectedBase;
      }

      function renderPreview() {
        replyPreview.textContent = '“' + getFullReply() + '”';
      }

      optionBtns.forEach(function (btn) {
        btn.addEventListener('click', function () {
          optionBtns.forEach(function (b) { b.classList.remove('active'); });
          btn.classList.add('active');
          selectedBase = btn.getAttribute('data-reply');
          renderPreview();
        });
      });

      customNote.addEventListener('input', renderPreview);

      var copyBtn = document.getElementById('copyBtn');
      copyBtn.addEventListener('click', function () {
        var text = getFullReply();
        function done() {
          copyBtn.textContent = 'Copied — go text me on Telegram';
          setTimeout(function () { copyBtn.textContent = 'Copy Reply for Telegram'; }, 2600);
        }
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text).then(done).catch(fallback);
        } else {
          fallback();
        }
        function fallback() {
          var ta = document.createElement('textarea');
          ta.value = text;
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          done();
        }
      });
    })();
  </script>
</body>
</html>