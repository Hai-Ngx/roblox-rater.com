<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Roblox Short Name Finder</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #1a1a1a;
            color: #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }
        .container {
            background-color: #252526;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            width: 100%;
            max-width: 500px;
            text-align: center;
        }
        h1 {
            color: #00a2ff;
            margin-bottom: 20px;
        }
        .form-group {
            margin-bottom: 15px;
            text-align: left;
        }
        label {
            display: block;
            margin-bottom: 5px;
            color: #ccc;
        }
        select, button {
            width: 100%;
            padding: 10px;
            border-radius: 5px;
            border: none;
            font-size: 16px;
        }
        select {
            background-color: #333;
            color: #fff;
        }
        button {
            background-color: #00a2ff;
            color: white;
            font-weight: bold;
            cursor: pointer;
            margin-top: 10px;
            transition: background 0.2s;
        }
        button:hover {
            background-color: #007ecc;
        }
        .result-zone {
            margin-top: 25px;
            text-align: left;
        }
        .name-item {
            background-color: #333;
            padding: 12px;
            margin-bottom: 10px;
            border-radius: 5px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .name-text {
            font-family: monospace;
            font-size: 18px;
            font-weight: bold;
            color: #2ecc71;
        }
        .check-btn {
            background-color: #e74c3c;
            color: white;
            padding: 5px 10px;
            border-radius: 3px;
            text-decoration: none;
            font-size: 13px;
            transition: 0.2s;
        }
        .check-btn:hover {
            background-color: #c0392b;
        }
        .note {
            font-size: 12px;
            color: #aaa;
            margin-top: 15px;
            line-height: 1.5;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Roblox Name Finder</h1>
    <p style="color: #aaa;">Generate and check rare, short usernames</p>
    
    <div class="form-group">
        <label for="lengthSelect">Name Length (Characters):</label>
        <select id="lengthSelect">
            <option value="3">3 Characters (Ultra Rare)</option>
            <option value="4" selected>4 Characters (Rare / Clean)</option>
            <option value="5">5 Characters</option>
        </select>
    </div>

    <div class="form-group">
        <label for="typeSelect">Character Filter:</label>
        <select id="typeSelect">
            <option value="pure">Letters Only (No Numbers)</option>
            <option value="letterFirst">Letter First (Numbers/Underscores allowed after)</option>
        </select>
    </div>

    <button onclick="generateNames()">Generate Suggestions</button>

    <div class="result-zone" id="resultZone" style="display: none;">
        <h3>Suggested Usernames:</h3>
        <div id="namesList"></div>
        <p class="note">⚠️ <b>How to check:</b> Click <b>"Check 🔍"</b> to open the official Roblox API endpoint in a new tab. If it shows <code style="color:#2ecc71">"Username is valid"</code>, the name is <b>available</b>! If it shows an error, try another one.</p>
    </div>
</div>

<script>
    function generateNames() {
        const length = parseInt(document.getElementById('lengthSelect').value);
        const type = document.getElementById('typeSelect').value;
        const letters = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
        const numbers = '0123456789';
        const allChars = letters + numbers + '_'; 

        let namesContainer = document.getElementById('namesList');
        namesContainer.innerHTML = ''; 

        // Generates 5 random names based on the filters
        for (let i = 0; i < 5; i++) {
            let resultName = '';
            
            // First character is always a letter to prevent names starting with numbers
            resultName += letters.charAt(Math.floor(Math.random() * letters.length));

            // Generate the remaining characters
            for (let j = 1; j < length; j++) {
                if (type === 'pure') {
                    resultName += letters.charAt(Math.floor(Math.random() * letters.length));
                } else {
                    resultName += allChars.charAt(Math.floor(Math.random() * allChars.length));
                }
            }

            let nameItem = document.createElement('div');
            nameItem.className = 'name-item';
            
            // Direct official Roblox validation link
            let checkUrl = `https://auth.roblox.com/v1/usernames/validate?username=${resultName}&birthday=2000-01-01`;

            nameItem.innerHTML = `
                <span class="name-text">${resultName}</span>
                <a href="${checkUrl}" target="_blank" class="check-btn">Check 🔍</a>
            `;
            
            namesContainer.appendChild(nameItem);
        }

        document.getElementById('resultZone').style.display = 'block';
    }
</script>

</body>
</html>
