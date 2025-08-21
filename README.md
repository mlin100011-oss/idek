# idek
unknown 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Do I like u?</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">
    <style>
        .buttons-container {
            position: relative;
            width: 300px;
            height: 150px;
            margin: 0 auto;
        }
        #no-btn {
            position: absolute;
            transition: all 0.2s ease;
        }
        #thinking {
            display: none;
            text-align: center;
            margin-top: 50px;
        }
        #rickroll {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background: black;
            z-index: 9999;
        }
        #rickroll iframe {
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body>

    <div class="container text-center mt-10">
        <!-- Initial question container -->
        <div id="question-container">
            <div class="gif-container mb-4">
                <img src="/imagenes/img1.gif" alt="Initial GIF" class="mx-auto">
            </div>
            <h2 class="text-2xl font-bold mb-4 text-gray-800">Do I like u?</h2>
            <div class="buttons-container">
                <button id="yes-btn" class="px-4 py-2 bg-green-500 text-white rounded-lg">Yes</button>
                <button id="no-btn" class="px-4 py-2 bg-red-500 text-white rounded-lg">No</button>
            </div>
        </div>

        <!-- "You think so?" screen -->
        <div id="thinking">
            <h2 class="text-2xl font-bold text-gray-800">You think so?</h2>
        </div>
    </div>

    <!-- Rickroll surprise -->
    <div id="rickroll">
        <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1&mute=0"
                frameborder="0" allow="autoplay; fullscreen; encrypted-media" allowfullscreen></iframe>
    </div>

    <script>
        const noBtn = document.getElementById("no-btn");
        const yesBtn = document.getElementById("yes-btn");
        const questionContainer = document.getElementById("question-container");
        const thinking = document.getElementById("thinking");
        const rickroll = document.getElementById("rickroll");

        // Make "No" button run away
        noBtn.addEventListener("mouseover", () => {
            const container = noBtn.parentElement;
            const containerWidth = container.offsetWidth - noBtn.offsetWidth;
            const containerHeight = container.offsetHeight - noBtn.offsetHeight;

            const randomX = Math.floor(Math.random() * containerWidth);
            const randomY = Math.floor(Math.random() * containerHeight);

            noBtn.style.left = `${randomX}px`;
            noBtn.style.top = `${randomY}px`;
        });

        // When clicking "Yes"
        yesBtn.addEventListener("click", () => {
            // Hide the question
            questionContainer.classList.add("hidden");
            // Show "You think so?"
            thinking.style.display = "block";

            // After 3s, rickroll
            setTimeout(() => {
                thinking.style.display = "none";
                rickroll.style.display = "block";
            }, 3000);
        });
    </script>

</body>
</html>