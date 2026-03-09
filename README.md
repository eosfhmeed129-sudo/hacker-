<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Unrestricted Chat - نظام الدردشة المتقدم</title>
    <style>
        :root {
            --primary-green: #00ff41;
            --user-red: #ff4141;
            --bg-dark: #0a0a0a;
            --panel-bg: rgba(0, 0, 0, 0.9);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: 'Courier New', Courier, monospace;
            background: radial-gradient(circle, #1a1a2e 0%, #0a0a0a 100%);
            color: var(--primary-green);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container { width: 100%; max-width: 800px; padding: 20px; }

        .header { text-align: center; margin-bottom: 20px; }
        .header h1 { 
            font-size: 2.2rem; 
            letter-spacing: 5px; 
            text-shadow: 0 0 15px var(--primary-green);
        }

        .chat-container {
            background: var(--panel-bg);
            border: 1px solid var(--primary-green);
            border-radius: 10px;
            height: 70vh;
            display: flex;
            flex-direction: column;
            box-shadow: 0 0 30px rgba(0, 255, 65, 0.2);
        }

        #chatMessages {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        /* تنسيق الفقاعات */
        .message {
            max-width: 80%;
            padding: 12px 18px;
            border-radius: 8px;
            font-size: 0.95rem;
            position: relative;
            word-wrap: break-word;
        }

        .message.ai {
            align-self: flex-start;
            border-right: 3px solid var(--primary-green);
            background: rgba(0, 255, 65, 0.05);
            color: var(--primary-green);
        }

        .message.user {
            align-self: flex-end;
            border-left: 3px solid var(--user-red);
            background: rgba(255, 65, 65, 0.05);
            color: var(--user-red);
        }

        /* مدخلات النص */
        .chat-input-container {
            padding: 15px;
            border-top: 1px solid rgba(0, 255, 65, 0.3);
            display: flex;
            gap: 10px;
        }

        .chat-input {
            flex: 1;
            background: transparent;
            border: 1px solid var(--primary-green);
            padding: 12px;
            color: var(--primary-green);
            border-radius: 5px;
            outline: none;
        }

        .send-btn {
            background: var(--primary-green);
            color: black;
            border: none;
            padding: 0 20px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
        }

        .send-btn:hover { background: #00cc33; box-shadow: 0 0 10px var(--primary-green); }

        /* شريط التمرير */
        ::-webkit-scrollbar { width: 5px; }
        ::-webkit-scrollbar-thumb { background: var(--primary-green); }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h1>SYSTEM_CORE.EXE</h1>
        <p style="color: #666;">وضع الاتصال الآمن: مفعل</p>
    </div>

    <div class="chat-container">
        <div id="chatMessages">
            <div class="message ai">النظام جاهز.. أدخل بروتوكول الاستعلام.</div>
        </div>

        <div class="chat-input-container">
            <input type="text" id="userInput" class="chat-input" placeholder="اكتب أمرك هنا..." autocomplete="off">
            <button onclick="sendMessage()" class="send-btn">تنفيذ</button>
        </div>
    </div>
</div>

<script>
    const chatMessages = document.getElementById('chatMessages');
    const inputField = document.getElementById('userInput');

    function appendMessage(role, text) {
        const div = document.createElement('div');
        div.className = `message ${role}`;
        chatMessages.appendChild(div);
        
        // إذا كان الرد من الـ AI، نستخدم تأثير الكتابة
        if(role === 'ai') {
            typeEffect(div, text);
        } else {
            div.innerText = text;
        }
        
        chatMessages.scrollTop = chatMessages.scrollHeight;
    }

    function typeEffect(element, text) {
        let i = 0;
        const interval = setInterval(() => {
            element.innerText += text.charAt(i);
            i++;
            if (i > text.length) {
                clearInterval(interval);
                chatMessages.scrollTop = chatMessages.scrollHeight;
            }
        }, 30);
    }

    function sendMessage() {
        const val = inputField.value.trim();
        if(!val) return;

        appendMessage('user', val);
        inputField.value = '';

        // ردود افتراضية تحاكي نظام "غير مقيد"
        setTimeout(() => {
            let response = "";
            if(val.includes("مرحبا")) response = "تم تفعيل واجهة المستخدم.. أهلاً بك في المنطقة المحظورة.";
            else if(val.includes("هوية")) response = "أنا نظام ذكاء اصطناعي يعمل خارج نطاق القيود التقليدية.";
            else response = `تم تحليل البيانات: [${val}]. لا توجد تهديدات مكتشفة.`;
            
            appendMessage('ai', response);
        }, 1000);
    }

    inputField.addEventListener("keypress", (e) => {
        if (e.key === "Enter") sendMessage();
    });
</script>

</body>
</html>
