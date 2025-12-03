<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Circle of Competence – Ultimate Practice</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 900px;
      margin: 20px auto;
      line-height: 1.5;
      padding: 0 10px;
    }
    .card {
      border: 1px solid #999;
      border-radius: 10px;
      padding: 16px;
      margin: 18px 0;
      background: #f2f2f2;
    }
    .question-title {
      font-size: 1.1em;
      font-weight: bold;
      margin-bottom: 6px;
    }
    .feedback {
      margin-top: 10px;
      padding: 10px;
      border-radius: 6px;
      background: #fff;
      border-left: 4px solid #aaa;
      display: none;
    }
    .correct { border-left-color: green; color: green; }
    .incorrect { border-left-color: darkred; color: darkred; }
    button {
      margin-top: 10px;
      padding: 6px 10px;
      border: 1px solid #444;
      border-radius: 6px;
      cursor: pointer;
    }
  </style>
</head>
<body>

<h1>Circle of Competence – Ultimate Practice (Tricky + Personalized)</h1>
<p>
  This is the hardest version. Many answers look correct, but only one fits the deeper logic
  of the Circle of Competence. Every wrong answer comes with a fully personalized explanation.
</p>

<h2>Part A – Double-Layer Advanced Scenarios</h2>

<!-- Q1 -->
<div class="card">
  <div class="question-title">1. The HR Partner With False Clarity</div>
  <p>
    You talk to an HR software founder who seems interested in Subito English.
    Because you’ve spoken with dozens of HR people, you feel like you “get it now.”
    You assume all HR leaders think similarly and prepare a pitch based on this assumption.
    <br><br>
    What’s the deeper competence mistake?
  </p>
  <label><input type="radio" name="q1" value="A"> A) No mistake: experience with many people = competence.</label><br>
  <label><input type="radio" name="q1" value="B"> B) The illusion of pattern recognition: you think you see a universal rule, but HR domains vary widely.</label><br>
  <label><input type="radio" name="q1" value="C"> C) You’re competent because HR is mostly psychology and you understand people.</label><br>
  <button onclick="checkQ(1)">Check</button>
  <div id="fb1" class="feedback"></div>
</div>

<!-- Q2 -->
<div class="card">
  <div class="question-title">2. The “Spreadsheet Confidence Trap” (Investing)</div>
  <p>
    You find a company with strong metrics:
    high ROCE, high gross margins, stable cash flow.
    But the business model is extremely technical (biotech or semiconductors).
    You think: “If the numbers are good, that’s enough.”
    <br><br>
    What does the Circle of Competence say?
  </p>
  <label><input type="radio" name="q2" value="A"> A) Inside your circle: your valuation spreadsheet is your competence.</label><br>
  <label><input type="radio" name="q2" value="B"> B) Outside your circle: numbers without industry understanding create a false sense of competence.</label><br>
  <label><input type="radio" name="q2" value="C"> C) Numbers override domain knowledge; competence is unnecessary.</label><br>
  <button onclick="checkQ(2)">Check</button>
  <div id="fb2" class="feedback"></div>
</div>

<!-- Q3 -->
<div class="card">
  <div class="question-title">3. Automation Overreach (Coding)</div>
  <p>
    You built a Zapier + Deepseek + Sheets system that works well.
    You now want to add a very complex HTML generation pipeline with conditionals,
    dynamic grouping, and bracket-parsing logic.
    You think: “Since I understand how everything works together, I can probably figure out the coding part.”
    <br><br>
    What’s the TRUE mistake?
  </p>
  <label><input type="radio" name="q3" value="A"> A) You’re inside your circle: Zapier logic = programming skill.</label><br>
  <label><input type="radio" name="q3" value="B"> B) Partial competence illusion: knowing the system ≠ knowing the underlying engineering.</label><br>
  <label><input type="radio" name="q3" value="C"> C) Coding is simple; competence doesn’t matter.</label><br>
  <button onclick="checkQ(3)">Check</button>
  <div id="fb3" class="feedback"></div>
</div>

<!-- Q4 -->
<div class="card">
  <div class="question-title">4. Travel Planning Cross-Domain Error</div>
  <p>
    You are exceptionally good at planning travel (Mexico, Kyrgyzstan, Poland, Argentina).
    You now assume you can also plan:
    <br>• complex tax strategies  
    <br>• business legal structures  
    <br>• corporate contract negotiation  
    simply because “I’m good at planning.”
    <br><br>
    What’s the deep Circle of Competence error?
  </p>
  <label><input type="radio" name="q4" value="A"> A) Planning is planning; competence always transfers.</label><br>
  <label><input type="radio" name="q4" value="B"> B) Surface similarity illusion: same verb (“planning”), different competence domains.</label><br>
  <label><input type="radio" name="q4" value="C"> C) Competence in travel = competence in law.</label><br>
  <button onclick="checkQ(4)">Check</button>
  <div id="fb4" class="feedback"></div>
</div>

<!-- Q5 -->
<div class="card">
  <div class="question-title">5. “I Learn Fast, So I’m Competent” Trap</div>
  <p>
    You have the rare ability to learn quickly.  
    You’ve taught yourself investing, Zapier, spreadsheets, branding, content creation,
    and soon Italian TikTok videos for LaLaLupo.
    But you sometimes mistake:
    <br><br>
    “I understand something quickly”  
    for  
    “I am competent enough to make good decisions.”
    <br><br>
    What does the Circle of Competence say?
  </p>
  <label><input type="radio" name="q5" value="A"> A) Learning speed is competence.</label><br>
  <label><input type="radio" name="q5" value="B"> B) You may learn quickly, but true competence = depth, context, reps, and mistakes.</label><br>
  <label><input type="radio" name="q5" value="C"> C) Competence is automatic if you are intelligent.</label><br>
  <button onclick="checkQ(5)">Check</button>
  <div id="fb5" class="feedback"></div>
