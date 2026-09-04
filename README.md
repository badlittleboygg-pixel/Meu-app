<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>Detetive Fox — Investigação de Inglês</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;600;700;800&family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
/* ============================================================
   TOKENS
============================================================ */
:root{
  --violet-900:#241B4E;
  --violet-700:#4C3B93;
  --violet-600:#6C5CE7;
  --violet-400:#9C8FF2;
  --violet-100:#EFEAFF;
  --coral:#FF7A59;
  --coral-dark:#E85D3D;
  --amber:#FFC145;
  --amber-dark:#F0A400;
  --mint:#00C48C;
  --mint-dark:#00A876;
  --red:#FF5A6E;
  --red-dark:#E03E52;
  --cream:#FFF8F0;
  --cream-deep:#FBF1E4;
  --card:#FFFFFF;
  --ink:#241B4E;
  --ink-soft:#6E6591;
  --ink-faint:#A79FC9;
  --line:#EDE7FB;
  --shadow-sm: 0 2px 8px rgba(76,59,147,0.08);
  --shadow-md: 0 8px 24px rgba(76,59,147,0.14);
  --shadow-lg: 0 16px 40px rgba(76,59,147,0.20);
  --radius-lg: 28px;
  --radius-md: 20px;
  --radius-sm: 14px;
  --font-display:'Baloo 2', system-ui, sans-serif;
  --font-body:'Nunito', system-ui, sans-serif;
}

*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}

body{
  font-family:var(--font-body);
  background:var(--cream);
  color:var(--ink);
  min-height:100vh;
  overflow-x:hidden;
}

@media (prefers-reduced-motion: reduce){
  *{animation-duration:0.01ms !important; animation-iteration-count:1 !important; transition-duration:0.01ms !important;}
}

button{font-family:inherit;}
:focus-visible{outline:3px solid var(--violet-600); outline-offset:2px;}

.app{
  max-width:480px;
  margin:0 auto;
  min-height:100vh;
  position:relative;
  background:var(--cream);
}

.screen{display:none; padding-bottom:104px;}
.screen.active{display:block; animation:screenIn .38s cubic-bezier(.22,1,.36,1);}
@keyframes screenIn{from{opacity:0; transform:translateY(10px);} to{opacity:1; transform:translateY(0);}}

/* ============================================================
   TOP STATUS BAR (persistent across app)
============================================================ */
.status-bar{
  position:sticky; top:0; z-index:40;
  background:linear-gradient(180deg, var(--cream) 78%, rgba(255,248,240,0));
  padding:14px 18px 6px;
  display:flex; align-items:center; justify-content:space-between;
}
.status-pill{
  display:flex; align-items:center; gap:6px;
  background:var(--card);
  border:1.5px solid var(--line);
  border-radius:999px;
  padding:6px 12px 6px 8px;
  box-shadow:var(--shadow-sm);
  font-family:var(--font-display);
  font-weight:700;
  font-size:14.5px;
  color:var(--ink);
}
.status-pill .ic{width:20px; height:20px; flex-shrink:0;}
.status-row{display:flex; gap:8px;}
.status-pill.lives .ic{color:var(--red);}
.status-pill.streak .ic{color:var(--coral);}
.status-pill.xp .ic{color:var(--amber-dark);}
.back-pill{
  width:38px; height:38px; border-radius:50%;
  background:var(--card); border:1.5px solid var(--line);
  display:flex; align-items:center; justify-content:center;
  box-shadow:var(--shadow-sm); cursor:pointer; border-width:1.5px;
  color:var(--violet-700); transition:transform .15s ease;
}
.back-pill:active{transform:scale(0.9);}

/* ============================================================
   MASCOT — Fox Detective
============================================================ */
.mascot-zone{
  padding:6px 24px 18px;
  display:flex; flex-direction:column; align-items:center;
  text-align:center;
}
.mascot-wrap{
  width:132px; height:132px;
  position:relative;
  margin-bottom:8px;
}
.mascot-wrap svg{width:100%; height:100%; overflow:visible;}
.mascot-bounce{animation:mascotIdle 3.6s ease-in-out infinite;}
@keyframes mascotIdle{
  0%,100%{transform:translateY(0) rotate(0deg);}
  50%{transform:translateY(-6px) rotate(-1.5deg);}
}
.mascot-blink{animation:blink 4.5s ease-in-out infinite;}
@keyframes blink{
  0%,92%,100%{transform:scaleY(1);}
  95%{transform:scaleY(0.08);}
}
.mascot-wrap.correct .fox-body{animation:celebrate .6s ease;}
.mascot-wrap.wrong .fox-body{animation:oops .5s ease;}
@keyframes celebrate{
  0%,100%{transform:translateY(0) rotate(0);}
  25%{transform:translateY(-14px) rotate(-6deg);}
  50%{transform:translateY(-2px) rotate(5deg);}
  75%{transform:translateY(-8px) rotate(-3deg);}
}
@keyframes oops{
  0%,100%{transform:translateX(0) rotate(0);}
  20%{transform:translateX(-6px) rotate(-4deg);}
  40%{transform:translateX(6px) rotate(4deg);}
  60%{transform:translateX(-4px) rotate(-2deg);}
  80%{transform:translateX(4px) rotate(2deg);}
}
.speech-bubble{
  background:var(--card);
  border-radius:var(--radius-sm);
  padding:10px 18px;
  font-family:var(--font-display);
  font-weight:600;
  font-size:14.5px;
  color:var(--violet-700);
  box-shadow:var(--shadow-sm);
  position:relative;
  max-width:280px;
  transition:opacity .25s ease;
}
.speech-bubble::before{
  content:'';
  position:absolute; top:-7px; left:50%; transform:translateX(-50%);
  width:14px; height:14px; background:var(--card);
  clip-path:polygon(50% 0, 0 100%, 100% 100%);
}

