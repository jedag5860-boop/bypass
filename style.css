* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.container {
    width: 100%;
    max-width: 500px;
}

.card {
    background: white;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
    overflow: hidden;
    animation: slideIn 0.5s ease;
}

@keyframes slideIn {
    from {
        transform: translateY(-50px);
        opacity: 0;
    }
    to {
        transform: translateY(0);
        opacity: 1;
    }
}

.header {
    background: linear-gradient(45deg, #2193b0, #6dd5ed);
    color: white;
    padding: 40px 30px;
    text-align: center;
}

.header h1 {
    font-size: 24px;
    margin-bottom: 10px;
    letter-spacing: 1px;
}

.header p {
    font-size: 16px;
    opacity: 0.9;
}

.form-container {
    padding: 40px 30px;
}

.input-group {
    position: relative;
    margin-bottom: 30px;
}

.input-group input {
    width: 100%;
    padding: 15px 15px 15px 50px;
    border: 2px solid #e0e0e0;
    border-radius: 50px;
    font-size: 16px;
    transition: all 0.3s;
    outline: none;
}

.input-group input:focus {
    border-color: #667eea;
    box-shadow: 0 0 20px rgba(102, 126, 234, 0.1);
}

.input-group .icon {
    position: absolute;
    left: 20px;
    top: 50%;
    transform: translateY(-50%);
    font-size: 18px;
    color: #666;
}

button {
    width: 100%;
    padding: 15px;
    background: linear-gradient(45deg, #667eea, #764ba2);
    color: white;
    border: none;
    border-radius: 50px;
    font-size: 18px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    position: relative;
    overflow: hidden;
}

button:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
}

button:active {
    transform: translateY(0);
}

button .loader {
    display: none;
    width: 20px;
    height: 20px;
    border: 3px solid #ffffff;
    border-top: 3px solid transparent;
    border-radius: 50%;
    animation: spin 1s linear infinite;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}

@keyframes spin {
    0% { transform: translate(-50%, -50%) rotate(0deg); }
    100% { transform: translate(-50%, -50%) rotate(360deg); }
}

button.loading span {
    opacity: 0;
}

button.loading .loader {
    display: block;
}

.result {
    padding: 30px;
    text-align: center;
    border-top: 1px solid #e0e0e0;
    animation: fadeIn 0.5s ease;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.result.hidden {
    display: none;
}

.result-content .checkmark {
    width: 60px;
    height: 60px;
    background: linear-gradient(45deg, #00b09b, #96c93d);
    color: white;
    font-size: 40px;
    line-height: 60px;
    border-radius: 50%;
    margin: 0 auto 20px;
    animation: scaleIn 0.3s ease;
}

@keyframes scaleIn {
    from { transform: scale(0); }
    to { transform: scale(1); }
}

.result h3 {
    color: #333;
    margin-bottom: 10px;
    font-size: 20px;
}

#details {
    color: #666;
    font-size: 14px;
}

.footer {
    background: #f5f5f5;
    padding: 20px;
    text-align: center;
    color: #666;
    font-size: 12px;
}

/* Loading state for button */
button:disabled {
    opacity: 0.7;
    cursor: not-allowed;
}

/* Responsive */
@media (max-width: 480px) {
    .header h1 {
        font-size: 20px;
    }
    
    .form-container {
        padding: 30px 20px;
    }
    
    .input-group input {
        padding: 12px 12px 12px 45px;
        font-size: 14px;
    }
    
    button {
        padding: 12px;
        font-size: 16px;
    }
}

/* Hover effects */
.input-group input:hover {
    border-color: #764ba2;
}

/* Glow effect on focus */
.input-group input:focus {
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}