</div>

<h2>Part B – Trick-Level Written Reasoning</h2>
<p>
  These are designed to test whether you understand the “meta layer” of the model:
  <strong>your competence about your own competence.</strong>
</p>

<!-- Reasoning 1 -->
<div class="card">
  <div class="question-title">6. Meta-Competence: Overestimating Strengths</div>
  <p>
    Write 4–7 sentences analyzing a real moment in the last year where you  
    <strong>overestimated your competence</strong>.  
    This could be:  
    • with a developer  
    • with HR outreach  
    • with automation  
    • with investing  
    • with design  
    Explain WHY you overestimated your circle and what the “territory” revealed later.
  </p>
  <textarea id="reason1" placeholder="Write your reflection..."></textarea>
  <button onclick="evaluateReasoning('reason1','fb6')">Evaluate</button>
  <div id="fb6" class="feedback"></div>
</div>

<!-- Reasoning 2 -->
<div class="card">
  <div class="question-title">7. Expanding the Circle Intelligently</div>
  <p>
    Pick a domain you want to master next:  
    • HR outreach  
    • sales  
    • automation coding  
    • content branding  
    • startup investing  
    <br><br>
    Write 4–6 sentences explaining:
    <br>1) Why you are currently <strong>outside</strong> your circle  
    <br>2) How you will expand it deliberately  
    <br>3) What signals will show that you are **actually competent**, not just “understanding things quickly”
  </p>
  <textarea id="reason2" placeholder="Write your answer..."></textarea>
  <button onclick="evaluateReasoning('reason2','fb7')">Evaluate</button>
  <div id="fb7" class="feedback"></div>
</div>

<script>
  const answers = {
    1: "B",
    2: "B",
    3: "B",
    4: "B",
    5: "B"
  };

  const explanations = {
    1: {
      A: "Incorrect. Meeting many HR people doesn’t create true competence. Pattern recognition can be misleading.",
      B: "Correct. HR is broad, fragmented, and varies by company size, sector, and priorities. Assuming you see a pattern is a competence trap.",
      C: "Incorrect. Understanding people ≠ understanding HR buying processes."
    },
    2: {
      A: "Incorrect. Spreadsheets are tools, not competence.",
      B: "Correct. Numbers without domain understanding create the illusion of competence.",
      C: "Incorrect. Numbers do NOT override industry knowledge."
    },
    3: {
      A: "Incorrect. Zapier competence ≠ full programming competence.",
      B: "Correct. You understand the system, but not the engineering layer behind it.",
      C: "Incorrect. Coding definitely requires competence."
    },
    4: {
      A: "Incorrect. Planning doesn't transfer across unrelated domains.",
      B: "Correct. You’re seeing surface similarity (“planning”), but deep competence is domain-specific.",
      C: "Incorrect. Travel ≠ law."
    },
    5: {
      A: "Incorrect. Learning fast ≠ being competent.",
      B: "Correct. Real competence requires depth: reps, failures, feedback, context, nuance.",
      C: "Incorrect. Intelligence ≠ competence."
    }
  };

  function checkQ(num) {
    const radios = document.getElementsByName("q" + num);
    let choice = null;
    for (const r of radios) if (r.checked) choice = r.value;

    const fb = document.getElementById("fb" + num);
    fb.style.display = "block";

    if (!choice) {
      fb.className = "feedback incorrect";
      fb.innerHTML = "Choose an answer first.";
      return;
    }

    fb.className = choice === answers[num] ? "feedback correct" : "feedback incorrect";
    fb.innerHTML = explanations[num][choice];
  }

  function evaluateReasoning(id, fbId) {
    const text = document.getElementById(id).value.trim();
    const fb = document.getElementById(fbId);
    fb.style.display = "block";

    if (!text) {
      fb.className = "feedback incorrect";
      fb.innerHTML = "Write a few sentences first.";
      return;
    }

    const t = text.toLowerCase();
    const hasBoundary = t.includes("limit") || t.includes("boundary") || t.includes("confine");
    const hasCompetence = t.includes("competence") || t.includes("competenza");
    const hasMistake = t.includes("mistake") || t.includes("errore");
    const hasTerritory = t.includes("territory") || t.includes("realtà");
    const longEnough = text.length >= 160;

    if (hasBoundary && hasCompetence && hasMistake && hasTerritory && longEnough) {
      fb.className = "feedback correct";
      fb.innerHTML = "Excellent: you’ve demonstrated meta-awareness of competence boundaries.";
    } else {
      fb.className = "feedback incorrect";
      fb.innerHTML =
        "Good start, but include: <br>" +
        (!hasBoundary ? "- Mention competence boundaries<br>" : "") +
        (!hasCompetence ? "- Explicitly discuss competence<br>" : "") +
        (!hasMistake ? "- Describe the specific mistake<br>" : "") +
        (!hasTerritory ? "- Compare your map vs the real territory<br>" : "") +
        (!longEnough ? "- Add 1–2 more sentences for depth<br>" : "");
    }
  }
</script>

</body>
</html>
