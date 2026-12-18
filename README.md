<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NoTrack AI</title>
    <style>
        body {
            font-family: Tahoma, sans-serif;
            background-color: #1c242f;
            color: white;
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            height: 100vh;
        }
        .header {
            background-color: #2b3540;
            padding: 15px;
            text-align: center;
            border-bottom: 1px solid #3a3f4a;
        }
        .chat-box {
            flex-grow: 1;
            overflow-y: auto;
            padding: 15px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .message {
            max-width: 80%;
            padding: 10px 15px;
            border-radius: 15px;
            line-height: 1.5;
        }
        .bot-msg {
            background-color: #3a3f4a;
            align-self: flex-start;
            border-bottom-left-radius: 2px;
        }
        .user-msg {
            background-color: #5e96c7;
            align-self: flex-end;
            border-bottom-right-radius: 2px;
        }
        .input-area {
            background-color: #1c242f;
            padding: 10px;
            display: flex;
            gap: 10px;
            border-top: 1px solid #3a3f4a;
        }
        input {
            flex-grow: 1;
            padding: 12px;
            border-radius: 20px;
            border: none;
            outline: none;
            background-color: #2b3540;
            color: white;
        }
        button {
            padding: 10px 20px;
            border-radius: 20px;
            border: none;
            background-color: #5e96c7;
            color: white;
            font-weight: bold;
            cursor: pointer;
        }
        button:active {
            opacity: 0.8;
        }
    </style>
</head>
<body>
    <div class="header">
        <h3>🤖 NoTrack Bot</h3>
    </div>
    
    <div class="chat-box" id="chatBox">
        <div class="message bot-msg">سلام! من هوش مصنوعی NoTrack هستم. هر چی بخوای بگو.</div>
    </div>

    <div class="input-area">
        <input type="text" id="userInput" placeholder="پیام خود را بنویسید..." onkeypress="handleEnter(event)">
        <button onclick="sendMessage()">ارسال</button>
    </div>

    <script>
        function handleEnter(e) {
            if(e.key === 'Enter') sendMessage();
        }

        function sendMessage() {
            const input = document.getElementById('userInput');
            const chatBox = document.getElementById('chatBox');
            const text = input.value.trim();
            
            if (!text) return;

            // نمایش پیام کاربر
            const userDiv = document.createElement('div');
            userDiv.className = 'message user-msg';
            userDiv.textContent = text;
            chatBox.appendChild(userDiv);
            
            input.value = "";
            chatBox.scrollTop = chatBox.scrollHeight;

            // شبیه‌سازی پاسخ (چون سرور نداریم، اینجا فقط نشون میدیم که کار میکنه)
            setTimeout(() => {
                const botDiv = document.createElement('div');
                botDiv.className = 'message bot-msg';
                botDiv.textContent = "پیام دریافت شد! 🚀 (اگر API متصل باشه، من الان جواب میدم)";
                chatBox.appendChild(botDiv);
                chatBox.scrollTop = chatBox.scrollHeight;
            }, 600);
        }
    </script>
</body>
</html>
