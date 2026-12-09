<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Miku Ask</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #e6f9f8;
      padding: 20px;
    }

    .card {
      background: #ffffff;
      border: 3px solid #39c5bb;
      border-radius: 24px;
      padding: 28px 24px;
      max-width: 440px;
      width: 100%;
      text-align: center;
      box-shadow: 0 12px 30px rgba(57, 197, 187, 0.22);
    }

    .miku-box {
      width: 190px;
      height: 190px;
      margin: 0 auto 18px;
      border-radius: 20px;
      background: #f0fdfa;
      border: 2px solid #b2ece8;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .miku-svg {
      width: 165px;
      height: 165px;
      animation: bounceMiku 1.6s ease-in-out infinite;
      transform-origin: bottom center;
    }

    @keyframes bounceMiku {
      0%, 100% {
        transform: translateY(0) scaleY(1);
      }
      50% {
        transform: translateY(-7px) scaleY(1.03);
      }
    }

    h1 {
      color: #0d7a73;
      font-size: 1.5rem;
      margin-bottom: 22px;
      line-height: 1.35;
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      justify-content: center;
      align-items: center;
      min-height: 60px;
    }

    button {
      padding: 12px 24px;
      font-size: 1rem;
      font-weight: 700;
      border: none;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    #yesBtn {
      background-color: #39c5bb;
      color: #fff;
    }

    #yesBtn:hover {
      background-color: #2aa89f;
    }

    #noBtn {
      background-color: #f1f3f5;
      color: #495057;
    }

    #noBtn:hover {
      background-color: #e2e6ea;
    }

    .message {
      margin-top: 18px;
      font-size: 1.15rem;
      font-weight: 700;
      color: #0d7a73;
      min-height: 28px;
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="miku-box">
      <svg class="miku-svg" viewBox="0 0 180 180" xmlns="http://www.w3.org/2000/svg">
        <!-- Tóc đuôi đôi trái & phải -->
        <path d="M45 48 C15 65, 12 125, 28 168 C38 145, 38 95, 52 68 Z" fill="#39c5bb" />
        <path d="M135 48 C165 65, 168 125, 152 168 C142 145, 142 95, 128 68 Z" fill="#39c5bb" />

        <!-- Áo & cà vạt -->
        <path d="M55 128 L125 128 L135 172 L45 172 Z" fill="#2b2d42" />
        <polygon points="82,130 98,130 93,156 87,156" fill="#39c5bb" />
        <rect x="85" y="128" width="10" height="6" rx="2" fill="#ff4d6d" />

        <!-- Đầu & mái -->
        <circle cx="90" cy="84" r="38" fill="#ffe5d9" />
        <path d="M52 78 C54 44, 126 44, 128 78 C116 62, 104 60, 96 74 C88 58, 66 60, 52 78 Z" fill="#39c5bb" />

        <!-- Kẹp tóc đỏ -->
        <rect x="48" y="64" width="10" height="6" rx="2" fill="#ff4d6d" />
        <rect x="122" y="64" width="10" height="6" rx="2" fill="#ff4d6d" />

        <!-- Mắt & miệng -->
        <ellipse cx="74" cy="88" rx="6" ry="8" fill="#1d9a91" />
        <circle cx="72" cy="85" r="2.2" fill="#ffffff" />
        <ellipse cx="106" cy="88" rx="6" ry="8" fill="#1d9a91" />
        <circle cx="104" cy="85" r="2.2" fill="#ffffff" />

        <!-- Má hồng -->
        <ellipse cx="64" cy="97" rx="6" ry="3.5" fill="#ff8fa3" opacity="0.7" />
        <ellipse cx="116" cy="97" rx="6" ry="3.5" fill="#ff8fa3" opacity="0.7" />

        <!-- Nụ cười -->
        <path d="M83 99 Q90 106 97 99" stroke="#c9184a" stroke-width="2.5" fill="none" stroke-linecap="round" />
      </svg>
    </div>

    <h1 id="question">Làm người yêu mình nhé?</h1>

    <div class="btn-group" id="btnGroup">
      <button id="yesBtn">Đồng ý</button>
      <button id="noBtn">Không nha</button>
    </div>

    <div class="message" id="msg"></div>
  </div>

  <script>
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const msg = document.getElementById("msg");
    const question = document.getElementById("question");
    const btnGroup = document.getElementById("btnGroup");

    let noClickCount = 0;
    let yesFontSize = 1;
    let yesPadY = 12;
    let yesPadX = 24;

    const noTexts = [
      "Thật hả? :(",
      "Nghĩ kỹ lại đi mà...",
      "Đừng bấm nút này nữa!",
      "Buồn lắm đó nha",
      "Cho mình cơ hội đi mà",
      "Thôi đừng từ chối nữa...",
      "Bấm nút xanh bên kia đi!"
    ];

    noBtn.addEventListener("click", () => {
      noBtn.textContent = noTexts[Math.min(noClickCount, noTexts.length - 1)];
      noClickCount++;

      yesFontSize += 0.35;
      yesPadY += 5;
      yesPadX += 10;
      yesBtn.style.fontSize = yesFontSize + "rem";
      yesBtn.style.padding = yesPadY + "px " + yesPadX + "px";

      const noScale = Math.max(0.35, 1 - noClickCount * 0.1);
      noBtn.style.transform = `scale(${noScale})`;

      if (noClickCount >= 8) {
        noBtn.style.display = "none";
      }
    });

    yesBtn.addEventListener("click", () => {
      question.textContent = "Biết ngay là sẽ đồng ý mà! 💙";
      msg.textContent = "Chốt đơn luôn rồi nha!";
      btnGroup.style.display = "none";
    });
  </script>
</body>
</html>