/* sparkle burst on correct answers */
.burst{position:absolute; inset:0; pointer-events:none;}
.burst span{
  position:absolute; top:50%; left:50%;
  width:8px; height:8px; border-radius:2px;
  background:var(--amber);
  opacity:0;
}
.burst.play span{animation:burstFly .8s ease-out forwards;}
.burst span:nth-child(1){background:var(--amber); --tx:-60px; --ty:-70px; animation-delay:0s;}
.burst span:nth-child(2){background:var(--mint); --tx:60px; --ty:-70px; animation-delay:.03s;}
.burst span:nth-child(3){background:var(--coral); --tx:-80px; --ty:10px; animation-delay:.06s;}
.burst span:nth-child(4){background:var(--violet-600); --tx:80px; --ty:10px; animation-delay:.09s;}
.burst span:nth-child(5){background:var(--amber); --tx:0px; --ty:-95px; animation-delay:.05s;}
@keyframes burstFly{
  0%{opacity:1; transform:translate(-50%,-50%) scale(0.4) rotate(0deg);}
  100%{opacity:0; transform:translate(calc(-50% + var(--tx)), calc(-50% + var(--ty))) scale(1.1) rotate(180deg);}
}

/* ============================================================
   HOME — TITLE
============================================================ */
.home-title{
  padding:2px 24px 4px;
  text-align:center;
}
.home-title h1{
  font-family:var(--font-display);
  font-size:22px;
  font-weight:800;
  color:var(--ink);
}
.home-title p{
  font-size:13.5px;
  color:var(--ink-soft);
  margin-top:2px;
  font-weight:700;
}

