<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Hand Sign Language iPad Demo</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #f4f4f4;
      margin: 0;
      padding: 20px;
    }

    video {
      width: 90%;
      max-width: 500px;
      border: 3px solid #333;
      border-radius: 10px;
      margin: 20px 0;
    }

    button {
      background: #0a84ff;
      color: white;
      border: none;
      padding: 15px 25px;
      font-size: 18px;
      border-radius: 8px;
      cursor: pointer;
    }

    button:hover {
      background: #0066cc;
    }
  </style>
</head>
<body>
  <h1>Hand Sign Language Demo</h1>
  <p>Video wajah dari kamera iPad:</p>

  <!-- Kamera -->
  <video id="camera" autoplay playsinline></video>

  <br>
  <!-- Tombol bicara -->
  <button onclick="speak()">Mulai Bicara</button>

  <script>
    // Aktifkan kamera
    const video = document.getElementById("camera");
    navigator.mediaDevices.getUserMedia({ video: true })
      .then(stream => {
        video.srcObject = stream;
      })
      .catch(err => {
        alert("Kamera tidak bisa diakses: " + err);
      });

    // Fungsi untuk bicara
    function speak() {
      const text = "Hello, nama saya Stephani Erenza, I love you";
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = "en-US"; // bahasa Inggris
      speechSynthesis.speak(utterance);
    }
  </script>
</body>
</html>
