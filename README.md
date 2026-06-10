# sea-archivess
my AI storytelling website
index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0a1628">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>Sea Archives 💗</title>
    <style>
        :root {
            --bg: #0a1628;
            --surface: #0f1f3a;
            --surface2: #162d50;
            --primary: #4da6ff;
            --primary-glow: #7ec8ff;
            --accent: #ff7eb3;
            --accent2: #ffb8d4;
            --text: #e0eaf5;
            --text2: #7b93b0;
            --danger: #ff6b7a;
            --success: #4dd4ac;
            --border: #1a3355;
            --radius: 18px;
            --radius-sm: 12px;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: var(--bg);
            background-image: 
                radial-gradient(ellipse at 20% 20%, rgba(77, 166, 255, 0.06) 0%, transparent 50%),
                radial-gradient(ellipse at 80% 80%, rgba(255, 126, 179, 0.06) 0%, transparent 50%);
            color: var(--text);
            height: 100vh;
            height: 100dvh;
            overflow: hidden;
            -webkit-tap-highlight-color: transparent;
        }
        /* ========== SCREENS ========== */
        .screen {
            display: none;
            height: 100%;
            flex-direction: column;
        }
        .screen.active {
            display: flex;
        }
        /* ========== CHARACTER SELECT ========== */
        #charSelectScreen {
            padding: 20px;
            overflow-y: auto;
        }
        .top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 24px;
            position: sticky;
            top: 0;
            background: var(--bg);
            padding: 16px 0;
            z-index: 10;
            backdrop-filter: blur(10px);
        }
        .logo {
            font-size: 1.7rem;
            font-weight: 800;
            background: linear-gradient(135deg, #4da6ff, #7ec8ff, #ff7eb3);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: -0.5px;
        }
        .logo-emoji {
            font-size: 1.8rem;
        }
        .btn {
            border: none;
            padding: 12px 20px;
            border-radius: var(--radius-sm);
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            transition: all 0.25s;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .btn:active { transform: scale(0.96); }
        .btn-primary {
            background: linear-gradient(135deg, #4da6ff, #7ec8ff);
            color: #0a1628;
            box-shadow: 0 4px 20px rgba(77, 166, 255, 0.25);
        }
        .btn-secondary {
            background: var(--surface2);
            color: var(--text);
            border: 1px solid var(--border);
        }
        .btn-small {
            padding: 8px 14px;
            font-size: 0.8rem;
        }
        .btn-icon {
            background: transparent;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            padding: 8px;
            border-radius: 50%;
            width: 44px;
            height: 44px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text2);
            transition: all 0.2s;
        }
        .btn-icon:hover, .btn-icon:active {
            color: var(--primary);
            background: rgba(77, 166, 255, 0.1);
        }
        .char-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(155px, 1fr));
            gap: 16px;
            padding-bottom: 40px;
        }
        .char-card {
            background: var(--surface);
            border-radius: var(--radius);
            padding: 20px 16px;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        .char-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #4da6ff, #ff7eb3);
            opacity: 0;
            transition: opacity 0.3s;
        }
        .char-card:hover::before, .char-card:active::before {
            opacity: 1;
        }
        .char-card:hover, .char-card:active {
            border-color: rgba(77, 166, 255, 0.3);
            box-shadow: 0 8px 40px rgba(77, 166, 255, 0.12);
            transform: translateY(-3px);
        }
        .char-avatar {
            width: 75px;
            height: 75px;
            border-radius: 50%;
            margin: 0 auto 12px;
            object-fit: cover;
            background: var(--surface2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.2rem;
            border: 3px solid var(--border);
            transition: border-color 0.3s;
        }
        .char-card:hover .char-avatar {
            border-color: rgba(77, 166, 255, 0.5);
        }
        .char-avatar img {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
        }
        .char-name {
            font-weight: 700;
            font-size: 1rem;
            margin-bottom: 4px;
            color: var(--text);
        }
        .char-role {
            font-size: 0.75rem;
            color: var(--text2);
        }
        .char-messages-badge {
            font-size: 0.65rem;
            color: var(--primary-glow);
            margin-top: 6px;
        }
        .char-delete {
            position: absolute;
            top: 8px;
            right: 8px;
            background: rgba(255, 107, 122, 0.9);
            border: none;
            color: white;
            width: 26px;
            height: 26px;
            border-radius: 50%;
            font-size: 0.8rem;
            cursor: pointer;
            opacity: 0;
            transition: opacity 0.2s;
            z-index: 2;
        }
        .char-card:hover .char-delete, .char-card:active .char-delete {
            opacity: 1;
        }
        .empty-chars {
            text-align: center;
            padding: 60px 20px;
            color: var(--text2);
            grid-column: 1 / -1;
        }
        .empty-chars .emoji {
            font-size: 5rem;
            display: block;
            margin-bottom: 16px;
            animation: float 3s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        .empty-chars h3 {
            font-size: 1.3rem;
            color: var(--text);
            margin-bottom: 8px;
        }
        /* ========== CHAT SCREEN ========== */
        #chatScreen {
            height: 100%;
        }
        .chat-header {
            background: var(--surface);
            padding: 14px 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 10;
            backdrop-filter: blur(10px);
        }
        .chat-header .char-avatar {
            width: 44px;
            height: 44px;
            margin: 0;
            font-size: 1.4rem;
            flex-shrink: 0;
        }
        .chat-header-info {
            flex: 1;
            min-width: 0;
        }
        .chat-header-name {
            font-weight: 700;
            font-size: 1.05rem;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .chat-header-status {
            font-size: 0.72rem;
            color: var(--success);
            display: flex;
            align-items: center;
            gap: 4px;
        }
        .chat-header-status::before {
            content: '';
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background: var(--success);
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.4; }
        }
        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 16px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            -webkit-overflow-scrolling: touch;
            background: 
                radial-gradient(ellipse at 50% 0%, rgba(77, 166, 255, 0.03) 0%, transparent 60%);
        }
        .message {
            display: flex;
            gap: 10px;
            max-width: 88%;
            animation: fadeIn 0.35s ease;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .message.user {
            align-self: flex-end;
            flex-direction: row-reverse;
        }
        .message-avatar {
            width: 34px;
            height: 34px;
            border-radius: 50%;
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9rem;
            background: var(--surface2);
            border: 1px solid var(--border);
        }
        .message-avatar img {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
        }
        .message-bubble {
            padding: 12px 16px;
            border-radius: 20px;
            font-size: 0.95rem;
            line-height: 1.55;
            word-break: break-word;
        }
        .message.user .message-bubble {
            background: linear-gradient(135deg, #4da6ff, #3d8ed9);
            color: white;
            border-bottom-right-radius: 6px;
            box-shadow: 0 2px 12px rgba(77, 166, 255, 0.2);
        }
        .message.ai .message-bubble {
            background: var(--surface);
            color: var(--text);
            border-bottom-left-radius: 6px;
            border: 1px solid var(--border);
        }
        .message .timestamp {
            font-size: 0.65rem;
            color: var(--text2);
            margin-top: 5px;
            text-align: right;
        }
        .typing-indicator {
            display: none;
            align-items: center;
            gap: 5px;
            padding: 12px 18px;
            background: var(--surface);
            border-radius: 20px;
            align-self: flex-start;
            border: 1px solid var(--border);
            border-bottom-left-radius: 6px;
        }
        .typing-indicator.active {
            display: flex;
        }
        .typing-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: var(--primary-glow);
            animation: bounce 1.4s infinite ease-in-out;
        }
        .typing-dot:nth-child(1) { animation-delay: 0s; }
        .typing-dot:nth-child(2) { animation-delay: 0.2s; }
        .typing-dot:nth-child(3) { animation-delay: 0.4s; }
        @keyframes bounce {
            0%, 80%, 100% { transform: scale(0.5); opacity: 0.3; }
            40% { transform: scale(1); opacity: 1; }
        }
        .chat-input-area {
            background: var(--surface);
            padding: 12px 16px;
            display: flex;
            gap: 10px;
            border-top: 1px solid var(--border);
            align-items: flex-end;
        }
        .chat-input-area textarea {
            flex: 1;
            border: 1px solid var(--border);
            background: var(--surface2);
            color: var(--text);
            border-radius: 24px;
            padding: 12px 18px;
            font-size: 0.95rem;
            resize: none;
            max-height: 120px;
            font-family: inherit;
            outline: none;
            transition: border-color 0.2s;
        }
        .chat-input-area textarea:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(77, 166, 255, 0.1);
        }
        .chat-input-area textarea::placeholder {
            color: var(--text2);
        }
        .send-btn {
            background: linear-gradient(135deg, #4da6ff, #7ec8ff);
            border: none;
            color: #0a1628;
            width: 48px;
            height: 48px;
            border-radius: 50%;
            font-size: 1.3rem;
            cursor: pointer;
            flex-shrink: 0;
            transition: all 0.25s;
            font-weight: 700;
        }
        .send-btn:active { transform: scale(0.88); }
        .send-btn:disabled {
            background: var(--surface2);
            color: var(--text2);
            cursor: not-allowed;
        }
        /* ========== CREATE/EDIT MODAL ========== */
        .modal-overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(5, 12, 25, 0.85);
            backdrop-filter: blur(6px);
            z-index: 100;
            align-items: flex-end;
            justify-content: center;
        }
        .modal-overlay.active {
            display: flex;
        }
        .modal {
            background: var(--surface);
            border-radius: 28px 28px 0 0;
            padding: 28px 20px;
            width: 100%;
            max-width: 500px;
            max-height: 88vh;
            overflow-y: auto;
            animation: slideUp 0.35s ease;
            border-top: 2px solid var(--border);
        }
        @keyframes slideUp {
            from { transform: translateY(100%); }
            to { transform: translateY(0); }
        }
        .modal h2 {
            font-size: 1.5rem;
            margin-bottom: 22px;
            text-align: center;
            background: linear-gradient(135deg, #4da6ff, #ff7eb3);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .form-group {
            margin-bottom: 16px;
        }
        .form-group label {
            display: block;
            font-size: 0.82rem;
            font-weight: 600;
            color: var(--primary-glow);
            margin-bottom: 6px;
            text-transform: uppercase;
            letter-spacing: 0.8px;
        }
        .form-group input, .form-group textarea, .form-group select {
            width: 100%;
            padding: 12px 16px;
            border-radius: var(--radius-sm);
            border: 1px solid var(--border);
            background: var(--surface2);
            color: var(--text);
            font-size: 0.95rem;
            font-family: inherit;
            outline: none;
            transition: all 0.2s;
        }
        .form-group textarea {
            resize: vertical;
            min-height: 80px;
        }
        .form-group input:focus, .form-group textarea:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(77, 166, 255, 0.08);
        }
        .form-group input::placeholder, .form-group textarea::placeholder {
            color: #4a6080;
        }
        .image-upload-area {
            text-align: center;
        }
        .image-preview {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            object-fit: cover;
            margin: 0 auto 12px;
            display: block;
            background: var(--surface2);
            border: 3px solid var(--border);
            transition: border-color 0.3s;
        }
        .image-preview:hover {
            border-color: var(--primary);
        }
        .image-placeholder {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            margin: 0 auto 12px;
            background: var(--surface2);
            border: 3px dashed var(--border);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            cursor: pointer;
            transition: all 0.3s;
        }
        .image-placeholder:hover {
            border-color: var(--primary);
            background: rgba(77, 166, 255, 0.05);
        }
        .modal-buttons {
            display: flex;
            gap: 10px;
            margin-top: 24px;
        }
        .modal-buttons .btn {
            flex: 1;
            justify-content: center;
        }
        /* ========== SETTINGS BAR ========== */
        .settings-bar {
            display: flex;
            gap: 8px;
            padding: 10px 0;
            margin-bottom: 8px;
            align-items: center;
            flex-wrap: wrap;
        }
        .api-key-input {
            background: var(--surface2);
            border: 1px solid var(--border);
            color: var(--text);
            padding: 10px 14px;
            border-radius: 24px;
            font-size: 0.8rem;
            width: 190px;
            outline: none;
            transition: all 0.2s;
        }
        .api-key-input:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(77, 166, 255, 0.08);
        }
        .api-key-input::placeholder {
            color: #4a6080;
        }
        .api-link {
            font-size: 0.7rem;
            color: var(--text2);
            align-self: center;
            text-decoration: none;
        }
        .api-link a {
            color: var(--accent2);
            text-decoration: underline;
        }
        /* Scrollbar */
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }
    </style>