/* ============================================================
   JOURNEY PATH (map of cases)
============================================================ */
.journey{
  position:relative;
  padding:28px 30px 20px;
  max-width:460px;
  margin:0 auto;
}
.journey-track{
  position:relative;
  display:flex;
  flex-direction:column;
  gap:0;
}
.journey-node-wrap{
  position:relative;
  display:flex;
  justify-content:center;
  padding:14px 0;
}
.journey-node-wrap:nth-child(odd){justify-content:flex-start;}
.journey-node-wrap:nth-child(even){justify-content:flex-end;}
.journey-connector{
  position:absolute;
  left:50%; top:-2px;
  width:6px; height:calc(100% + 4px);
  transform:translateX(-50%);
  background-repeat:repeat-y;
  z-index:0;
}
.journey-node{
  position:relative;
  z-index:2;
  width:78px; height:78px;
  border-radius:50%;
  display:flex; align-items:center; justify-content:center;
  cursor:pointer;
  border:none;
  font-size:30px;
  transition:transform .15s ease;
}
.journey-node:active:not(.locked){transform:scale(0.92);}
.journey-node.unlocked{
  background:linear-gradient(150deg, var(--coral), var(--coral-dark));
  box-shadow: 0 6px 0 #C6431F, var(--shadow-md);
}
.journey-node.current{
  background:linear-gradient(150deg, var(--violet-600), var(--violet-700));
  box-shadow: 0 6px 0 #2F2270, var(--shadow-md);
  animation:pulseNode 1.8s ease-in-out infinite;
}
@keyframes pulseNode{
  0%,100%{box-shadow:0 6px 0 #2F2270, 0 0 0 0 rgba(108,92,231,0.35);}
  50%{box-shadow:0 6px 0 #2F2270, 0 0 0 14px rgba(108,92,231,0);}
}
.journey-node.done{
  background:linear-gradient(150deg, var(--mint), var(--mint-dark));
  box-shadow:0 6px 0 #007A55, var(--shadow-md);
}
.journey-node.locked{
  background:linear-gradient(150deg, #E4DEF7, #D6CDF2);
  box-shadow:0 6px 0 #C4B8EA;
  cursor:not-allowed;
}
.journey-node.locked svg{color:#B3A6DE;}
.journey-node svg{width:32px; height:32px; color:#fff;}
.journey-node .crown{
  position:absolute; top:-14px; left:50%; transform:translateX(-50%) rotate(-8deg);
  font-size:20px;
}
.journey-label{
  position:absolute;
  width:150px;
  top:50%; transform:translateY(-50%);
  font-family:var(--font-display);
  font-weight:700;
  font-size:13px;
  color:var(--ink);
  line-height:1.25;
}
.journey-node-wrap:nth-child(odd) .journey-label{left:96px;}
.journey-node-wrap:nth-child(even) .journey-label{right:96px; text-align:right;}
.journey-label .sub{
  display:block;
  font-family:var(--font-body);
  font-weight:700;
  font-size:11px;
  color:var(--ink-faint);
  margin-top:2px;
}
.journey-badge{
  display:inline-flex; align-items:center; gap:4px;
  font-size:11px; font-weight:800; color:var(--amber-dark);
  margin-top:3px;
}

/* ============================================================
   LESSON SCREEN
============================================================ */
.lesson-container{padding:0 20px; max-width:460px; margin:0 auto;}

.progress-track{
  height:14px;
  background:var(--violet-100);
  border-radius:999px;
  overflow:hidden;
  margin:6px 0 4px;
}
.progress-fill{
  height:100%;
  background:linear-gradient(90deg, var(--coral), var(--amber));
  border-radius:999px;
  width:0%;
  transition:width .5s cubic-bezier(.22,1,.36,1);
}

.case-tag{
  font-family:var(--font-display);
  font-weight:700;
  font-size:12.5px;
  color:var(--ink-soft);
  text-align:center;
  margin-bottom:2px;
}
.case-tag b{color:var(--violet-700);}

.question-card{
  background:var(--card);
  border-radius:var(--radius-lg);
  padding:26px 22px;
  margin:16px 0 18px;
  box-shadow:var(--shadow-md);
  position:relative;
  overflow:hidden;
}
.question-card::before{
  content:'';
  position:absolute; top:0; left:0; right:0; height:6px;
  background:linear-gradient(90deg, var(--violet-600), var(--coral));
}
.question-eyebrow{
  display:flex; align-items:center; gap:6px;
  font-family:var(--font-display);
  font-size:12.5px; font-weight:700;
  color:var(--coral-dark);
  margin-bottom:10px;
}
.question-text{
  font-family:var(--font-display);
  font-size:19px;
  font-weight:600;
  color:var(--ink);
  line-height:1.5;
}

.answers-grid{
  display:flex; flex-direction:column; gap:12px;
  margin-bottom:8px;
}
.answer-btn{
  background:var(--card);
  border:2.5px solid var(--line);
  border-radius:var(--radius-md);
  padding:16px 18px;
  font-family:var(--font-body);
  font-weight:800;
  font-size:15.5px;
  color:var(--ink);
  text-align:left;
  cursor:pointer;
  display:flex; align-items:center; gap:12px;
  box-shadow:0 3px 0 var(--line);
  transition:transform .12s ease, box-shadow .12s ease, border-color .12s ease, background .12s ease;
}
.answer-btn .opt-letter{
  width:30px; height:30px; border-radius:50%;
  background:var(--violet-100); color:var(--violet-700);
  font-family:var(--font-display);
  display:flex; align-items:center; justify-content:center;
  font-size:14px; flex-shrink:0;
  transition:background .12s ease, color .12s ease;
}
.answer-btn:hover:not(:disabled){
  border-color:var(--violet-400);
  transform:translateY(-2px);
}
.answer-btn:active:not(:disabled){
  transform:translateY(2px);
  box-shadow:0 1px 0 var(--line);
}
.answer-btn:disabled{cursor:not-allowed;}
.answer-btn.correct{
  border-color:var(--mint-dark);
  background:#E6FBF4;
  color:var(--mint-dark);
  box-shadow:0 3px 0 var(--mint-dark);
  animation:correctPop .4s ease;
}
.answer-btn.correct .opt-letter{background:var(--mint); color:#fff;}
.answer-btn.wrong{
  border-color:var(--red-dark);
  background:#FFEEF0;
  color:var(--red-dark);
  box-shadow:0 3px 0 var(--red-dark);
  animation:shake .4s ease;
}
.answer-btn.wrong .opt-letter{background:var(--red); color:#fff;}
@keyframes correctPop{
  0%{transform:scale(1);} 40%{transform:scale(1.03);} 100%{transform:scale(1);}
}
@keyframes shake{
  0%,100%{transform:translateX(0);}
  25%{transform:translateX(-7px);}
  75%{transform:translateX(7px);}
}

/* feedback sheet */
.feedback-sheet{
  position:fixed;
  left:0; right:0; bottom:0;
  max-width:480px; margin:0 auto;
  background:var(--card);
  border-radius:26px 26px 0 0;
  padding:22px 22px calc(20px + env(safe-area-inset-bottom));
  box-shadow:0 -10px 30px rgba(76,59,147,0.18);
  z-index:60;
  transform:translateY(110%);
  transition:transform .32s cubic-bezier(.22,1,.36,1);
}
.feedback-sheet.show{transform:translateY(0);}
.feedback-sheet.good{border-top:5px solid var(--mint);}
.feedback-sheet.bad{border-top:5px solid var(--red);}
.feedback-head{
  display:flex; align-items:center; gap:10px;
  font-family:var(--font-display);
  font-weight:800; font-size:18px;
  margin-bottom:6px;
}
.feedback-sheet.good .feedback-head{color:var(--mint-dark);}
.feedback-sheet.bad .feedback-head{color:var(--red-dark);}
.feedback-icon{
  width:34px; height:34px; border-radius:50%;
  display:flex; align-items:center; justify-content:center;
  flex-shrink:0;
}
.feedback-sheet.good .feedback-icon{background:var(--mint);}
.feedback-sheet.bad .feedback-icon{background:var(--red);}
.feedback-icon svg{width:20px; height:20px; color:#fff;}
.feedback-text{
  font-size:14.5px; color:var(--ink-soft); font-weight:700; line-height:1.5;
  margin-bottom:16px;
}
.feedback-xp{
  display:inline-flex; align-items:center; gap:5px;
  background:var(--amber); color:#7A5200;
  font-family:var(--font-display); font-weight:800; font-size:13px;
  padding:5px 12px; border-radius:999px; margin-bottom:16px;
}
.btn-primary{
  width:100%;
  background:var(--violet-600);
  color:#fff;
  border:none;
  font-family:var(--font-display);
  font-weight:700; font-size:16px;
  letter-spacing:.3px;
  padding:16px;
  border-radius:18px;
  cursor:pointer;
  box-shadow:0 5px 0 var(--violet-700);
  transition:transform .12s ease, box-shadow .12s ease;
}
.btn-primary:active{transform:translateY(4px); box-shadow:0 1px 0 var(--violet-700);}
.feedback-sheet.good .btn-primary{background:var(--mint); box-shadow:0 5px 0 var(--mint-dark);}
.feedback-sheet.bad .btn-primary{background:var(--red); box-shadow:0 5px 0 var(--red-dark);}

.overlay-dim{
  position:fixed; inset:0; background:rgba(36,27,78,0.35);
  z-index:55; opacity:0; pointer-events:none; transition:opacity .3s ease;
}
.overlay-dim.show{opacity:1; pointer-events:auto;}

/* ============================================================
   RESULT SCREEN
============================================================ */
.result-wrap{
  padding:40px 26px 20px;
  text-align:center;
  max-width:420px; margin:0 auto;
}
.result-medal{
  width:132px; height:132px; margin:0 auto 18px;
  position:relative;
}
.result-medal svg{width:100%; height:100%;}
.confetti{position:absolute; inset:-30px; pointer-events:none;}
.confetti i{
  position:absolute; width:8px; height:14px; top:50%; left:50%;
  opacity:0;
}
.confetti.play i{animation:confettiFall 1.4s ease-out forwards;}
.confetti i:nth-child(1){background:var(--coral); --cx:-70px; --cy:-110px; --r:250deg; animation-delay:0s;}
.confetti i:nth-child(2){background:var(--violet-600); --cx:80px; --cy:-100px; --r:-200deg; animation-delay:.05s;}
.confetti i:nth-child(3){background:var(--amber); --cx:-100px; --cy:-40px; --r:180deg; animation-delay:.1s;}
.confetti i:nth-child(4){background:var(--mint); --cx:100px; --cy:-30px; --r:-160deg; animation-delay:.15s;}
.confetti i:nth-child(5){background:var(--coral); --cx:-40px; --cy:-130px; --r:120deg; animation-delay:.2s;}
.confetti i:nth-child(6){background:var(--violet-400); --cx:40px; --cy:-135px; --r:-140deg; animation-delay:.08s;}
@keyframes confettiFall{
  0%{opacity:1; transform:translate(-50%,-50%) translate(0,0) rotate(0deg);}
  100%{opacity:0; transform:translate(-50%,-50%) translate(var(--cx), var(--cy)) rotate(var(--r));}
}
.result-title{
  font-family:var(--font-display); font-weight:800; font-size:24px;
  color:var(--ink); margin-bottom:6px;
}
.result-sub{font-size:14.5px; color:var(--ink-soft); font-weight:700; margin-bottom:22px;}
.result-xp-card{
  background:linear-gradient(150deg, var(--violet-600), var(--violet-700));
  border-radius:var(--radius-lg);
  padding:22px;
  color:#fff;
  box-shadow:var(--shadow-lg);
  margin-bottom:22px;
}
.result-xp-value{font-family:var(--font-display); font-size:38px; font-weight:800;}
.result-xp-label{font-size:13px; font-weight:700; opacity:.85; margin-top:2px;}
.result-stats-row{
  display:flex; justify-content:space-around;
  margin-top:16px; padding-top:16px;
  border-top:1.5px solid rgba(255,255,255,0.2);
}
.result-stat{text-align:center;}
.result-stat b{display:block; font-family:var(--font-display); font-size:18px;}
.result-stat span{font-size:11px; opacity:.85; font-weight:700;}

/* ============================================================
   PROFILE SCREEN
============================================================ */
.profile-wrap{padding:6px 20px; max-width:460px; margin:0 auto;}

.avatar-card{
  background:linear-gradient(150deg, var(--violet-700), var(--violet-600));
  border-radius:var(--radius-lg);
  padding:26px 22px 22px;
  text-align:center;
  color:#fff;
  box-shadow:var(--shadow-lg);
  margin-bottom:16px;
  position:relative;
  overflow:hidden;
}
.avatar-card::after{
  content:'';
  position:absolute; width:220px; height:220px; border-radius:50%;
  background:rgba(255,255,255,0.06);
  top:-110px; right:-70px;
}
.avatar-ring{
  width:96px; height:96px; margin:0 auto 10px;
  border-radius:50%;
  background:var(--card);
  display:flex; align-items:center; justify-content:center;
  border:4px solid var(--amber);
  box-shadow:0 6px 16px rgba(0,0,0,0.18);
  position:relative; z-index:1;
}
.avatar-ring svg{width:64px; height:64px;}
.avatar-name{font-family:var(--font-display); font-weight:800; font-size:20px; position:relative; z-index:1;}
.avatar-level{
  display:inline-block; margin-top:4px;
  background:var(--amber); color:#7A5200;
  font-family:var(--font-display); font-weight:800; font-size:12.5px;
  padding:4px 12px; border-radius:999px; position:relative; z-index:1;
}
.avatar-xp-track{
  margin-top:16px; position:relative; z-index:1;
  background:rgba(255,255,255,0.25); height:12px; border-radius:999px; overflow:hidden;
}
.avatar-xp-fill{
  height:100%; background:var(--amber); border-radius:999px;
  width:0%; transition:width .6s cubic-bezier(.22,1,.36,1);
}
.avatar-xp-caption{
  font-size:12px; font-weight:700; opacity:.9; margin-top:6px; position:relative; z-index:1;
}

.section-heading{
  font-family:var(--font-display); font-weight:800; font-size:15.5px;
  color:var(--ink); margin:20px 4px 10px;
  display:flex; align-items:center; gap:6px;
}

.stat-grid{
  display:grid; grid-template-columns:1fr 1fr; gap:10px;
}
.stat-card{
  background:var(--card); border-radius:var(--radius-md);
  padding:14px 16px; box-shadow:var(--shadow-sm);
  border:1.5px solid var(--line);
}
.stat-card .n{font-family:var(--font-display); font-size:22px; font-weight:800; color:var(--violet-700);}
.stat-card .l{font-size:12px; font-weight:700; color:var(--ink-soft); margin-top:2px;}

.badge-grid{
  display:grid; grid-template-columns:repeat(3, 1fr); gap:10px;
}
.badge-card{
  background:var(--card); border-radius:var(--radius-md);
  padding:14px 8px; text-align:center;
  box-shadow:var(--shadow-sm);
  border:1.5px solid var(--line);
  transition:transform .15s ease;
}
.badge-card.locked{opacity:.45;}
.badge-icon{
  width:46px; height:46px; margin:0 auto 6px;
  border-radius:50%;
  display:flex; align-items:center; justify-content:center;
  background:var(--violet-100);
}
.badge-card.unlocked .badge-icon{background:linear-gradient(150deg, var(--amber), var(--amber-dark));}
.badge-icon svg{width:24px; height:24px; color:var(--violet-400);}
.badge-card.unlocked .badge-icon svg{color:#fff;}
.badge-name{font-size:11px; font-weight:800; color:var(--ink); line-height:1.3;}

/* ============================================================
   BOTTOM NAV
============================================================ */
.nav-bottom{
  position:fixed; bottom:0; left:0; right:0;
  max-width:480px; margin:0 auto;
  background:var(--card);
  border-top:1.5px solid var(--line);
  display:flex; justify-content:space-around;
  padding:10px 0 calc(8px + env(safe-area-inset-bottom));
  box-shadow:0 -4px 20px rgba(76,59,147,0.08);
  z-index:70;
}
.nav-item{
  display:flex; flex-direction:column; align-items:center; gap:3px;
  background:none; border:none; cursor:pointer;
  color:var(--ink-faint);
  font-family:var(--font-display); font-weight:700; font-size:11px;
  padding:4px 22px; border-radius:14px;
  transition:color .15s ease, background .15s ease;
}
.nav-item svg{width:23px; height:23px;}
.nav-item.active{color:var(--violet-600); background:var(--violet-100);}

.hidden{display:none !important;}
</style>
</head>
<body>
<div class="app">

<!-- ============ HOME SCREEN ============ -->
<section id="homeScreen" class="screen active">
  <div class="status-bar">
    <div class="status-row">
      <span class="status-pill lives">
        <svg class="ic" viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7.5-4.9-10.1-9.6C.4 8.6 1.6 5 5 4.1c2.1-.5 4 .4 5 2 .1.1.1.2.2.3l.9 1.4.9-1.4c.1-.1.1-.2.2-.3 1-1.6 2.9-2.5 5-2 3.4.9 4.6 4.5 3.1 7.3C19.5 16.1 12 21 12 21z"/></svg>
      <span id="topLives">3</span>
      </span>
      <span class="status-pill streak">
        <svg class="ic" viewBox="0 0 24 24" fill="currentColor"><path d="M13.5 2c1 3.5-2.5 5-2.5 8a3 3 0 0 0 6 0c1.5 2 2 4.2 2 5.8A6.8 6.8 0 0 1 12 22a6.8 6.8 0 0 1-7-6.2C5 10 8 8 8 4.5c2 1 3 2.5 3 4C11 5.5 12 3 13.5 2z"/></svg>
        <span id="topStreak">0</span>
      </span>
    </div>
    <span class="status-pill xp">
      <svg class="ic" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2l2.9 6.3L21 9l-5 4.6L17.5 21 12 17.3 6.5 21 8 13.6 3 9l6.1-.7z"/></svg>
      <span id="topXP">0</span>
    </span>
  </div>

  <div class="mascot-zone">
    <div class="mascot-wrap mascot-bounce" id="mascotHome">
      <div class="burst" id="homeBurst"><span></span><span></span><span></span><span></span><span></span></div>
      <svg viewBox="0 0 140 140" xmlns="http://www.w3.org/2000/svg">
        <g class="fox-body">
          <ellipse cx="70" cy="128" rx="34" ry="7" fill="#241B4E" opacity="0.08"/>
          <path d="M40 70 Q30 30 55 22 L48 45 Z" fill="#FF7A59"/>
          <path d="M100 70 Q110 30 85 22 L92 45 Z" fill="#FF7A59"/>
          <path d="M45 68 Q38 38 55 30 L52 50 Z" fill="#241B4E" opacity="0.15"/>
          <path d="M95 68 Q102 38 85 30 L88 50 Z" fill="#241B4E" opacity="0.15"/>
          <ellipse cx="70" cy="82" rx="44" ry="40" fill="#FF9D75"/>
          <ellipse cx="70" cy="92" rx="26" ry="22" fill="#FFF3EA"/>
          <g class="mascot-blink" style="transform-origin:52px 76px;">
            <ellipse cx="52" cy="76" rx="6" ry="7" fill="#241B4E"/>
          </g>
          <g class="mascot-blink" style="transform-origin:88px 76px;">
            <ellipse cx="88" cy="76" rx="6" ry="7" fill="#241B4E"/>
          </g>
          <ellipse cx="70" cy="94" rx="7" ry="5" fill="#241B4E"/>
          <path d="M62 100 Q70 106 78 100" stroke="#241B4E" stroke-width="3" fill="none" stroke-linecap="round"/>
          <path d="M18 58 Q10 50 8 56 Q6 63 16 66Z" fill="#241B4E"/>
          <rect x="30" y="46" width="80" height="10" rx="5" fill="#241B4E"/>
          <path d="M32 30 Q70 8 108 30 L104 50 Q70 30 36 50 Z" fill="#6C5CE7"/>
        </g>
      </svg>
    </div>
    <div class="speech-bubble" id="mascotSpeech">Vamos resolver o próximo caso? 🔍</div>
  </div>

  <div class="home-title">
    <h1>Arquivos de Detetive</h1>
    <p>Sua jornada de inglês</p>
  </div>

  <div class="journey">
    <div class="journey-track" id="journeyTrack"></div>
  </div>
</section>

<!-- ============ LESSON SCREEN ============ -->
<section id="lessonScreen" class="screen">
  <div class="status-bar">
    <button class="back-pill" id="backButton" aria-label="Voltar">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="M15 18l-6-6 6-6"/></svg>
    </button>
    <div class="status-row">
      <span class="status-pill lives">
        <svg class="ic" viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-7.5-4.9-10.1-9.6C.4 8.6 1.6 5 5 4.1c2.1-.5 4 .4 5 2 .1.1.1.2.2.3l.9 1.4.9-1.4c.1-.1.1-.2.2-.3 1-1.6 2.9-2.5 5-2 3.4.9 4.6 4.5 3.1 7.3C19.5 16.1 12 21 12 21z"/></svg>
        <span id="lessonLives">3</span>
      </span>
    </div>
  </div>

  <div class="lesson-container">
    <div class="case-tag"><b id="caseTitle">Caso</b> · <span id="caseDepartment">Departamento</span></div>
    <div class="progress-track"><div class="progress-fill" id="lessonProgress"></div></div>

    <div class="question-card" id="questionCard">
      <div class="question-eyebrow">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><circle cx="10" cy="10" r="6.5"/><path d="M20 20l-5-5" stroke-linecap="round"/></svg>
        Pergunta <span id="questionNumber">1/5</span>
      </div>
      <div class="question-text" id="questionText">Pergunta aqui...</div>
    </div>

    <div class="answers-grid" id="answersGrid"></div>
  </div>
</section>

<!-- ============ RESULT SCREEN ============ -->
<section id="resultScreen" class="screen">
  <div class="result-wrap">
    <div class="result-medal">
      <div class="confetti" id="resultConfetti">
        <i></i><i></i><i></i><i></i><i></i><i></i>
      </div>
      <svg viewBox="0 0 140 140" xmlns="http://www.w3.org/2000/svg">
        <circle cx="70" cy="70" r="60" fill="#FFC145"/>
        <circle cx="70" cy="70" r="48" fill="#FFD976"/>
        <path d="M70 42l7.5 15.3 16.9 2.5-12.2 11.9L85.1 89 70 80.7 54.9 89l2.9-17.3-12.2-11.9 16.9-2.5z" fill="#7A5200"/>
        <path d="M40 108 L28 132 L44 126 L52 138 L60 112Z" fill="#FF7A59"/>
        <path d="M100 108 L112 132 L96 126 L88 138 L80 112Z" fill="#6C5CE7"/>
      </svg>
    </div>
    <div class="result-title">Caso Arquivado!</div>
    <div class="result-sub">Você desvendou mais um mistério do inglês</div>

    <div class="result-xp-card">
      <div class="result-xp-value" id="earnedXP">+0 XP</div>
      <div class="result-xp-label">Experiência conquistada</div>
      <div class="result-stats-row">
        <div class="result-stat"><b id="resultCorrect">0</b><span>Acertos</span></div>
        <div class="result-stat"><b id="resultStreak">0</b><span>Sequência</span></div>
        <div class="result-stat"><b id="resultLevel">1</b><span>Nível</span></div>
      </div>
    </div>

    <button class="btn-primary" id="resultButton">Voltar aos Arquivos</button>
  </div>
</section>

<!-- ============ PROFILE SCREEN ============ -->
<section id="profileScreen" class="screen">
  <div class="status-bar">
    <span class="home-title" style="padding:0;"><h1 style="font-size:19px;">Meu Detetive</h1></span>
    <span></span>
  </div>

  <div class="profile-wrap">
    <div class="avatar-card">
      <div class="avatar-ring">
        <svg viewBox="0 0 140 140" xmlns="http://www.w3.org/2000/svg">
          <ellipse cx="70" cy="82" rx="44" ry="40" fill="#FF9D75"/>
          <ellipse cx="70" cy="92" rx="26" ry="22" fill="#FFF3EA"/>
          <ellipse cx="52" cy="76" rx="6" ry="7" fill="#241B4E"/>
          <ellipse cx="88" cy="76" rx="6" ry="7" fill="#241B4E"/>
          <ellipse cx="70" cy="94" rx="7" ry="5" fill="#241B4E"/>
          <path d="M62 100 Q70 106 78 100" stroke="#241B4E" stroke-width="3" fill="none" stroke-linecap="round"/>
          <path d="M32 30 Q70 8 108 30 L104 50 Q70 30 36 50 Z" fill="#6C5CE7"/>
        </svg>
      </div>
      <div class="avatar-name">Detetive Investigador</div>
      <div class="avatar-level">NÍVEL <span id="profileLevelBadge">1</span></div>
      <div class="avatar-xp-track"><div class="avatar-xp-fill" id="avatarXPFill"></div></div>
      <div class="avatar-xp-caption" id="avatarXPCaption">0 / 100 XP para o próximo nível</div>
    </div>

    <div class="section-heading">📊 Estatísticas</div>
    <div class="stat-grid">
      <div class="stat-card"><div class="n" id="profileCases">0</div><div class="l">Casos resolvidos</div></div>
      <div class="stat-card"><div class="n" id="profileCorrect">0</div><div class="l">Respostas certas</div></div>
      <div class="stat-card"><div class="n" id="profileStreak">0</div><div class="l">Sequência atual</div></div>
      <div class="stat-card"><div class="n" id="profileAccuracy">0%</div><div class="l">Precisão</div></div>
    </div>

    <div class="section-heading">🏅 Conquistas</div>
    <div class="badge-grid" id="badgeGrid"></div>
  </div>
</section>

<!-- ============ SHARED OVERLAY + FEEDBACK SHEET ============ -->
<div class="overlay-dim" id="overlayDim"></div>
<div class="feedback-sheet" id="feedbackSheet">
  <div class="feedback-head">
    <span class="feedback-icon" id="feedbackIcon"></span>
    <span id="feedbackTitle">Muito bem!</span>
  </div>
  <div class="feedback-text" id="feedbackText"></div>
  <div class="feedback-xp hidden" id="feedbackXpChip">+10 XP</div>
  <button class="btn-primary" id="continueButton">Continuar</button>
</div>

<!-- ============ BOTTOM NAV ============ -->
<nav class="nav-bottom">
  <button class="nav-item active" id="casesNav">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7l4-4h10l4 4M3 7v13a1 1 0 001 1h16a1 1 0 001-1V7M3 7h18"/></svg>
    <span>Arquivos</span>
  </button>
  <button class="nav-item" id="profileNav">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4"/><path d="M4 21c1.5-4.5 5-6 8-6s6.5 1.5 8 6"/></svg>
    <span>Perfil</span>
  </button>
</nav>

</div>

<script>
/* =====================================================
   GAME DATA
===================================================== */
const cases = [
  {
    title: "Os Animais de Estimação",
    department: "Seção 1 · Unidade 10",
    bonus: 50,
    questions: [
      { text: "Qual animal é conhecido como 'melhor amigo do homem'?", options:["Dog","Cat","Bird","Fish"], answer:"A", xp:10,
        explanation:"O cachorro (dog) é chamado de melhor amigo do homem por sua lealdade e companheirismo." },
      { text: "Como se diz 'gato' em inglês?", options:["Dog","Cat","Bird","Fish"], answer:"B", xp:10,
        explanation:"Cat = gato. Dog = cachorro, Bird = pássaro, Fish = peixe." },
      { text: "Qual destes é um animal aquático?", options:["Dog","Bird","Fish","Horse"], answer:"C", xp:15,
        explanation:"Fish (peixe) vive na água. Os outros são terrestres ou aéreos." },
    ]
  },
  {
    title: "Cores e Descrições",
    department: "Seção 1 · Unidade 11",
    bonus: 60,
    questions: [
      { text: "Qual é a cor do céu em inglês?", options:["Red","Blue","Green","Yellow"], answer:"B", xp:12,
        explanation:"Blue significa azul. Red = vermelho, Green = verde, Yellow = amarelo." },
      { text: "Como se diz 'vermelho' em inglês?", options:["Red","Blue","Black","White"], answer:"A", xp:12,
        explanation:"Red = vermelho. As outras opções são outras cores." },
    ]
  },
  {
    title: "Família e Parentesco",
    department: "Seção 2 · Unidade 1",
    bonus: 80,
    questions: [
      { text: "Como se diz 'mãe' em inglês?", options:["Father","Mother","Sister","Brother"], answer:"B", xp:12,
        explanation:"Mother = mãe. Father = pai, Sister = irmã, Brother = irmão." },
      { text: "O que significa 'brother'?", options:["Irmã","Pai","Irmão","Mãe"], answer:"C", xp:12,
        explanation:"Brother = irmão. Sister é irmã." },
    ]
  },
  {
    title: "Números e Contagem",
    department: "Seção 2 · Unidade 2",
    bonus: 90,
    questions: [
      { text: "Como se escreve o número 5 em inglês?", options:["Four","Five","Six","Three"], answer:"B", xp:14,
        explanation:"Five = cinco. Four = quatro, Six = seis, Three = três." },
    ]
  },
];

const badges = [
  { id:"first_case", name:"Primeira Pista", cond:p=>p.casesSolved>=1,
    icon:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/></svg>' },
  { id:"three_cases", name:"Investigador Nato", cond:p=>p.casesSolved>=3,
    icon:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2l3 6 6 1-4.5 4 1 6L12 16l-5.5 3 1-6L3 9l6-1z"/></svg>' },
  { id:"streak5", name:"Sequência de 5", cond:p=>p.bestStreak>=5,
    icon:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M13.5 2c1 3.5-2.5 5-2.5 8a3 3 0 006 0c1.5 2 2 4.2 2 5.8A6.8 6.8 0 0112 22a6.8 6.8 0 01-7-6.2C5 10 8 8 8 4.5c2 1 3 2.5 3 4C11 5.5 12 3 13.5 2z"/></svg>' },
  { id:"level5", name:"Nível 5", cond:p=>Math.floor(p.xp/100)+1>=5,
    icon:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2l2.9 6.3L21 9l-5 4.6L17.5 21 12 17.3 6.5 21 8 13.6 3 9l6.1-.7z"/></svg>' },
  { id:"perfect", name:"100 Acertos", cond:p=>p.correctAnswers>=100,
    icon:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 6L9 17l-5-5"/></svg>' },
  { id:"all_cases", name:"Mestre Detetive", cond:p=>p.casesSolved>=cases.length,
    icon:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 15a4 4 0 100-8 4 4 0 000 8z"/><path d="M6 21l1.5-5M18 21l-1.5-5"/></svg>' },
];

let player = {
  unlockedCases: 1,
  lives: 3,
  xp: 0,
  totalAnswers: 0,
  correctAnswers: 0,
  streak: 0,
  bestStreak: 0,
  casesSolved: 0,
};

let currentCase = 0;
let currentQuestion = 0;
let currentEarnedXP = 0;
let answered = false;

/* =====================================================
   SCREEN MANAGEMENT
===================================================== */
const screens = {
  home: document.getElementById("homeScreen"),
  lesson: document.getElementById("lessonScreen"),
  result: document.getElementById("resultScreen"),
  profile: document.getElementById("profileScreen"),
};

function showScreen(name){
  Object.values(screens).forEach(s => s.classList.remove("active"));
  screens[name].classList.add("active");
  document.querySelectorAll(".nav-item").forEach(b => b.classList.remove("active"));
  if(name === "home") document.getElementById("casesNav").classList.add("active");
  if(name === "profile") document.getElementById("profileNav").classList.add("active");
}

/* =====================================================
   SAVE / LOAD
===================================================== */
function saveGame(){
  try{ localStorage.setItem("detectiveGameSaveV2", JSON.stringify(player)); }catch(e){}
}
function loadGame(){
  try{
    const save = localStorage.getItem("detectiveGameSaveV2");
    if(save) player = Object.assign(player, JSON.parse(save));
  }catch(e){}
}

/* =====================================================
   LEVEL / XP HELPERS
===================================================== */
function levelFromXP(xp){ return Math.floor(xp/100)+1; }
function xpIntoLevel(xp){ return xp%100; }

/* =====================================================
   TOP BAR
===================================================== */
function updateTopBar(){
  document.getElementById("topLives").textContent = player.lives;
  document.getElementById("topStreak").textContent = player.streak;
  document.getElementById("topXP").textContent = player.xp;
  document.getElementById("lessonLives").textContent = player.lives;
}

/* =====================================================
   JOURNEY MAP
===================================================== */
function renderJourney(){
  const track = document.getElementById("journeyTrack");
  track.innerHTML = "";
  cases.forEach((c, i) => {
    const solved = i < player.casesSolved;
    const isCurrent = i === player.unlockedCases - 1 && !solved;
    const unlocked = i < player.unlockedCases;

    const wrap = document.createElement("div");
    wrap.className = "journey-node-wrap";

    if(i > 0){
      const connector = document.createElement("div");
      connector.className = "journey-connector";
      const dotColor = i <= player.casesSolved ? "%236C5CE7" : "%23E4DEF7";
      connector.style.backgroundImage = `radial-gradient(circle, ${decodeURIComponent(dotColor)} 3px, transparent 3px)`;
      connector.style.backgroundSize = "6px 16px";
      wrap.appendChild(connector);
    }

    const btn = document.createElement("button");
    btn.className = "journey-node " + (solved ? "done" : isCurrent ? "current" : unlocked ? "unlocked" : "locked");

    let iconSVG;
    if(solved){
      iconSVG = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6L9 17l-5-5"/></svg>';
    } else if(unlocked){
      iconSVG = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><circle cx="10" cy="10" r="6.5"/><path d="M20 20l-5-5"/></svg>';
    } else {
      iconSVG = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="10" width="14" height="10" rx="2"/><path d="M8 10V7a4 4 0 018 0v3"/></svg>';
    }
    btn.innerHTML = iconSVG + (isCurrent ? '<span class="crown">⭐</span>' : '');

    if(unlocked) btn.addEventListener("click", () => startCase(i));

    const label = document.createElement("div");
    label.className = "journey-label";
    label.innerHTML = `${c.title}<span class="sub">${c.department}</span>` +
      (solved ? `<span class="journey-badge">✓ Resolvido</span>` : isCurrent ? `<span class="journey-badge">▶ Continuar</span>` : "");

    wrap.appendChild(btn);
    wrap.appendChild(label);
    track.appendChild(wrap);
  });
}

/* =====================================================
   START CASE
===================================================== */
function startCase(index){
  if(index >= player.unlockedCases) return;
  currentCase = index;
  currentQuestion = 0;
  currentEarnedXP = 0;
  answered = false;
  document.getElementById("caseTitle").textContent = cases[index].title;
  document.getElementById("caseDepartment").textContent = cases[index].department;
  showScreen("lesson");
  showQuestion();
}

/* =====================================================
   QUESTION RENDERING
===================================================== */
const letters = ["A","B","C","D"];

function showQuestion(){
  const gameCase = cases[currentCase];
  const question = gameCase.questions[currentQuestion];

  document.getElementById("questionText").textContent = question.text;
  document.getElementById("questionNumber").textContent = (currentQuestion+1) + "/" + gameCase.questions.length;

  const pct = (currentQuestion / gameCase.questions.length) * 100;
  document.getElementById("lessonProgress").style.width = pct + "%";

  const grid = document.getElementById("answersGrid");
  grid.innerHTML = "";
  question.options.forEach((opt, i) => {
    const b = document.createElement("button");
    b.className = "answer-btn";
    b.dataset.answer = letters[i];
    b.innerHTML = `<span class="opt-letter">${letters[i]}</span><span>${opt}</span>`;
    b.addEventListener("click", () => answerQuestion(letters[i]));
    grid.appendChild(b);
  });

  const card = document.getElementById("questionCard");
  card.style.animation = "none";
  void card.offsetWidth;
  card.style.animation = "screenIn .35s cubic-bezier(.22,1,.36,1)";

  answered = false;
  updateTopBar();
}

/* =====================================================
   ANSWER LOGIC
===================================================== */
function answerQuestion(answer){
  if(answered) return;
  answered = true;

  const question = cases[currentCase].questions[currentQuestion];
  player.totalAnswers++;

  const buttons = document.querySelectorAll(".answer-btn");
  buttons.forEach(btn => {
    btn.disabled = true;
    if(btn.dataset.answer === question.answer) btn.classList.add("correct");
  });

  const sheet = document.getElementById("feedbackSheet");
  const overlay = document.getElementById("overlayDim");
  const title = document.getElementById("feedbackTitle");
  const text = document.getElementById("feedbackText");
  const icon = document.getElementById("feedbackIcon");
  const xpChip = document.getElementById("feedbackXpChip");

  if(answer === question.answer){
    player.correctAnswers++;
    player.streak++;
    if(player.streak > player.bestStreak) player.bestStreak = player.streak;
    player.xp += question.xp;
    currentEarnedXP += question.xp;

    sheet.className = "feedback-sheet good";
    icon.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6L9 17l-5-5"/></svg>';
    title.textContent = "Pista encontrada!";
    text.textContent = question.explanation;
    xpChip.textContent = "+" + question.xp + " XP";
    xpChip.classList.remove("hidden");

    playMascot("correct", "Isso mesmo, ótimo trabalho! 🎉");
    playBurst();
  } else {
    player.lives = Math.max(0, player.lives - 1);
    player.streak = 0;

    const clicked = document.querySelector(`[data-answer="${answer}"]`);
    if(clicked) clicked.classList.add("wrong");

    sheet.className = "feedback-sheet bad";
    icon.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M18 6L6 18M6 6l12 12"/></svg>';
    title.textContent = "Quase lá!";
    text.textContent = "A resposta certa é " + question.answer + ". " + question.explanation;
    xpChip.classList.add("hidden");

    playMascot("wrong", "Hmm, vamos revisar essa pista. 🧐");
  }

  overlay.classList.add("show");
  sheet.classList.add("show");
  updateTopBar();
  saveGame();
}

function playMascot(type, speech){
  const m = document.getElementById("mascotHome");
  m.classList.remove("correct","wrong");
  void m.offsetWidth;
  m.classList.add(type);
  document.getElementById("mascotSpeech").textContent = speech;
  setTimeout(() => m.classList.remove(type), 650);
}

function playBurst(){
  const burst = document.getElementById("homeBurst");
  burst.classList.remove("play");
  void burst.offsetWidth;
  burst.classList.add("play");
}

/* =====================================================
   CONTINUE / NEXT QUESTION
===================================================== */
document.getElementById("continueButton").addEventListener("click", () => {
  document.getElementById("feedbackSheet").classList.remove("show");
  document.getElementById("overlayDim").classList.remove("show");
  setTimeout(nextQuestion, 200);
});

function nextQuestion(){
  currentQuestion++;
  if(currentQuestion >= cases[currentCase].questions.length){
    finishCase();
  } else {
    showQuestion();
  }
}

/* =====================================================
   FINISH CASE
===================================================== */
function finishCase(){
  const bonus = cases[currentCase].bonus;
  player.xp += bonus;
  currentEarnedXP += bonus;
  player.casesSolved = Math.max(player.casesSolved, currentCase + 1);

  if(currentCase + 1 >= player.unlockedCases && player.unlockedCases < cases.length){
    player.unlockedCases = currentCase + 2;
  }
  if(player.unlockedCases > cases.length) player.unlockedCases = cases.length;

  saveGame();
  updateTopBar();

  document.getElementById("earnedXP").textContent = "+" + currentEarnedXP + " XP";
  document.getElementById("resultCorrect").textContent = player.correctAnswers;
  document.getElementById("resultStreak").textContent = player.bestStreak;
  document.getElementById("resultLevel").textContent = levelFromXP(player.xp);

  showScreen("result");
  const confetti = document.getElementById("resultConfetti");
  confetti.classList.remove("play");
  void confetti.offsetWidth;
  confetti.classList.add("play");
}

/* =====================================================
   PROFILE
===================================================== */
function updateProfile(){
  const lvl = levelFromXP(player.xp);
  const into = xpIntoLevel(player.xp);

  document.getElementById("profileLevelBadge").textContent = lvl;
  document.getElementById("avatarXPFill").style.width = into + "%";
  document.getElementById("avatarXPCaption").textContent = into + " / 100 XP para o próximo nível";

  document.getElementById("profileCases").textContent = player.casesSolved;
  document.getElementById("profileCorrect").textContent = player.correctAnswers;
  document.getElementById("profileStreak").textContent = player.streak;
  const acc = player.totalAnswers > 0 ? Math.round((player.correctAnswers / player.totalAnswers) * 100) : 0;
  document.getElementById("profileAccuracy").textContent = acc + "%";

  const grid = document.getElementById("badgeGrid");
  grid.innerHTML = "";
  badges.forEach(b => {
    const unlocked = b.cond(player);
    const card = document.createElement("div");
    card.className = "badge-card " + (unlocked ? "unlocked" : "locked");
    card.innerHTML = `<div class="badge-icon">${b.icon}</div><div class="badge-name">${b.name}</div>`;
    grid.appendChild(card);
  });
}

/* =====================================================
   NAV EVENTS
===================================================== */
document.getElementById("resultButton").addEventListener("click", () => {
  showScreen("home");
  renderJourney();
  document.getElementById("mascotSpeech").textContent = "Vamos resolver o próximo caso? 🔍";
});
document.getElementById("backButton").addEventListener("click", () => {
  showScreen("home");
  renderJourney();
});
document.getElementById("casesNav").addEventListener("click", () => {
  showScreen("home");
  renderJourney();
});
document.getElementById("profileNav").addEventListener("click", () => {
  updateProfile();
  showScreen("profile");
});

/* =====================================================
   INIT
===================================================== */
loadGame();
updateTopBar();
renderJourney();
updateProfile();
showScreen("home");
</script>
</body>
</html>
