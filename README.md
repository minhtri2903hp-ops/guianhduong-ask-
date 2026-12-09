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
      width: 220px;
      max-width: 100%;
      margin: 0 auto 18px;
      border-radius: 16px;
      overflow: hidden;
      background: #f0fdfa;
    }

    .miku-img {
      width: 100%;
      height: auto;
      display: block;
      object-fit: cover;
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
      <!-- Dán link trực tiếp đuôi .gif của Hatsune Miku vào src="..." bên dưới -->
      <img
        id="mikuGif"
        class="miku-img"
        src="https://media.tenor.com/images/hatsune-miku-cute.gif"
        alt="Hatsune Miku"
        onerror="this.style.display='none'; document.getElementById('gifFallback').style.display='block';"
      />
      <div id="gifFallback" style="display:none; padding: 14px; font-size: 0.9rem; color: #0d7a73;">
        (Chưa gắn link .gif trực tiếp — dán link ảnh GIF Miku vào mục <code>src</code> trong code là hiện ngay!)
      </div>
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
    let yesFontSize = 1; // rem
    let yesPadY = 12;    // px
    let yesPadX = 24;    // px

    const noTexts = [
      "Thật hả? :(",
      "Nghĩ kỹ lại đi mà...",
      "Đừng bấm nút này nữa!",
      "Miku buồn lắm đó nha",
      "Cho mình cơ hội đi mà",
      "Thôi đừng từ chối nữa...",
      "Bấm nút xanh bên kia đi!"
    ];

    noBtn.addEventListener("click", () => {
      // Đổi chữ nút từ chối
      noBtn.textContent = noTexts[Math.min(noClickCount, noTexts.length - 1)];
      noClickCount++;

      // Phóng to nút Đồng ý
      yesFontSize += 0.35;
      yesPadY += 5;
      yesPadX += 10;
      yesBtn.style.fontSize = yesFontSize + "rem";
      yesBtn.style.padding = yesPadY + "px " + yesPadX + "px";

      // Thu nhỏ dần nút Không nha
      const noScale = Math.max(0.35, 1 - noClickCount * 0.1);
      noBtn.style.transform = `scale(${noScale})`;

      // Bấm quá 8 lần thì nút Không nha biến mất hẳn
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
