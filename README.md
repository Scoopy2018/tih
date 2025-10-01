  </style>
</head>
<body>
  <div class="container" id="opening">
    <h2>Hai, Jiaaw! 🐱✨</h2>
    <p>Aku punya sesuatu yang spesial nih, lihat deh!</p>
    <button id="showMessageBtn">Buka Pesan Rahasia</button>
  </div>
  <div class="container hidden" id="letterContainer">
    <div class="letter">
      <h3>UNTUK PEREMPUAN PAJAK PATI 💕</h3>
      <p>
        We both tried, we both cared. Even when we stumbled at the end, it doesn't mean our story is over. One year with you, Annisa Puji Wulandari, has shown me that love isn't about being perfect, but about choosing each other again and again. We once promised to walk side by side, and I still believe in that promise. No matter how hard it gets, I'll always choose you, over and over, in every lifetime.
      </p>
    </div>
    <p class="footer">Dengan cinta yang selalu ada 💫</p>
  </div>
  <script>
    const btn = document.getElementById('showMessageBtn');
    const opening = document.getElementById('opening');
    const letterContainer = document.getElementById('letterContainer');
    btn.addEventListener('click', () => {
      opening.classList.add('hidden');
      letterContainer.classList.remove('hidden');
    });
  </script>
</body>
</html>
