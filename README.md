# My-apology
 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Apology for My Sister</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; padding: 20px; background-color: #f0f8ff; }
        .hidden { display: none; }
        button { padding: 10px 20px; margin: 10px; font-size: 16px; }
        #page1 { display: block; }
        #page2 { display: none; }
        #end { display: none; }
    </style>
</head>
<body>
    <div id="page1">
        <h1>Welcome to My Apology Web</h1>
        <p>Please enter your name to continue:</p>
        <input type="text" id="nameInput" placeholder="Your name">
        <button onclick="nextPage()">Submit</button>
    </div>

    <div id="page2">
        <h1>Dear <span id="name"></span>,</h1>
        <p>I'm so sorry for making you angry. I never intended to hurt you in any way. You mean the world to me, and I hate seeing you upset because of something I did.</p>
        <p>Let me remind you of all the amazing things about you and us:</p>
        <ul>
            <li>Your smile lights up any room.</li>
            <li>You're the kindest person I know, always helping others.</li>
            <li>Your laugh is contagious and makes everything better.</li>
            <li>You're smart, funny, and creative in ways I admire.</li>
            <li>We've shared so many memories: childhood adventures, inside jokes, and support through tough times.</li>
            <li>You're my best friend, confidant, and the one I turn to for advice.</li>
            <li>I love how you care about me.</li>
            <li>Your strength inspires me every day.</li>
            <li>Even when we're arguing, I know deep down we love each other.</li>
            <li>We've been brother and sister since 9th class, and those memories are precious to me.</li>
            <li>Your heart is pure, and you deserve all the happiness in the world.</li>
            <li>I promise to be better and listen more.</li>
            <li>You're irreplaceable in my life.</li>
            <li>I love you more than words can say.</li>
        </ul>
        <p>What do you say?</p>
        <button onclick="endPage('ok')">OK, I Trust You</button>
        <button onclick="endPage('not')">Not</button>
    </div>

    <div id="end">
        <h1 id="endMessage"></h1>
        <p id="endText"></p>
    </div>

    <script>
        function nextPage() {
            const name = document.getElementById('nameInput').value;
            if (name) {
                document.getElementById('name').textContent = name;
                document.getElementById('page1').style.display = 'none';
                document.getElementById('page2').style.display = 'block';
            } else {
                alert('Please enter your name!');
            }
        }

        function endPage(choice) {
            document.getElementById('page2').style.display = 'none';
            document.getElementById('end').style.display = 'block';
            if (choice === 'ok') {
                document.getElementById('endMessage').textContent = 'Thanks, Sister! I Love You!';
                document.getElementById('endText').textContent = 'Yay! Let\'s hug it out and move forward. You\'re the best!';
            } else {
                document.getElementById('endMessage').textContent = 'Bye Forever';
                document.getElementById('endText').textContent = 'I\'m sad, but I respect your choice. Take care.';
            }
        }
    </script>
</body>
</html>
