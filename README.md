[page (1).html](https://github.com/user-attachments/files/22174024/page.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>fadil's flashcards</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; margin: 50px; }
    .card { 
      width: 300px; height: 200px; 
      margin: auto; padding: 20px; 
      border: 2px solid #333; border-radius: 12px;
      display: flex; align-items: center; justify-content: center;
      font-size: 20px; cursor: pointer;
    }
    .hidden { display: none; }
  </style>
</head>
<body>
  <h1>Flashcards</h1>
  <div id="flashcard" class="card">Click to see the answer</div>
  <button onclick="nextCard()">Next</button>

  <script>
    const cards = [
      {q: "What is encryption?", a: "Turning information into code readable only with a key/password."},
      {q: "What does a firewall do?", a: "Blocks unauthorized access to your network."},
      {q: "What is two-factor authentication?", a: "A login process requiring password plus another factor."}
    ];

    let current = 0;
    let showingAnswer = false;

    const cardEl = document.getElementById("flashcard");

    function showCard() {
      const card = cards[current];
      cardEl.textContent = showingAnswer ? card.a : card.q;
    }

    cardEl.addEventListener("click", () => {
      showingAnswer = !showingAnswer;
      showCard();
    });

    function nextCard() {
      current = (current + 1) % cards.length;
      showingAnswer = false;
      showCard();
    }

    // Load first card
    showCard();
  </script>
</body>
</html>
