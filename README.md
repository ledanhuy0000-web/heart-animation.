<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Trái tim rung động</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #fff0f5;
      margin: 0;
      overflow: hidden;
      font-family: Arial, sans-serif;
    }

    .heart {
      width: 150px;
      height: 150px;
      background: red;
      position: relative;
      transform: rotate(-45deg);
      animation: beat 1s infinite;
      margin-bottom: 80px;
    }

    .heart:before,
    .heart:after {
      content: "";
      width: 150px;
      height: 150px;
      background: red;
      border-radius: 50%;
      position: absolute;
    }

    .heart:before {
      top: -75px;
      left: 0;
    }

    .heart:after {
      left: 75px;
      top: 0;
    }

    @keyframes beat {
      0%, 100% { transform: scale(1) rotate(-45deg); }
      50% { transform: scale(1.2) rotate(-45deg); }
    }

    .circle-text {
      position: absolute;
      width: 300px;
      height: 300px;
      border-radius: 50%;
      animation: spin 10s linear infinite;
    }

    .circle-text span {
      position: absolute;
      transform-origin: 0 150px;
      font-size: 20px;
      color: darkred;
      font-weight: bold;
    }

    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
  </style>
</head>
<body>
  <div class="circle-text" id="circle"></div>
  <div class="heart"></div>

  <script>
    const text = "Em bé Giáng Sinh vui vẻ • ";
    const circle = document.getElementById("circle");

    for (let i = 0; i < text.length; i++) {
      const span = document.createElement("span");
      span.innerText = text[i];
      const angle = (360 / text.length) * i;
      span.style.transform = `rotate(${angle}deg) translate(150px) rotate(${angle * -1}deg)`;
      circle.appendChild(span);
    }
  </script>
</body>
</html>
