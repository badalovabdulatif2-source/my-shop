<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI Чат</title>
  <style>
    body { font-family: Arial; display: flex; justify-content: center; padding: 50px; background: #f5f5f5; }
    .chat-container { width: 100%; max-width: 600px; background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
    .messages { height: 400px; overflow-y: auto; border: 1px solid #ddd; padding: 10px; margin-bottom: 10px; border-radius: 5px; background: #f9f9f9; }
    .message { margin: 10px 0; }
    .message.user { text-align: right; color: blue; }
    .message.bot { text-align: left; color: green; }
    input { width: calc(100% - 100px); padding: 10px; }
    button { padding: 10px; width: 80px; }
  </style>
</head>
<body>
  <div class="chat-container">
    <div class="messages" id="messages"></div>
    <input type="text" id="userInput" placeholder="Напиши сообщение...">
    <button onclick="sendMessage()">Отправить</button>
  </div>
  <script src="script.js"></script>
</body>
</html> provide 
write simple answers 
class= "masseg" id='message"
