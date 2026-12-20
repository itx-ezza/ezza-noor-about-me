# ezza-noor-about-me
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ezza Noor | About Me</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    font-family: Georgia, serif;
    background: linear-gradient(135deg, #f9dce9, #e4d9fa, #fce8f1);
}

.card {
    width: 370px;
    padding: 35px 28px;
    text-align: center;
    border-radius: 28px;
    background: linear-gradient(145deg, #fff9fc, #f1e5fa, #ffe9f1);
    border: 2px solid white;
    box-shadow: 0 15px 45px #a97eaa55;
    position: relative;
    animation: appear 1.2s ease;
}

.card::before {
    content: "";
    position: absolute;
    inset: 11px;
    border: 1px solid #e6b9d3;
    border-radius: 20px;
    pointer-events: none;
}

.tag {
    color: #b47caa;
    font-size: 11px;
    letter-spacing: 4px;
}

h1 {
    margin-top: 20px;
    font-size: 43px;
    color: #aa709f;
}

h1 span {
    color: #dc8fb3;
    font-style: italic;
}

.flower {
    font-size: 42px;
    color: #d88bb4;
    margin: 12px;
}

.intro {
    color: #886c87;
    font-size: 15px;
    line-height: 1.8;
    margin: 12px 0 22px;
}

.line {
    width: 70%;
    margin: auto;
    height: 1px;
    background: #d9a8c8;
}

h2 {
    margin: 20px 0 12px;
    font-size: 21px;
    color: #b477a1;
}

.details {
    color: #8f738b;
    font-size: 14px;
    line-height: 2;
}

.quote {
    margin-top: 22px;
    padding: 13px;
    background: #ffffff88;
    border-radius: 15px;
    color: #bd7fa5;
    font-style: italic;
    font-size: 14px;
}

.footer {
    margin-top: 20px;
    font-size: 12px;
    color: #b17d9f;
    letter-spacing: 2px;
}

.deco {
    position: fixed;
    font-size: 35px;
    color: white;
    animation: float 3s infinite ease-in-out;
}

.d1 { top: 12%; left: 12%; }
.d2 { bottom: 12%; right: 12%; }
.d3 { top: 20%; right: 12%; }

@keyframes float {
    50% { transform: translateY(-20px) rotate(15deg); }
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(35px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
</style>
</head>

<body>

<div class="deco d1">✧</div>
<div class="deco d2">♡</div>
<div class="deco d3">✦</div>

<div class="card">
    <p class="tag">✧ WELCOME TO MY WORLD ✧</p>

    <h1>It's <span>Me!</span></h1>

    <div class="flower">୨୧</div>

    <p class="intro">
        Hello! Welcome to my little corner of the internet.
        I'm Ezza Noor. I love creativity, beautiful designs
        and turning simple ideas into something special.
    </p>

    <div class="line"></div>

    <h2>♡ About Me ♡</h2>

    <div class="details">
        ✿ Name: Ezza Noor<br>
        ✿ Personality: Sweet & Creative<br>
        ✿ Hobbies: Coding & Designing<br>
        ✿ Favourite Vibe: Aesthetic & Peaceful<br>
        ✿ Dream: To create something amazing
    </div>

    <div class="quote">
        "I'm not perfect, I'm just uniquely me."
    </div>

    <p class="footer">MADE BY EZZA NOOR ♡</p>
</div>

</body>
</html>
