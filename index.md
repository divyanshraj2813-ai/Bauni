<!DOCTYPE html>

<html lang="hi">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Happy Birthday TrisHu! 🌸</title>

    <style>

        * {

            margin: 0;

            padding: 0;

            box-sizing: border-box;

        }



        body {

            background: linear-gradient(135deg, #ffe5ec, #ffc2d1);

            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;

            min-height: 100vh;

            display: flex;

            justify-content: center;

            align-items: center;

            overflow-x: hidden;

            text-align: center;

            padding: 20px 0;

        }



        .card {

            background: rgba(255, 255, 255, 0.85);

            padding: 30px 25px;

            border-radius: 20px;

            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);

            backdrop-filter: blur(10px);

            max-width: 450px;

            width: 90%;

            z-index: 10;

            animation: fadeIn 1.5s ease-in-out;

        }



        /* नई जोड़ी गई इमेज का स्टाइल */

        .birthday-img {

            width: 100%;

            max-width: 250px;

            height: auto;

            border-radius: 15px;

            margin: 15px 0;

            box-shadow: 0 5px 15px rgba(0,0,0,0.1);

            object-fit: cover;

        }



        h1 {

            color: #ff477e;

            font-size: 2.2rem;

            margin-bottom: 10px;

            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);

        }



        .emojis {

            font-size: 1.8rem;

            margin-bottom: 10px;

            animation: bounce 2s infinite;

        }



        p {

            color: #4a4a4a;

            font-size: 1.05rem;

            line-height: 1.6;

            margin-bottom: 20px;

        }



        .btn {

            background: #ff477e;

            color: white;

            border: none;

            padding: 12px 25px;

            font-size: 1rem;

            border-radius: 25px;

            cursor: pointer;

            transition: transform 0.2s, background 0.2s;

            box-shadow: 0 5px 15px rgba(255, 71, 126, 0.4);

        }



        .btn:hover {

            background: #ff7096;

            transform: scale(1.05);

        }



        #surprise-text {

            display: none;

            margin-top: 20px;

            color: #d90429;

            font-weight: bold;

            font-size: 1.2rem;

            animation: popUp 0.5s ease-in-out forwards;

        }



        /* Animations */

        @keyframes fadeIn {

            from { opacity: 0; transform: translateY(20px); }

            to { opacity: 1; transform: translateY(0); }

        }



        @keyframes bounce {

            0%, 100% { transform: translateY(0); }

            50% { transform: translateY(-10px); }

        }



        @keyframes popUp {

            from { transform: scale(0); opacity: 0; }

            to { transform: scale(1); opacity: 1; }

        }



        /* Confetti Effect */

        .confetti {

            position: absolute;

            top: -20px;

            position: fixed;

            animation: fall linear forwards;

            pointer-events: none;

        }



        @keyframes fall {

            to {

                transform: translateY(105vh) rotate(360deg);

            }

        }

    </style>

</head>

<body>



    <div class="card">

        <div class="emojis">🌸🌺🌹</div>

        <h1>Happy Birthday, TrisHu!</h1>

        

        <!-- Bauni🤣🤣🤣👈 -->

        <img class="birthday-img" src= /mnt/data/Messenger_creation_7C92395E-F746-48C7-AF2D-0C0D01F3A12A.png alt="Birthday Cake">



        <div class="emojis">🧊🍫👈</div>

        <p>आपके इस खास दिन पर ढेर सारी खुशियां, हंसी और मीठी यादें मिलें! यह साल आपके जीवन में सफलता और चमक लेकर आए। हमेशा मुस्कुराती रहो! ✨</p>

        

        <button class="btn" onclick="showSurprise()">यहाँ क्लिक करें! 🎁</button>

        <p id="surprise-text">Have a blast and a wonderful year ahead! 🥳🎉</p>

    </div>



    <script>

        function showSurprise() {

            const text = document.getElementById('surprise-text');

            text.style.display = 'block';

            createConfettiStorm();

        }



        const emojis = ['🌸', '🌺', '🌹', '🍫', '✨', '💖'];



        function createConfetti() {

            const confetti = document.createElement('div');

            confetti.classList.add('confetti');

            confetti.innerText = emojis[Math.floor(Math.random() * emojis.length)];

            

            confetti.style.left = Math.random() * 100 + 'vw';

            confetti.style.animationDuration = Math.random() * 3 + 2 + 's'; 

            confetti.style.fontSize = Math.random() * 20 + 16 + 'px';

            

            document.body.appendChild(confetti);



            setTimeout(() => {

                confetti.remove();

            }, 5000);

        }



        setInterval(createConfetti, 300);



        function createConfettiStorm() {

            for(let i=0; i<30; i++) {

                setTimeout(createConfetti, i * 50);

            }

        }

    </script>

</body>

</html>



