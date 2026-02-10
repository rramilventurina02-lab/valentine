<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Valentine Card</title>

<style>
  body {
    height: 100vh;
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(#ffd6e8, #ffeef5);
    font-family: "Segoe UI", sans-serif;
  }

  .card {
    background: #fff;
    width: 360px;
    padding: 20px;
    border-radius: 20px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    text-align: center;
    position: relative;
  }

  .photo {
    width: 100%;
    border-radius: 14px;
    margin-bottom: 15px;
  }

  h2 {
    color: #c9184a;
    margin-bottom: 25px;
  }

  .buttons {
    position: relative;
    height: 60px;
  }

  button {
    padding: 10px 22px;
    font-size: 16px;
    border: none;
    border-radius: 30px;
    cursor: pointer;
  }

  #yes {
    background: #ff4d6d;
    color: white;
  }

  #no {
    background: #f1f3f5;
    color: #555;
    position: absolute;
    left: 200px;
  }

  .heart {
    position: absolute;
    color: pink;
    font-size: 18px;
    opacity: 0.6;
  }
</style>
</head>

<body>

<div class="card">
  <span class="heart" style="top:10px; left:30px;">💗</span>
  <span class="heart" style="top:20px; right:40px;">💖</span>

  <!-- Replace src with your image -->
  <img src="https://via.placeholder.com/350x200" class="photo">

  <h2>Will you be my Valentine? 💖</h2>

  <div class="buttons">
    <button id="yes" onclick="yesClick()">Yes</button>
    <button id="no">No</button>
  </div>
</div>

<script>
  const noBtn = document.getElementById("no");

  noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * 200;
    const y = Math.random() * 40;

    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  });

  function yesClick() {
    alert("Yay! 💕 I knew it 😍");
  }
</script>

</body>
</html>