</head>
<body>

    <!-- ==================== CHARACTER SELECT SCREEN ==================== -->
    <div class="screen active" id="charSelectScreen">
        <div class="top-bar">
            <span class="logo"><span class="logo-emoji">🌊</span> Sea Archives <span style="font-size:1.2rem;">💗</span></span>
            <button class="btn btn-primary" onclick="openCreateModal()">✨ New Character</button>
        </div>
        <div class="settings-bar">
            <input type="password" class="api-key-input" id="apiKeyInput" placeholder="🔑 Groq API Key">
            <button class="btn btn-small btn-secondary" onclick="saveApiKey()">💾 Save</button>
            <span class="api-link">Free key → <a href="https://console.groq.com" target="_blank">console.groq.com</a></span>
        </div>
        <div class="char-grid" id="charGrid"></div>
    </div>

    <!-- ==================== CHAT SCREEN ==================== -->
    <div class="screen" id="chatScreen">
        <div class="chat-header">
            <button class="btn-icon" onclick="goBack()">←</button>
            <div class="char-avatar" id="chatCharAvatar">🌊</div>
            <div class="chat-header-info">
                <div class="chat-header-name" id="chatCharName">Sea Archives</div>
                <div class="chat-header-status" id="chatCharStatus">Connected</div>
            </div>
            <button class="btn-icon" onclick="editCurrentChar()" title="Edit character">⚙️</button>
            <button class="btn-icon" onclick="clearCurrentChat()" title="Clear chat history">🗑️</button>
        </div>
        <div class=
        dotnet nuget add source --username USERNAME --password ${{ secrets.GITHUB_TOKEN }} --store-password-in-clear-text --name github "https://nuget.pkg.github.com/NAMESPACE/index.json"
