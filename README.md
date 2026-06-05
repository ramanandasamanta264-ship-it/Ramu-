<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Lucky Spin, Calc & Wallet Max</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            -webkit-user-select: none;
            user-select: none;
        }

        body, html {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: #0f172a;
            color: #ffffff;
        }

        /* উপরের ওয়ালেট বার */
        .top-bar {
            width: 100%;
            height: 60px;
            background: #1e293b;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .logo-text {
            font-size: 18px;
            font-weight: bold;
            color: #38bdf8;
        }

        .wallet-box {
            background: rgba(56, 189, 248, 0.1);
            padding: 8px 15px;
            border-radius: 20px;
            border: 1px solid #38bdf8;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        /* তলার নেভিগেশন বার */
        .tab-bar {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 65px;
            background: rgba(30, 41, 59, 0.95);
            backdrop-filter: blur(10px);
            display: flex;
            justify-content: space-around;
            align-items: center;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            z-index: 100;
        }

        .tab-btn {
            background: none;
            border: none;
            color: #94a3b8;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            padding: 10px 12px;
            transition: all 0.3s ease;
            border-radius: 20px;
        }

        .tab-btn.active {
            color: #38bdf8;
            background: rgba(56, 189, 248, 0.1);
        }

        /* স্ক্রিন সেকশন */
        .app-section {
            width: 100%;
            height: calc(100% - 125px);
            display: none;
            position: absolute;
            top: 60px;
            left: 0;
            padding: 20px;
            overflow-y: auto;
        }

        .app-section.active {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: flex-start;
        }

        /* --- ১. লাকি স্পিন স্টাইল --- */
        .spin-container {
            position: relative;
            width: 260px;
            height: 260px;
            margin-top: 10px;
            margin-bottom: 20px;
        }

        .wheel {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 8px solid #334155;
            position: relative;
            overflow: hidden;
            transition: transform 4s cubic-bezier(0.1, 0.8, 0.1, 1);
            box-shadow: 0 0 30px rgba(56, 189, 248, 0.3);
            background: conic-gradient(
                #ef4444 0deg 60deg,
                #f97316 60deg 120deg,
                #eab308 120deg 180deg,
                #22c55e 180deg 240deg,
                #3b82f6 240deg 300deg,
                #a855f7 300deg 360deg
            );
        }

        .pointer {
            position: absolute;
            top: -5px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 15px solid transparent;
            border-right: 15px solid transparent;
            border-top: 30px solid #f43f5e;
            z-index: 10;
        }

        .center-circle {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 35px;
            height: 35px;
            background: #ffffff;
            border-radius: 50%;
            z-index: 5;
        }

        .spin-btn {
            background: linear-gradient(135deg, #38bdf8, #0369a1);
            color: white;
            border: none;
            padding: 12px 35px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(56, 189, 248, 0.4);
        }

        .spin-btn:disabled { background: #475569; box-shadow: none; }
        .result-box { margin-top: 15px; font-size: 18px; font-weight: bold; color: #38bdf8; height: 25px; text-align: center; }

        /* --- ২. আধুনিক ক্যালকুলেটর স্টাইল --- */
        .calculator {
            width: 100%;
            max-width: 320px;
            background: #1e293b;
            padding: 15px;
            border-radius: 24px;
            margin-top: 10px;
        }

        .calc-screen {
            width: 100%;
            height: 70px;
            background: #0f172a;
            border-radius: 16px;
            margin-bottom: 15px;
            padding: 12px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            align-items: flex-end;
        }

        .calc-history { font-size: 12px; color: #64748b; }
        .calc-input { font-size: 24px; font-weight: 600; color: #ffffff; }
        .calc-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
        .calc-btn { height: 55px; border: none; border-radius: 16px; font-size: 20px; font-weight: 600; background: #334155; color: #f8fafc; }
        .calc-btn.operator { background: #f97316; color: white; }
        .calc-btn.clear { background: #ef4444; color: white; }
        .calc-btn.equal { grid-column: span 2; background: #22c55e; color: white; }

        /* --- ৩. ফোনপে অ্যাড মানি স্টাইল --- */
        .wallet-card {
            width: 100%;
            max-width: 340px;
            background: linear-gradient(135deg, #1e293b, #0f172a);
            border-radius: 20px;
            padding: 15px;
            text-align: center;
            border: 1px solid rgba(255,255,255,0.05);
            box-shadow: 0 10px 25px rgba(0,0,0,0.4);
        }

        .wallet-card h3 { color: #94a3b8; font-size: 15px; margin-bottom: 5px; }
        .big-balance { font-size: 30px; font-weight: 800; color: #22c55e; margin-bottom: 10px; }
        
        .qr-box {
            background: #ffffff;
            padding: 10px;
            border-radius: 12px;
            display: inline-block;
            margin-bottom: 10px;
        }

        .qr-image {
            width: 150px;
            height: auto;
            display: block;
        }

        .qr-instruction {
            font-size: 12px;
            color: #94a3b8;
            margin-bottom: 12px;
            line-height: 1.4;
        }

        .amount-input, .select-input {
            width: 100%;
            padding: 12px;
            border-radius: 10px;
            border: 2px solid #334155;
            background: #0f172a;
            color: white;
            font-size: 15px;
            text-align: center;
            outline: none;
            margin-bottom: 12px;
        }

        .amount-input:focus, .select-input:focus { border-color: #38bdf8; }
        
        .add-money-btn {
            width: 100%;
            background: linear-gradient(135deg, #a855f7, #7c3aed);
            color: white;
            border: none;
            padding: 12px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 10px;
            cursor: pointer;
        }

        /* --- ৪. উইথড্রাল স্টাইল --- */
        .withdraw-btn {
            width: 100%;
            background: linear-gradient(135deg, #ef4444, #b91c1c);
            color: white;
            border: none;
            padding: 12px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 10px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(239, 68, 68, 0.3);
        }

        .history-box {
            width: 100%;
            max-width: 340px;
            background: #1e293b;
            border-radius: 12px;
            padding: 12px;
            margin-top: 15px;
            font-size: 12px;
            max-height: 120px;
            overflow-y: auto;
        }
        .history-title { font-weight: bold; color: #94a3b8; margin-bottom: 5px; border-bottom: 1px solid rgba(255,255,255,0.1); padding-bottom: 3px;}
        .history-item { display: flex; justify-content: space-between; padding: 4px 0; border-bottom: 1px dashed rgba(255,255,255,0.05); }
    </style>
</head>
<body>

    <!-- টপ ওয়ালেট বার -->
    <div class="top-bar">
        <div class="logo-text">Spin & Calc Pro</div>
        <div class="wallet-box">
            <span>🪙</span>
            <span id="top-balance">0.00</span> ₹
        </div>
    </div>

    <!-- লাকি স্পিন স্ক্রিন -->
    <div id="spin-section" class="app-section active">
        <div class="pointer"></div>
        <div class="spin-container">
            <div id="wheel" class="wheel"></div>
            <div class="center-circle"></div>
        </div>
        <button id="spin-button" class="spin-btn" onclick="startSpin()">SPIN NOW (খরচ: ৫ ₹)</button>
        <div id="spin-result" class="result-box"></div>
    </div>

    <!-- ক্যালকুলেটর স্ক্রিন -->
    <div id="calc-section" class="app-section">
        <div class="calculator">
            <div class="calc-screen">
                <div id="calc-history" class="calc-history"></div>
                <div id="calc-input" class="calc-input">0</div>
            </div>
            <div class="calc-grid">
            
