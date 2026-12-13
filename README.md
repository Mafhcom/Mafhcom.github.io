<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Una Sorpresa Especial Para Ti</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Great+Vibes&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #140817;
            --bg-mid: #321024;
            --gold-light: #fff0bd;
            --gold-main: #d8b23c;
            --gold-dark: #875c14;
            --ribbon-main: #b8193f;
            --ribbon-dark: #690820;
            --ribbon-light: #eb4970;
            --box-ivory: #fffcf7;
            --box-cream: #f2e5d3;
            --box-shadow: #d5c0a4;
            --ease-smooth: cubic-bezier(0.22, 1, 0.36, 1);
            --ease-spring: cubic-bezier(0.34, 1.45, 0.64, 1);
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100dvh;
            overflow: hidden;
            background: var(--bg-dark);
            font-family: 'Montserrat', sans-serif;
            color: #fdf9f3;
            touch-action: manipulation;
            -webkit-font-smoothing: antialiased;
        }

        :focus-visible {
            outline: 2px solid var(--gold-light);
            outline-offset: 3px;
        }

        .font-serif-elegant {
            font-family: 'Cormorant Garamond', serif;
        }

        .font-script {
            font-family: 'Great Vibes', cursive;
        }

        body::after {
            content: "";
            position: fixed;
            inset: 0;
            z-index: 3;
            pointer-events: none;
            background: radial-gradient(circle at 50% 45%, transparent 52%, rgba(8, 2, 7, 0.58) 100%);
        }

        .parallax-layer {
            transform: translate3d(var(--px, 0px), var(--py, 0px), 0);
            will-change: transform;
        }

        .bg-photo {
            position: fixed;
            inset: -28px;
            z-index: 0;
            background-image:
                linear-gradient(165deg, rgba(22, 9, 25, 0.84), rgba(54, 16, 46, 0.72), rgba(14, 5, 16, 0.90)),
                url("https://images.unsplash.com/photo-1518531933037-91b2f5f229cc?auto=format&fit=crop&w=1280&q=85");
            background-size: cover;
            background-position: center;
            filter: blur(3px) saturate(1.15);
            pointer-events: none;
        }

        .aurora-bg {
            position: fixed;
            inset: -24px;
            z-index: 0;
            overflow: hidden;
            pointer-events: none;
        }

        .aurora-blob {
            position: absolute;
            border-radius: 50%;
            filter: blur(82px);
            opacity: 0.44;
            animation: driftAurora 15s ease-in-out infinite alternate;
            pointer-events: none;
        }

        .blob-1 {
            width: 85vw;
            height: 85vw;
            top: -16%;
            left: -20%;
            background: radial-gradient(circle, #ff758f, #800f2f);
        }

        .blob-2 {
            width: 80vw;
            height: 80vw;
            bottom: -16%;
            right: -20%;
            background: radial-gradient(circle, #f7b267, #7209b7);
            animation-delay: -5s;
        }

        .blob-3 {
            width: 72vw;
            height: 72vw;
            top: 30%;
            left: 14%;
            background: radial-gradient(circle, #ffccd5, #590d22);
            opacity: 0.24;
            animation-delay: -9s;
        }

        @keyframes driftAurora {
            0% { transform: scale(1) translate(0, 0); }
            100% { transform: scale(1.12) translate(4%, 5%); }
        }

        #particles-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 2;
        }

        /* Pantalla inicial */
        #start-overlay {
            position: fixed;
            inset: 0;
            z-index: 50;
            background: radial-gradient(circle at 50% 45%, rgba(52, 16, 34, 0.94) 0%, rgba(12, 3, 8, 0.99) 100%);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 2rem;
            text-align: center;
            transition: opacity 1.1s var(--ease-smooth), visibility 1.1s var(--ease-smooth);
        }

        #start-overlay.hidden-overlay {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }

        .gold-btn {
            position: relative;
            overflow: hidden;
            background: linear-gradient(115deg, #c99c26 0%, #fff0bd 48%, #d4af37 100%);
            background-size: 200% auto;
            color: #240915;
            box-shadow: 0 12px 32px rgba(212, 175, 55, 0.38), inset 0 1px 1px rgba(255, 255, 255, 0.75);
            transition: transform 0.25s var(--ease-spring), box-shadow 0.3s ease, background-position 0.6s ease;
        }

        .gold-btn:hover {
            background-position: right center;
            box-shadow: 0 14px 36px rgba(251, 231, 166, 0.52), inset 0 1px 1px rgba(255, 255, 255, 0.9);
        }

        .gold-btn:active {
            transform: scale(0.96);
        }

        .pulse-ring::before {
            content: '';
            position: absolute;
            inset: -8px;
            border-radius: 9999px;
            border: 1px solid rgba(255, 240, 189, 0.55);
            animation: ringPulse 2.6s infinite cubic-bezier(0.25, 0.8, 0.25, 1);
            pointer-events: none;
        }

        @keyframes ringPulse {
            0% { transform: scale(0.96); opacity: 0.85; }
            75% { transform: scale(1.16); opacity: 0; }
            100% { transform: scale(1.16); opacity: 0; }
        }

        /* Escenario */
        #stage {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100dvh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            perspective: 1200px;
        }

        #gift-entrance {
            opacity: 0;
            transform: translateY(42px) scale(0.82);
            filter: blur(12px);
            transition: opacity 2.4s var(--ease-smooth),
                        transform 2.6s var(--ease-smooth),
                        filter 2.2s ease-out;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            width: 100%;
            max-width: 430px;
            padding: 0 1rem;
        }

        #gift-entrance.appeared {
            opacity: 1;
            transform: translateY(0) scale(1);
            filter: blur(0px);
        }

        #gift-floater {
            position: relative;
            width: 312px;
            height: 368px;
            display: flex;
            align-items: flex-end;
            justify-content: center;
            cursor: pointer;
            border-radius: 24px;
            transform-style: preserve-3d;
            animation: gentleFloat 4.8s ease-in-out infinite;
            animation-play-state: paused;
        }

        #gift-floater.floating {
            animation-play-state: running;
        }

        #gift-floater.opened-state {
            animation: settledFloat 6s ease-in-out infinite;
            cursor: default;
        }

        @keyframes gentleFloat {
            0%, 100% { transform: translateY(0px) rotate(-0.7deg); }
            50% { transform: translateY(-15px) rotate(0.85deg); }
        }

        @keyframes settledFloat {
            0%, 100% { transform: translateY(14px) rotate(0deg); }
            50% { transform: translateY(8px) rotate(0.35deg); }
        }

        #gift-shadow {
            width: 192px;
            height: 22px;
            background: radial-gradient(ellipse at center, rgba(0, 0, 0, 0.72) 0%, rgba(0, 0, 0, 0) 72%);
            border-radius: 50%;
            margin-top: 14px;
            opacity: 0;
            transition: opacity 2.2s ease;
            animation: shadowBreathe 4.8s ease-in-out infinite;
        }

        #gift-shadow.visible {
            opacity: 0.88;
        }

        @keyframes shadowBreathe {
            0%, 100% { transform: scale(1); opacity: 0.88; }
            50% { transform: scale(0.78); opacity: 0.45; }
        }

        #inner-glow {
            position: absolute;
            bottom: 128px;
            left: 50%;
            transform: translateX(-50%) scale(0.25);
            width: 255px;
            height: 255px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(255, 248, 214, 0.95) 0%, rgba(212, 175, 55, 0.42) 45%, rgba(212, 175, 55, 0) 75%);
            opacity: 0;
            pointer-events: none;
            z-index: 4;
            transition: opacity 1.8s ease, transform 2.2s var(--ease-smooth);
        }

        #inner-glow.active {
            opacity: 1;
            transform: translateX(-50%) scale(1.24);
        }

        /* Ramo de rosas */
        #bouquet-container {
            --bouquet-scale: 1;
            position: absolute;
            bottom: 112px;
            left: 42%;
            transform: translateX(-50%) translateY(65px) scale(0.32);
            width: 258px;
            height: 248px;
            z-index: 12;
            opacity: 0;
            pointer-events: none;
            transform-origin: bottom center;
            transition: transform 2.4s var(--ease-smooth),
                        opacity 1.6s ease;
        }

        #bouquet-container.emerged {
            opacity: 1;
            pointer-events: auto;
            cursor: pointer;
            transform: translateX(-50%) translateY(-16px) scale(var(--bouquet-scale));
            transition: transform 0.55s var(--ease-spring),
                        opacity 1.6s ease;
        }

        /* Animación de cada rosa al aparecer una por una */
        .rose-item {
            cursor: pointer;
            opacity: 0;
            transition: opacity 0.65s var(--ease-smooth), filter 0.25s ease;
        }

        .rose-item.bloomed {
            opacity: 1;
        }

        .rose-item.bloomed:hover {
            filter: drop-shadow(0 0 10px rgba(255, 243, 196, 0.85));
        }

        .rose-item.active-rose {
            filter: drop-shadow(0 0 12px rgba(255, 240, 189, 0.95));
        }

        .rose-head-anim {
            transform: scale(0.12) translateY(18px);
            opacity: 0;
            transition: transform 0.85s var(--ease-spring), opacity 0.55s ease;
        }

        .rose-item.bloomed .rose-head-anim {
            transform: scale(var(--rose-scale, 1)) translateY(0px);
            opacity: 1;
        }

        /* Nota discreta integrada abajo sin tapar el escenario */
        #flower-message-toast {
            position: fixed;
            bottom: max(14px, env(safe-area-inset-bottom));
            left: 50%;
            transform: translateX(-50%) translateY(12px);
            z-index: 35;
            width: min(92vw, 390px);
            padding: 9px 34px 9px 14px;
            border-radius: 14px;
            background: rgba(26, 8, 17, 0.72);
            border: 1px solid rgba(255, 240, 189, 0.28);
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            text-align: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.35s ease, transform 0.4s var(--ease-smooth);
        }

        #flower-message-toast.show {
            opacity: 1;
            pointer-events: auto;
            transform: translateX(-50%) translateY(0);
        }

        /* Sobre interactivo con sello de lacre a un lado del ramo */
        #side-letter-wrapper {
            position: absolute;
            bottom: 136px;
            right: -6px;
            z-index: 16;
            opacity: 0;
            transform: translateY(42px) rotate(14deg) scale(0.55);
            pointer-events: none;
            transition: transform 2s var(--ease-smooth),
                        opacity 1.5s ease;
        }

        #side-letter-wrapper.emerged {
            opacity: 1;
            transform: translateY(0px) rotate(4deg) scale(1);
            pointer-events: auto;
        }

        .mini-envelope-card {
            width: 132px;
            background: linear-gradient(145deg, #942646 0%, #480c1e 100%);
            border: 1.5px solid var(--gold-main);
            border-radius: 13px;
            padding: 12px 9px 10px;
            box-shadow: 0 16px 32px rgba(0, 0, 0, 0.68),
                        0 0 22px rgba(251, 231, 166, 0.32),
                        inset 0 1px 1px rgba(255, 255, 255, 0.22);
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            position: relative;
            overflow: hidden;
            cursor: pointer;
            animation: cardAttention 3.4s ease-in-out infinite;
        }

        .mini-envelope-card:hover {
            border-color: var(--gold-light);
        }

        .mini-envelope-flap {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 36px;
            background: linear-gradient(180deg, #be4165 0%, #731833 100%);
            clip-path: polygon(0 0, 100% 0, 50% 100%);
            border-bottom: 1px solid rgba(255, 240, 189, 0.75);
            opacity: 0.92;
            pointer-events: none;
        }

        .mini-envelope-card::after {
            content: "";
            position: absolute;
            top: -50%;
            left: -90%;
            width: 55%;
            height: 200%;
            background: linear-gradient(to right, transparent 0%, rgba(255, 240, 189, 0.3) 50%, transparent 100%);
            transform: rotate(28deg);
            animation: shimmerSweep 4s ease-in-out infinite;
            pointer-events: none;
        }

        @keyframes shimmerSweep {
            0% { left: -90%; }
            48%, 100% { left: 170%; }
        }

        .mini-wax-seal {
            position: relative;
            z-index: 2;
            width: 34px;
            height: 34px;
            margin-top: 8px;
            margin-bottom: 6px;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 30%, #fff0bd, #d4af37 60%, #8f6318 100%);
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5), inset 0 1px 3px rgba(255, 255, 255, 0.85);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .mini-seal-ring {
            position: absolute;
            inset: 3px;
            border-radius: 50%;
            border: 1px dashed rgba(122, 32, 58, 0.72);
            animation: spinRing 12s linear infinite;
        }

        @keyframes spinRing {
            to { transform: rotate(360deg); }
        }

        .mini-seal-icon {
            font-size: 14px;
            color: #7a203a;
            animation: heartPulse 1.8s ease-in-out infinite;
        }

        @keyframes heartPulse {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(1.16); }
            50% { transform: scale(1); }
        }

        @keyframes cardAttention {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-5px) rotate(-1.4deg); }
        }

        /* Base de la caja de regalo */
        #gift-box-base {
            position: relative;
            width: 208px;
            height: 150px;
            z-index: 10;
            border-radius: 6px 6px 14px 14px;
            background: linear-gradient(135deg, var(--box-ivory) 0%, var(--box-cream) 65%, var(--box-shadow) 100%);
            box-shadow: 0 22px 44px rgba(0, 0, 0, 0.62),
                        inset 0 2px 6px rgba(255, 255, 255, 0.95),
                        inset 0 -8px 18px rgba(143, 99, 24, 0.16);
            border: 1px solid rgba(212, 175, 55, 0.55);
            overflow: hidden;
        }

        #gift-box-interior {
            position: absolute;
            bottom: 136px;
            width: 202px;
            height: 34px;
            border-radius: 50%;
            background: radial-gradient(ellipse at center, #3f1627 0%, #19060e 100%);
            border: 1.5px solid rgba(212, 175, 55, 0.75);
            z-index: 3;
            opacity: 0;
            transition: opacity 1.3s ease;
        }

        #gift-box-interior.visible {
            opacity: 1;
        }

        .ribbon-vertical-base {
            position: absolute;
            top: 0;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 34px;
            background: linear-gradient(90deg, var(--ribbon-dark) 0%, var(--ribbon-main) 28%, var(--ribbon-light) 50%, var(--ribbon-main) 72%, var(--ribbon-dark) 100%);
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.25);
            border-left: 1px solid rgba(255, 240, 189, 0.6);
            border-right: 1px solid rgba(255, 240, 189, 0.6);
            transition: transform 2s cubic-bezier(0.4, 0, 0.2, 1), opacity 1.7s ease;
            transform-origin: bottom center;
        }

        .ribbon-vertical-base.untied {
            transform: translateX(-50%) scaleY(0.18) translateY(35px);
            opacity: 0.2;
        }

        .ribbon-horizontal-base {
            position: absolute;
            left: 0;
            right: 0;
            top: 52%;
            transform: translateY(-50%);
            height: 26px;
            background: linear-gradient(180deg, var(--ribbon-dark) 0%, var(--ribbon-main) 30%, var(--ribbon-light) 50%, var(--ribbon-main) 70%, var(--ribbon-dark) 100%);
            border-top: 1px solid rgba(255, 240, 189, 0.55);
            border-bottom: 1px solid rgba(255, 240, 189, 0.55);
            transition: transform 2.1s cubic-bezier(0.4, 0, 0.2, 1), opacity 1.7s ease;
        }

        .ribbon-horizontal-base.untied {
            transform: translateY(65px) scaleX(1.18);
            opacity: 0;
        }

        /* Tapa */
        #gift-lid-group {
            position: absolute;
            bottom: 142px;
            left: 50%;
            transform: translateX(-50%);
            width: 224px;
            height: 43px;
            z-index: 14;
            transform-origin: left bottom;
            transition: transform 2.5s cubic-bezier(0.25, 0.85, 0.35, 1),
                        opacity 2.1s ease;
        }

        #gift-lid-group.lid-opening {
            transform: translateX(-62%) translateY(-48px) rotate(-32deg);
        }

        #gift-lid-group.lid-opened-away {
            transform: translateX(-85%) translateY(38px) rotate(-68deg) scale(0.92);
            opacity: 0.08;
            pointer-events: none;
        }

        .gift-lid {
            width: 100%;
            height: 100%;
            border-radius: 9px 9px 5px 5px;
            background: linear-gradient(135deg, #ffffff 0%, var(--box-ivory) 55%, var(--box-cream) 100%);
            box-shadow: 0 12px 22px rgba(0, 0, 0, 0.44),
                        inset 0 2px 4px rgba(255, 255, 255, 1);
            border: 1px solid rgba(212, 175, 55, 0.7);
            position: relative;
            overflow: hidden;
        }

        .ribbon-lid-center {
            position: absolute;
            top: 0;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 36px;
            background: linear-gradient(90deg, var(--ribbon-dark) 0%, var(--ribbon-main) 30%, var(--ribbon-light) 50%, var(--ribbon-main) 70%, var(--ribbon-dark) 100%);
            border-left: 1px solid rgba(255, 240, 189, 0.65);
            border-right: 1px solid rgba(255, 240, 189, 0.65);
            transition: opacity 1.5s ease;
        }

        .ribbon-lid-center.untied {
            opacity: 0;
        }

        /* Moño */
        #gift-bow {
            position: absolute;
            bottom: 35px;
            left: 50%;
            transform: translateX(-50%);
            width: 148px;
            height: 80px;
            z-index: 15;
            pointer-events: none;
            transition: transform 2.1s cubic-bezier(0.34, 1.3, 0.64, 1), opacity 1.7s ease;
        }

        #bow-left-loop, #bow-right-loop, #bow-tail-left, #bow-tail-right, #bow-knot {
            transition: transform 2s cubic-bezier(0.25, 0.8, 0.25, 1), opacity 1.7s ease;
            transform-origin: center center;
        }

        #gift-bow.untying #bow-left-loop {
            transform: translate(-28px, 18px) rotate(-38deg) scaleX(1.25) scaleY(0.65);
            opacity: 0.2;
        }

        #gift-bow.untying #bow-right-loop {
            transform: translate(28px, 18px) rotate(38deg) scaleX(1.25) scaleY(0.65);
            opacity: 0.2;
        }

        #gift-bow.untying #bow-tail-left {
            transform: translate(-34px, 42px) rotate(-25deg);
            opacity: 0;
        }

        #gift-bow.untying #bow-tail-right {
            transform: translate(34px, 42px) rotate(25deg);
            opacity: 0;
        }

        #gift-bow.untying #bow-knot {
            transform: translateY(14px) scale(0.5);
            opacity: 0;
        }

        /* Mensaje guía */
        #hint-banner {
            margin-top: 16px;
            min-height: 36px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            opacity: 0;
            transform: translateY(10px);
            transition: opacity 1s ease, transform 1s ease;
        }

        #hint-banner.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Modal de la carta */
        #letter-modal {
            position: fixed;
            inset: 0;
            z-index: 60;
            background: rgba(10, 2, 7, 0.86);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
            transition: opacity 0.65s var(--ease-smooth), visibility 0.65s var(--ease-smooth);
        }

        #letter-modal.open {
            opacity: 1;
            visibility: visible;
            pointer-events: auto;
        }

        .parchment-sheet {
            width: 100%;
            max-width: 416px;
            max-height: 86dvh;
            overflow-y: auto;
            overscroll-behavior: contain;
            scrollbar-width: thin;
            scrollbar-color: rgba(180, 134, 42, 0.45) transparent;
            background: linear-gradient(165deg, #fffefa 0%, #fcf3e6 55%, #f3dfc1 100%);
            color: #361420;
            border-radius: 18px;
            border: 2px solid var(--gold-main);
            box-shadow: 0 28px 68px rgba(0, 0, 0, 0.78), 0 0 40px rgba(251, 231, 166, 0.28);
            padding: 1.5rem 1.3rem 1.4rem;
            position: relative;
            transform: translateY(32px) scale(0.94);
            transition: transform 0.75s var(--ease-smooth);
        }

        #letter-modal.open .parchment-sheet {
            transform: translateY(0) scale(1);
        }

        .parchment-border-inner {
            border: 1px solid rgba(180, 134, 42, 0.48);
            border-radius: 12px;
            padding: 1.35rem 1.15rem;
            position: relative;
            background: radial-gradient(circle at top center, rgba(255, 250, 235, 0.65), transparent 70%);
        }

        .foto-marco {
            margin: 14px auto 16px;
            max-width: 242px;
            padding: 6px;
            border-radius: 14px;
            background: linear-gradient(145deg, #ffffff, #f2e2c6);
            border: 1.5px solid var(--gold-main);
            box-shadow: 0 10px 22px rgba(58, 24, 36, 0.18);
        }

        .foto-marco img {
            width: 100%;
            aspect-ratio: 4 / 3;
            object-fit: cover;
            border-radius: 9px;
            display: block;
            border: 1px solid rgba(180, 134, 42, 0.35);
        }

        /* Botón de audio */
        #audio-toggle {
            position: fixed;
            top: max(16px, env(safe-area-inset-top));
            right: max(16px, env(safe-area-inset-right));
            z-index: 45;
            width: 44px;
            height: 44px;
            border-radius: 9999px;
            background: rgba(34, 10, 22, 0.72);
            border: 1px solid rgba(251, 231, 166, 0.48);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gold-light);
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.38);
            cursor: pointer;
            transition: transform 0.2s var(--ease-spring), background 0.25s ease, border-color 0.25s ease;
        }

        #audio-toggle:hover {
            background: rgba(54, 16, 35, 0.85);
            border-color: var(--gold-light);
        }

        #audio-toggle:active {
            transform: scale(0.92);
        }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation-duration: 0.01ms !important;
                animation-iteration-count: 1 !important;
                transition-duration: 0.2s !important;
            }
        }
    </style>
</head>
<body>

    <!-- Capas de fondo con profundidad parallax -->
    <div class="bg-photo parallax-layer" data-depth="0.18" aria-hidden="true"></div>
    <div class="aurora-bg parallax-layer" data-depth="0.32" aria-hidden="true">
        <div class="aurora-blob blob-1"></div>
        <div class="aurora-blob blob-2"></div>
        <div class="aurora-blob blob-3"></div>
    </div>

    <canvas id="particles-canvas" aria-hidden="true"></canvas>

    <!-- Nota discreta abajo para no tapar el escenario -->
    <div id="flower-message-toast" role="status" aria-live="polite">
        <button id="btn-close-toast" type="button" aria-label="Ocultar nota" class="absolute top-2 right-2.5 w-5 h-5 rounded-full text-[#fff0bd]/65 hover:text-[#fff0bd] text-xs leading-none flex items-center justify-center cursor-pointer">
            ×
        </button>
        <div class="flex items-center justify-center gap-1.5 text-[10px] uppercase tracking-widest text-[#fff0bd]/75">
            <span>🌹</span>
            <span id="rose-counter-badge"></span>
            <span>·</span>
            <span id="flower-toast-title" class="font-script normal-case tracking-normal text-base text-[#fff0bd]"></span>
        </div>
        <p id="flower-toast-text" class="font-serif-elegant italic text-sm sm:text-[15px] text-[#fff8ee] leading-snug mt-0.5"></p>
    </div>

    <!-- Control de sonido -->
    <button id="audio-toggle" type="button" aria-label="Silenciar o activar música" aria-pressed="false" title="Música">
        <svg id="icon-sound-on" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5z"/>
            <path stroke-linecap="round" stroke-linejoin="round" d="M15.54 8.46a5 5 0 010 7.07M19.07 4.93a10 10 0 010 14.14"/>
        </svg>
        <svg id="icon-sound-off" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM23 9l-6 6M17 9l6 6"/>
        </svg>
    </button>

    <!-- Pantalla inicial -->
    <div id="start-overlay">
        <div class="mb-5 text-[#fff0bd]/90">
            <svg class="w-12 h-12 mx-auto" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v2.5M12 18.5V21M4.93 4.93l1.77 1.77M17.3 17.3l1.77 1.77M3 12h2.5M18.5 12H21M4.93 19.07l1.77-1.77M17.3 6.7l1.77-1.77"/>
                <circle cx="12" cy="12" r="3.5" fill="rgba(255,240,189,0.22)"/>
            </svg>
        </div>
        <p class="uppercase tracking-[0.26em] text-xs text-[#fff0bd]/80 mb-2">Un detalle especial</p>
        <h1 class="font-serif-elegant text-3xl sm:text-4xl font-semibold text-white mb-4 leading-snug">
            Hay algo mágico esperándote hoy
        </h1>
        <p class="text-sm text-rose-100/80 max-w-xs mb-8 font-light leading-relaxed">
            Sube un poco el volumen y toca el botón para descubrir tu sorpresa.
        </p>
        <button id="btn-start" type="button" class="gold-btn pulse-ring px-8 py-4 rounded-full font-semibold text-sm tracking-wider uppercase">
            Comenzar Sorpresa
        </button>
    </div>

    <!-- Escenario Central -->
    <main id="stage">
        <div id="gift-entrance" class="parallax-layer" data-depth="0.45">
            <div id="top-caption" class="text-center mb-3 opacity-0 transition-opacity duration-1000">
                <span class="font-script text-3xl text-[#fff0bd] drop-shadow-[0_2px_10px_rgba(0,0,0,0.6)]">
                    Para alguien inolvidable
                </span>
            </div>

            <div id="gift-floater" role="button" tabindex="0" aria-label="Toca el regalo para abrirlo">
                <div id="inner-glow"></div>
                <div id="gift-box-interior"></div>

                <!-- Ramo de Rosas que florece una por una con cada mensaje -->
                <div id="bouquet-container" title="Toca para que florezca la siguiente rosa o toca una rosa ya florecida">
                    <svg id="bouquet-svg" viewBox="0 0 280 265" class="w-full h-full drop-shadow-[0_14px_22px_rgba(0,0,0,0.5)]">
                        <defs>
                            <radialGradient id="roseCrimsonOuter" cx="35%" cy="25%" r="75%">
                                <stop offset="0%" stop-color="#ff6b8b"/>
                                <stop offset="55%" stop-color="#c91842"/>
                                <stop offset="100%" stop-color="#69061d"/>
                            </radialGradient>
                            <radialGradient id="roseCrimsonInner" cx="40%" cy="30%" r="70%">
                                <stop offset="0%" stop-color="#ff99b0"/>
                                <stop offset="60%" stop-color="#db234d"/>
                                <stop offset="100%" stop-color="#800925"/>
                            </radialGradient>

                            <radialGradient id="roseBlushOuter" cx="35%" cy="25%" r="75%">
                                <stop offset="0%" stop-color="#fff5f7"/>
                                <stop offset="55%" stop-color="#f7c5d0"/>
                                <stop offset="100%" stop-color="#d47b92"/>
                            </radialGradient>
                            <radialGradient id="roseBlushInner" cx="40%" cy="30%" r="70%">
                                <stop offset="0%" stop-color="#ffffff"/>
                                <stop offset="65%" stop-color="#ffdbe3"/>
                                <stop offset="100%" stop-color="#e392a7"/>
                            </radialGradient>

                            <radialGradient id="roseGoldOuter" cx="35%" cy="25%" r="75%">
                                <stop offset="0%" stop-color="#fffdf5"/>
                                <stop offset="58%" stop-color="#f5d58c"/>
                                <stop offset="100%" stop-color="#bd8222"/>
                            </radialGradient>
                            <radialGradient id="roseGoldInner" cx="40%" cy="30%" r="70%">
                                <stop offset="0%" stop-color="#ffffff"/>
                                <stop offset="65%" stop-color="#fae4ac"/>
                                <stop offset="100%" stop-color="#d49935"/>
                            </radialGradient>

                            <linearGradient id="stemGreen" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#66a67b"/>
                                <stop offset="60%" stop-color="#3a6e4d"/>
                                <stop offset="100%" stop-color="#1d3d29"/>
                            </linearGradient>
                            <linearGradient id="leafRich" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#5d9971"/>
                                <stop offset="55%" stop-color="#376949"/>
                                <stop offset="100%" stop-color="#1b3b27"/>
                            </linearGradient>
                            <linearGradient id="paperWrapFront" x1="15%" y1="0%" x2="85%" y2="100%">
                                <stop offset="0%" stop-color="#fffaf2"/>
                                <stop offset="60%" stop-color="#f2e2ca"/>
                                <stop offset="100%" stop-color="#d8c0a0"/>
                            </linearGradient>
                            <linearGradient id="paperWrapBack" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#e8d5b9"/>
                                <stop offset="100%" stop-color="#c4aa87"/>
                            </linearGradient>
                        </defs>

                        <path d="M56 126 L140 252 L224 126 Q140 146 56 126 Z" fill="url(#paperWrapBack)"/>
                        <g id="foliage-back"></g>
                        <g id="roses-layer"></g>
                        <g id="foliage-front"></g>

                        <path d="M64 134 L140 252 L216 134 Q140 164 64 134 Z" fill="url(#paperWrapFront)" stroke="#d4af37" stroke-width="1.1"/>
                        <path d="M140 156 L140 250" stroke="#c7ad87" stroke-width="1" opacity="0.7"/>
                        <path d="M92 146 L140 250" stroke="#e6d4b8" stroke-width="1.2" opacity="0.8"/>
                        <path d="M188 146 L140 250" stroke="#d1b792" stroke-width="1.1" opacity="0.75"/>

                        <path d="M115 196 Q140 208 165 196" stroke="#8f122f" stroke-width="6" fill="none" stroke-linecap="round"/>
                        <path d="M115 196 Q140 208 165 196" stroke="#e03c64" stroke-width="2" fill="none" stroke-linecap="round" opacity="0.8"/>
                        <circle cx="140" cy="202" r="5" fill="#b51b40" stroke="#fbe7a6" stroke-width="1"/>
                    </svg>
                </div>

                <!-- Sobre lateral con sello de lacre a un lado del ramo -->
                <div id="side-letter-wrapper">
                    <div id="btn-open-letter" role="button" tabindex="0" aria-label="Abrir carta de cumpleaños" class="mini-envelope-card">
                        <div class="mini-envelope-flap"></div>
                        <div class="mini-wax-seal">
                            <span class="mini-seal-ring"></span>
                            <span class="mini-seal-icon">❤</span>
                        </div>
                        <p class="font-serif-elegant italic text-xs text-[#fff8ee] leading-tight mb-2 relative z-10">
                            Un mensaje especial...
                        </p>
                        <span class="w-full py-1.5 px-2 rounded-lg bg-gradient-to-r from-[#d4af37] via-[#fff0bd] to-[#c99e28] text-[#260b16] text-[10px] font-bold tracking-wide uppercase shadow-md relative z-10">
                            Abrir Carta
                        </span>
                    </div>
                </div>

                <!-- Tapa y moño -->
                <div id="gift-lid-group">
                    <svg id="gift-bow" viewBox="0 0 180 100">
                        <defs>
                            <linearGradient id="bowGradLeft" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#eb4970"/>
                                <stop offset="55%" stop-color="#b8193f"/>
                                <stop offset="100%" stop-color="#690820"/>
                            </linearGradient>
                            <linearGradient id="bowGradRight" x1="100%" y1="0%" x2="0%" y2="100%">
                                <stop offset="0%" stop-color="#eb4970"/>
                                <stop offset="55%" stop-color="#b8193f"/>
                                <stop offset="100%" stop-color="#690820"/>
                            </linearGradient>
                        </defs>
                        <path id="bow-tail-left" d="M84 58 L52 94 L66 96 L88 64 Z" fill="url(#bowGradLeft)" stroke="#fbe7a6" stroke-width="0.9"/>
                        <path id="bow-tail-right" d="M96 58 L128 94 L114 96 L92 64 Z" fill="url(#bowGradRight)" stroke="#fbe7a6" stroke-width="0.9"/>
                        <path id="bow-left-loop" d="M86 56 C48 16, 12 34, 24 62 C34 82, 72 68, 86 60 Z" fill="url(#bowGradLeft)" stroke="#fbe7a6" stroke-width="1.1"/>
                        <path id="bow-right-loop" d="M94 56 C132 16, 168 34, 156 62 C146 82, 108 68, 94 60 Z" fill="url(#bowGradRight)" stroke="#fbe7a6" stroke-width="1.1"/>
                        <rect id="bow-knot" x="79" y="46" width="22" height="22" rx="6" fill="#961232" stroke="#fbe7a6" stroke-width="1.3"/>
                    </svg>

                    <div class="gift-lid">
                        <div id="ribbon-lid" class="ribbon-lid-center"></div>
                    </div>
                </div>

                <!-- Base -->
                <div id="gift-box-base">
                    <div id="ribbon-v" class="ribbon-vertical-base"></div>
                    <div id="ribbon-h" class="ribbon-horizontal-base"></div>
                </div>
            </div>

            <div id="gift-shadow"></div>

            <div id="hint-banner">
                <span id="hint-text" class="px-4 py-1.5 rounded-full bg-white/10 border border-[#fff0bd]/30 backdrop-blur-md text-[11px] sm:text-xs tracking-wider text-[#fff0bd]/90 shadow-lg">
                    Toca el regalo suavemente
                </span>
            </div>
        </div>
    </main>

    <!-- Modal de la Carta -->
    <div id="letter-modal" role="dialog" aria-modal="true" aria-labelledby="letter-title">
        <div class="parchment-sheet">
            <div class="parchment-border-inner">
                <div class="text-center mb-2">
                    <span class="inline-block text-[#b51b40] text-lg">✦ ❦ ✦</span>
                </div>

                <h2 id="letter-title" class="font-script text-4xl sm:text-5xl text-center text-[#9e1436] mb-1 leading-tight">
                    ¡Feliz Cumpleaños!
                </h2>
                <p class="font-serif-elegant uppercase tracking-[0.24em] text-sm text-center text-[#8c6218] font-semibold mb-3">
                    Amorcito
                </p>

                <div class="w-24 h-[1.5px] mx-auto bg-gradient-to-r from-transparent via-[#d4af37] to-transparent mb-4"></div>

                <div class="font-serif-elegant text-[18px] sm:text-[19px] leading-relaxed text-[#361420] space-y-3.5 text-center">
                    <p class="italic font-semibold text-[#7a1630]">
                        Hoy el mundo celebra el día en que llegaste para hacerlo más bonito.
                    </p>
                    <p>
                        En este día tan especial quiero desearte que cada sueño que guardas en tu corazón florezca con fuerza, que nunca te falten motivos para sonreír y que la vida te regale momentos tan mágicos y luminosos como tú.
                    </p>

                    <div id="photo-frame" class="foto-marco">
                        <img src="foto.jpg" alt="Un vinito para celebrar" onerror="document.getElementById('photo-frame').style.display='none'">
                    </div>

                    <p>
                        Que este nuevo año de vida esté lleno de salud, amor sincero, alegría infinita y bendiciones en cada paso que des.
                    </p>
                    <p class="pt-2 font-semibold text-[#8c1937] text-xl">
                        ¡Disfruta muchísimo tu día! 🎂✨
                    </p>
                </div>

                <div class="mt-6 pt-3 border-t border-[#d4af37]/40 flex flex-col items-center gap-3">
                    <span class="font-script text-2xl text-[#8c6218]">Con todo mi cariño</span>
                    <button id="btn-close-letter" type="button" class="mt-1 px-7 py-2.5 rounded-full bg-gradient-to-r from-[#2e101e] to-[#4f1932] text-[#fff0bd] border border-[#d4af37]/60 text-xs uppercase tracking-widest font-medium shadow-md active:scale-95 transition-transform cursor-pointer">
                        Volver al ramo
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        /**
         * MOTOR DE AUDIO MUSICAL POR ETAPAS (Web Audio API)
         */
        class BirthdayMusicEngine {
            constructor() {
                this.ctx = null;
                this.masterGain = null;
                this.isMuted = false;
                this.loopTimer = null;
                this.currentStage = 'none';
            }

            init() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    this.ctx = new AudioCtx();
                    this.masterGain = this.ctx.createGain();
                    this.masterGain.gain.setValueAtTime(0.45, this.ctx.currentTime);
                    this.masterGain.connect(this.ctx.destination);
                }
                if (this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            }

            toggleMute() {
                this.init();
                this.isMuted = !this.isMuted;
                const now = this.ctx.currentTime;
                this.masterGain.gain.cancelScheduledValues(now);
                this.masterGain.gain.setTargetAtTime(this.isMuted ? 0 : 0.45, now, 0.08);
                return this.isMuted;
            }

            stopLoop() {
                if (this.loopTimer) {
                    clearTimeout(this.loopTimer);
                    this.loopTimer = null;
                }
            }

            playNote(freq, startTime, duration = 1.4, volume = 0.25, type = 'sine') {
                if (!this.ctx || this.isMuted) return;

                const osc = this.ctx.createOscillator();
                const overtone = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                const overtoneGain = this.ctx.createGain();

                osc.type = type;
                osc.frequency.setValueAtTime(freq, startTime);

                overtone.type = 'sine';
                overtone.frequency.setValueAtTime(freq * 2, startTime);

                gain.gain.setValueAtTime(0.0001, startTime);
                gain.gain.linearRampToValueAtTime(volume, startTime + 0.035);
                gain.gain.exponentialRampToValueAtTime(0.0001, startTime + duration);

                overtoneGain.gain.setValueAtTime(0.0001, startTime);
                overtoneGain.gain.linearRampToValueAtTime(volume * 0.22, startTime + 0.02);
                overtoneGain.gain.exponentialRampToValueAtTime(0.0001, startTime + duration * 0.6);

                osc.connect(gain);
                overtone.connect(overtoneGain);
                gain.connect(this.masterGain);
                overtoneGain.connect(this.masterGain);

                osc.start(startTime);
                overtone.start(startTime);
                osc.stop(startTime + duration + 0.05);
                overtone.stop(startTime + duration + 0.05);
            }

            playChime(freq = 659.25) {
                this.init();
                if (this.isMuted) return;
                const now = this.ctx.currentTime;
                this.playNote(freq, now, 1.1, 0.2, 'triangle');
                this.playNote(freq * 1.25, now + 0.08, 1.3, 0.14, 'sine');
            }

            scheduleNotes(notes, stageName, gapSeconds = 0) {
                this.init();
                this.stopLoop();
                this.currentStage = stageName;

                const playLoop = () => {
                    if (this.currentStage !== stageName) return;
                    let t = this.ctx.currentTime + 0.06;
                    let total = 0;

                    notes.forEach((n, i) => {
                        if (n.bassOn && (i === 2 || i === 8 || i === 14 || i === 21)) {
                            this.playNote(n.f / 2, t, 1.8, 0.14, 'sine');
                        }
                        this.playNote(n.f, t, n.dur || 1.7, n.vol || 0.18, n.type || 'sine');
                        t += n.d;
                        total += n.d;
                    });

                    this.loopTimer = setTimeout(playLoop, (total + gapSeconds) * 1000);
                };

                playLoop();
            }

            startFloatingMusic() {
                this.scheduleNotes([
                    { f: 349.23, d: 0.55 }, { f: 440.00, d: 0.55 },
                    { f: 523.25, d: 0.55 }, { f: 659.25, d: 0.85 },
                    { f: 587.33, d: 0.55 }, { f: 523.25, d: 0.55 },
                    { f: 440.00, d: 0.90 },
                    { f: 293.66, d: 0.55 }, { f: 349.23, d: 0.55 },
                    { f: 440.00, d: 0.55 }, { f: 523.25, d: 0.85 },
                    { f: 493.88, d: 0.55 }, { f: 392.00, d: 0.55 },
                    { f: 329.63, d: 1.00 }
                ], 'floating', 0);
            }

            playUnwrapAndOpenSound() {
                this.init();
                this.stopLoop();
                this.currentStage = 'opening';

                const now = this.ctx.currentTime;
                const untieNotes = [392.00, 440.00, 493.88, 523.25, 587.33, 659.25, 783.99];
                untieNotes.forEach((freq, idx) => {
                    this.playNote(freq, now + idx * 0.28, 1.6, 0.20, 'sine');
                });

                const revealChord = [523.25, 659.25, 783.99, 987.77, 1046.50, 1318.51];
                revealChord.forEach((freq, idx) => {
                    this.playNote(freq, now + 2.1 + idx * 0.16, 2.6, 0.22, 'triangle');
                });
            }

            startBouquetAmbient() {
                this.scheduleNotes([
                    { f: 523.25, d: 0.6 }, { f: 659.25, d: 0.6 },
                    { f: 783.99, d: 0.8 }, { f: 659.25, d: 0.6 },
                    { f: 587.33, d: 0.6 }, { f: 698.46, d: 0.6 },
                    { f: 880.00, d: 0.9 }, { f: 783.99, d: 1.1 }
                ], 'bouquet', 0.4);
            }

            startHappyBirthdaySong() {
                this.scheduleNotes([
                    { f: 392.00, d: 0.38, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 392.00, d: 0.22, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 440.00, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 392.00, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 523.25, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 493.88, d: 1.10, dur: 1.98, vol: 0.26, bassOn: true },

                    { f: 392.00, d: 0.38, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 392.00, d: 0.22, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 440.00, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 392.00, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 587.33, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 523.25, d: 1.10, dur: 1.98, vol: 0.26, bassOn: true },

                    { f: 392.00, d: 0.38, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 392.00, d: 0.22, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 783.99, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 659.25, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 523.25, d: 0.55, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 493.88, d: 0.55, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 440.00, d: 1.15, dur: 2.07, vol: 0.26, bassOn: true },

                    { f: 698.46, d: 0.38, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 698.46, d: 0.22, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 659.25, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 523.25, d: 0.60, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 587.33, d: 0.65, dur: 1.2, vol: 0.26, bassOn: true },
                    { f: 523.25, d: 1.40, dur: 2.52, vol: 0.26, bassOn: true }
                ], 'birthday', 1.2);
            }
        }

        const music = new BirthdayMusicEngine();

        /**
         * ROSAS UNA POR UNA CON CADA MENSAJE
         */
        const flowerToast = document.getElementById('flower-message-toast');
        const btnCloseToast = document.getElementById('btn-close-toast');
        const roseCounterBadge = document.getElementById('rose-counter-badge');
        const flowerToastTitle = document.getElementById('flower-toast-title');
        const flowerToastText = document.getElementById('flower-toast-text');
        const bouquetContainer = document.getElementById('bouquet-container');

        let bouquetScale = 1;
        let state = 'waiting_start';
        const sequenceTimers = [];
        const roseNodes = [];
        let revealedRoseCount = 0;
        let activeRoseIndex = -1;

        const rosesData = [
            {
                cx: 140, cy: 100, stemEndX: 140, stemEndY: 168, scale: 1.06,
                outerFill: 'url(#roseCrimsonOuter)', innerFill: 'url(#roseCrimsonInner)',
                strokeColor: '#ff9eb5', centerFill: '#ffe3ea', petalsCount: 8, tilt: 2,
                title: 'Carmesí',
                message: 'Hoy el mundo celebra el día en que llegaste para hacerlo más bonito. ❤',
                noteFreq: 783.99
            },
            {
                cx: 94, cy: 112, stemEndX: 126, stemEndY: 170, scale: 0.88,
                outerFill: 'url(#roseBlushOuter)', innerFill: 'url(#roseBlushInner)',
                strokeColor: '#c77c90', centerFill: '#a8566c', petalsCount: 7, tilt: -14,
                title: 'Blush',
                message: 'Por tu ternura, tu nobleza y la calma que regalas sin darte cuenta. 🌸',
                noteFreq: 523.25
            },
            {
                cx: 186, cy: 112, stemEndX: 154, stemEndY: 170, scale: 0.88,
                outerFill: 'url(#roseBlushOuter)', innerFill: 'url(#roseBlushInner)',
                strokeColor: '#c77c90', centerFill: '#a8566c', petalsCount: 7, tilt: 14,
                title: 'Alba',
                message: 'Que este nuevo año te abrace con momentos dulces y muy bonitos. 🌷',
                noteFreq: 698.46
            },
            {
                cx: 114, cy: 74, stemEndX: 132, stemEndY: 166, scale: 0.80,
                outerFill: 'url(#roseGoldOuter)', innerFill: 'url(#roseGoldInner)',
                strokeColor: '#c48a2b', centerFill: '#9e6914', petalsCount: 8, tilt: -10,
                title: 'Dorada',
                message: 'Que cada meta que te propongas brille como oro en tu camino. ✨',
                noteFreq: 587.33
            },
            {
                cx: 166, cy: 74, stemEndX: 148, stemEndY: 166, scale: 0.80,
                outerFill: 'url(#roseGoldOuter)', innerFill: 'url(#roseGoldInner)',
                strokeColor: '#c48a2b', centerFill: '#9e6914', petalsCount: 8, tilt: 11,
                title: 'Luz de Sol',
                message: 'Ojalá nunca te falte paz en el corazón ni motivos para sonreír. 💛',
                noteFreq: 659.25
            },
            {
                cx: 118, cy: 138, stemEndX: 135, stemEndY: 174, scale: 0.74,
                outerFill: 'url(#roseCrimsonOuter)', innerFill: 'url(#roseCrimsonInner)',
                strokeColor: '#ff9eb5', centerFill: '#ffe3ea', petalsCount: 7, tilt: -8,
                title: 'Pasión',
                message: 'Que cada día te sorprenda con un detalle que te haga feliz. 🌹',
                noteFreq: 493.88
            },
            {
                cx: 162, cy: 138, stemEndX: 145, stemEndY: 174, scale: 0.74,
                outerFill: 'url(#roseCrimsonOuter)', innerFill: 'url(#roseCrimsonInner)',
                strokeColor: '#ff9eb5', centerFill: '#ffe3ea', petalsCount: 7, tilt: 9,
                title: 'Eternidad',
                message: 'Hoy y siempre celebro tu vida y todo lo hermoso que eres. ✨',
                noteFreq: 880.00
            }
        ];

        function scheduleStep(fn, delay) {
            const id = setTimeout(fn, delay);
            sequenceTimers.push(id);
            return id;
        }

        function setActiveRoseHighlight(index) {
            activeRoseIndex = index;
            roseNodes.forEach((node, idx) => {
                node.classList.toggle('active-rose', idx === index);
            });
        }

        function displayRoseMessage(index, playSound = true) {
            const data = rosesData[index];
            if (!data) return;

            setActiveRoseHighlight(index);
            roseCounterBadge.textContent = `${index + 1}/${rosesData.length}`;
            flowerToastTitle.textContent = data.title;
            flowerToastText.textContent = data.message;
            flowerToast.classList.add('show');

            if (playSound) {
                music.playChime(data.noteFreq);
            }
        }

        btnCloseToast.addEventListener('click', (e) => {
            e.stopPropagation();
            flowerToast.classList.remove('show');
        });

        function revealNextRose(clientX, clientY) {
            if (state !== 'opened') return;

            if (revealedRoseCount < rosesData.length) {
                const idx = revealedRoseCount;
                revealedRoseCount += 1;
                const roseEl = roseNodes[idx];
                if (roseEl) {
                    roseEl.classList.add('bloomed');
                }

                bouquetScale = Math.min(1.28, Number((1 + revealedRoseCount * 0.035).toFixed(3)));
                bouquetContainer.style.setProperty('--bouquet-scale', bouquetScale);

                const rect = bouquetContainer.getBoundingClientRect();
                const cx = typeof clientX === 'number' ? clientX : rect.left + rect.width * 0.5;
                const cy = typeof clientY === 'number' ? clientY : rect.top + rect.height * 0.42;
                spawnSparkles(cx, cy, 16);

                displayRoseMessage(idx, true);

                if (revealedRoseCount === rosesData.length) {
                    hintText.textContent = 'Toca una rosa para releer · "Abrir Carta" para leer';
                } else {
                    hintText.textContent = `Toca el ramo para la rosa ${revealedRoseCount + 1}/${rosesData.length}`;
                }
            } else {
                const nextIdx = (activeRoseIndex + 1) % rosesData.length;
                bouquetScale = bouquetScale < 1.32
                    ? Number((bouquetScale + 0.04).toFixed(3))
                    : 1;
                bouquetContainer.style.setProperty('--bouquet-scale', bouquetScale);
                spawnSparkles(
                    typeof clientX === 'number' ? clientX : viewWidth / 2,
                    typeof clientY === 'number' ? clientY : viewHeight / 2,
                    12
                );
                displayRoseMessage(nextIdx, true);
            }
        }

        bouquetContainer.addEventListener('click', (e) => {
            revealNextRose(e.clientX, e.clientY);
        });

        /**
         * GENERADOR DE ROSAS EN CAPAS CON TALLO Y CÁLIZ
         */
        function buildRoseBouquet() {
            const svgNS = 'http://www.w3.org/2000/svg';
            const backFoliage = document.getElementById('foliage-back');
            const frontFoliage = document.getElementById('foliage-front');
            const rosesLayer = document.getElementById('roses-layer');

            function el(tag, attrs = {}) {
                const node = document.createElementNS(svgNS, tag);
                for (const [k, v] of Object.entries(attrs)) {
                    node.setAttribute(k, v);
                }
                return node;
            }

            function createLeaf(x, y, length, width, angleDeg, targetGroup) {
                const g = el('g', { transform: `translate(${x}, ${y}) rotate(${angleDeg})` });
                const d = `M 0 0 C ${width * 0.85} ${-length * 0.25}, ${width * 0.75} ${-length * 0.78}, 0 ${-length} C ${-width * 0.75} ${-length * 0.78}, ${-width * 0.85} ${-length * 0.25}, 0 0 Z`;
                g.appendChild(el('path', { d, fill: 'url(#leafRich)', stroke: '#173020', 'stroke-width': '0.6' }));
                g.appendChild(el('path', {
                    d: `M 0 ${-length * 0.06} L 0 ${-length * 0.86}`,
                    stroke: '#8ec4a0',
                    'stroke-width': '0.7',
                    opacity: '0.55',
                    fill: 'none'
                }));
                targetGroup.appendChild(g);
            }

            [
                [95, 132, 54, 21, -48],
                [185, 132, 54, 21, 48],
                [112, 112, 60, 23, -26],
                [168, 112, 60, 23, 26],
                [140, 106, 64, 24, 0],
                [76, 138, 46, 18, -68],
                [204, 138, 46, 18, 68]
            ].forEach(cfg => createLeaf(...cfg, backFoliage));

            [
                [84, 148, 40, 16, -58],
                [196, 148, 40, 16, 58],
                [115, 154, 36, 14, -32],
                [165, 154, 36, 14, 32]
            ].forEach(cfg => createLeaf(...cfg, frontFoliage));

            function createRoseItem(cfg, index) {
                const {
                    cx, cy, stemEndX, stemEndY, scale = 1,
                    outerFill, innerFill, strokeColor, centerFill,
                    petalsCount = 7, tilt = 0, title, message
                } = cfg;

                const g = el('g', {
                    class: 'rose-item',
                    role: 'button',
                    tabindex: '0',
                    'aria-label': `${title}: ${message}`
                });

                const midX = (cx + stemEndX) / 2 + (cx < 140 ? -6 : 6);
                const midY = (cy + stemEndY) / 2;
                g.appendChild(el('path', {
                    d: `M ${stemEndX} ${stemEndY} Q ${midX} ${midY} ${cx} ${cy + 14}`,
                    stroke: 'url(#stemGreen)',
                    'stroke-width': '3.2',
                    fill: 'none',
                    'stroke-linecap': 'round'
                }));

                const headGroup = el('g', {
                    class: 'rose-head-anim',
                    style: `transform-origin: ${cx}px ${cy}px; --rose-scale: ${scale};`
                });

                const roseInner = el('g', {
                    transform: `translate(${cx}, ${cy}) rotate(${tilt})`
                });

                roseInner.appendChild(el('path', {
                    d: 'M -14 14 Q -8 24 0 27 Q 8 24 14 14 Q 5 18 0 16 Q -5 18 -14 14 Z',
                    fill: 'url(#leafRich)',
                    stroke: '#173020',
                    'stroke-width': '0.6'
                }));

                roseInner.appendChild(el('circle', {
                    cx: '0', cy: '4', r: '26',
                    fill: 'rgba(20, 4, 10, 0.28)'
                }));

                for (let i = 0; i < petalsCount; i++) {
                    const deg = (360 / petalsCount) * i;
                    const petalGroup = el('g', { transform: `rotate(${deg})` });
                    const petalPath = 'M 0 -3 C -16 -13, -19 -31, 0 -33 C 19 -31, 16 -13, 0 -3 Z';
                    petalGroup.appendChild(el('path', {
                        d: petalPath,
                        fill: outerFill,
                        stroke: strokeColor,
                        'stroke-width': '0.85'
                    }));
                    roseInner.appendChild(petalGroup);
                }

                const midCount = Math.max(5, petalsCount - 1);
                for (let i = 0; i < midCount; i++) {
                    const deg = (360 / midCount) * i + 24;
                    const petalGroup = el('g', { transform: `rotate(${deg})` });
                    const petalPath = 'M 0 -1 C -12 -10, -14 -22, 0 -24 C 14 -22, 12 -10, 0 -1 Z';
                    petalGroup.appendChild(el('path', {
                        d: petalPath,
                        fill: innerFill,
                        stroke: strokeColor,
                        'stroke-width': '0.75'
                    }));
                    roseInner.appendChild(petalGroup);
                }

                roseInner.appendChild(el('path', {
                    d: 'M -9 -2 C -10 -12, 10 -12, 9 -2 C 10 8, -5 12, -8 4 C -10 -1, -2 -6, 2 -3 C 5 -1, 3 4, 0 3',
                    fill: 'none',
                    stroke: centerFill,
                    'stroke-width': '1.65',
                    'stroke-linecap': 'round'
                }));

                headGroup.appendChild(roseInner);
                g.appendChild(headGroup);

                const handleRoseTap = (clientX, clientY) => {
                    if (state !== 'opened') return;
                    if (index >= revealedRoseCount) {
                        revealNextRose(clientX, clientY);
                    } else {
                        bouquetScale = bouquetScale < 1.32
                            ? Number((bouquetScale + 0.04).toFixed(3))
                            : 1;
                        bouquetContainer.style.setProperty('--bouquet-scale', bouquetScale);
                        spawnSparkles(clientX, clientY, 12);
                        displayRoseMessage(index, true);
                    }
                };

                g.addEventListener('click', (e) => {
                    e.stopPropagation();
                    handleRoseTap(e.clientX, e.clientY);
                });

                g.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter' || e.key === ' ') {
                        e.preventDefault();
                        e.stopPropagation();
                        const rect = g.getBoundingClientRect();
                        handleRoseTap(rect.left + rect.width / 2, rect.top + rect.height / 2);
                    }
                });

                roseNodes.push(g);
                rosesLayer.appendChild(g);
            }

            rosesData.forEach(createRoseItem);
        }

        buildRoseBouquet();

        /**
         * PARTÍCULAS, PÉTALOS, DESTELLOS TÁCTILES Y PARALLAX EN CANVAS
         */
        const canvas = document.getElementById('particles-canvas');
        const ctx = canvas.getContext('2d');
        const parallaxLayers = document.querySelectorAll('.parallax-layer');
        let particles = [];
        let burstParticles = [];
        let celebrationMode = false;
        let viewWidth = window.innerWidth;
        let viewHeight = window.innerHeight;

        let targetNormX = 0;
        let targetNormY = 0;
        let currentNormX = 0;
        let currentNormY = 0;

        function updateParallaxTarget(nx, ny) {
            targetNormX = Math.max(-1, Math.min(1, nx));
            targetNormY = Math.max(-1, Math.min(1, ny));
        }

        window.addEventListener('deviceorientation', (e) => {
            if (e.gamma === null || e.beta === null) return;
            updateParallaxTarget(e.gamma / 28, (e.beta - 45) / 28);
        }, { passive: true });

        document.addEventListener('touchmove', (e) => {
            if (!e.touches || !e.touches[0]) return;
            const t = e.touches[0];
            updateParallaxTarget((t.clientX / viewWidth - 0.5) * 2, (t.clientY / viewHeight - 0.5) * 2);
        }, { passive: true });

        document.addEventListener('mousemove', (e) => {
            updateParallaxTarget((e.clientX / viewWidth - 0.5) * 2, (e.clientY / viewHeight - 0.5) * 2);
        }, { passive: true });

        function resizeCanvas() {
            viewWidth = window.innerWidth;
            viewHeight = window.innerHeight;
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            canvas.width = Math.floor(viewWidth * dpr);
            canvas.height = Math.floor(viewHeight * dpr);
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        class CelebrationSpark {
            constructor(x, y) {
                this.x = x;
                this.y = y;
                const angle = Math.random() * Math.PI * 2;
                const speed = Math.random() * 6.5 + 2;
                this.vx = Math.cos(angle) * speed;
                this.vy = Math.sin(angle) * speed - 2.2;
                this.gravity = 0.09;
                this.alpha = 1;
                this.decay = Math.random() * 0.015 + 0.009;
                this.size = Math.random() * 14 + 10;
                this.rotation = Math.random() * 360;
                this.spin = (Math.random() - 0.5) * 7;
                this.icon = ['✨', '❤', '🌹', '✦', '💛'][Math.floor(Math.random() * 5)];
            }

            update() {
                this.x += this.vx;
                this.y += this.vy;
                this.vy += this.gravity;
                this.vx *= 0.97;
                this.alpha -= this.decay;
                this.rotation += this.spin;
            }

            draw() {
                if (this.alpha <= 0) return;
                ctx.save();
                ctx.globalAlpha = this.alpha;
                ctx.translate(this.x, this.y);
                ctx.rotate((this.rotation * Math.PI) / 180);
                ctx.font = `${this.size}px serif`;
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillStyle = '#fff3c4';
                ctx.fillText(this.icon, 0, 0);
                ctx.restore();
            }
        }

        function spawnSparkles(x, y, count = 45) {
            const cx = typeof x === 'number' ? x : viewWidth / 2;
            const cy = typeof y === 'number' ? y : viewHeight / 2;
            for (let i = 0; i < count; i++) {
                burstParticles.push(new CelebrationSpark(cx, cy));
            }
        }

        document.addEventListener('touchstart', (e) => {
            if (e.touches && e.touches[0]) {
                spawnSparkles(e.touches[0].clientX, e.touches[0].clientY, 6);
            }
        }, { passive: true });

        class Particle {
            constructor(isPetal = false) {
                this.reset(isPetal, true);
            }

            reset(isPetal = false, randomY = false) {
                this.isPetal = isPetal;
                this.x = Math.random() * viewWidth;
                this.y = randomY ? Math.random() * viewHeight : (isPetal ? -20 : viewHeight + 10);
                this.size = isPetal ? (Math.random() * 6 + 5) : (Math.random() * 2.5 + 0.8);
                this.speedY = isPetal ? (Math.random() * 1.3 + 0.7) : -(Math.random() * 0.45 + 0.15);
                this.speedX = (Math.random() - 0.5) * 0.8;
                this.angle = Math.random() * Math.PI * 2;
                this.spin = (Math.random() - 0.5) * 0.04;
                this.opacity = Math.random() * 0.65 + 0.2;
                const colors = ['#fbe7a6', '#ffd1dc', '#ff8fa3', '#d4af37'];
                this.color = colors[Math.floor(Math.random() * colors.length)];
            }

            update() {
                this.y += this.speedY + currentNormY * 0.2;
                this.x += this.speedX + Math.sin(this.angle) * 0.35 + currentNormX * 0.3;
                this.angle += this.spin;

                if (!this.isPetal && this.y < -15) {
                    this.reset(false, false);
                } else if (this.isPetal && this.y > viewHeight + 20) {
                    this.reset(celebrationMode, false);
                }
            }

            draw() {
                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.rotate(this.angle);
                ctx.globalAlpha = this.opacity;

                if (this.isPetal) {
                    ctx.fillStyle = this.color;
                    ctx.beginPath();
                    ctx.ellipse(0, 0, this.size, this.size * 0.55, 0, 0, Math.PI * 2);
                    ctx.fill();
                } else {
                    const grad = ctx.createRadialGradient(0, 0, 0, 0, 0, this.size * 2.2);
                    grad.addColorStop(0, '#fff9e6');
                    grad.addColorStop(0.5, 'rgba(251, 231, 166, 0.45)');
                    grad.addColorStop(1, 'rgba(251, 231, 166, 0)');
                    ctx.fillStyle = grad;
                    ctx.beginPath();
                    ctx.arc(0, 0, this.size * 2.2, 0, Math.PI * 2);
                    ctx.fill();
                }
                ctx.restore();
            }
        }

        function initParticles() {
            particles = [];
            for (let i = 0; i < 44; i++) {
                particles.push(new Particle(false));
            }
        }

        function triggerPetalsBurst() {
            celebrationMode = true;
            for (let i = 0; i < 36; i++) {
                const p = new Particle(true);
                p.y = Math.random() * (viewHeight * 0.4) - 40;
                particles.push(p);
            }
        }

        function animateParticles() {
            currentNormX += (targetNormX - currentNormX) * 0.06;
            currentNormY += (targetNormY - currentNormY) * 0.06;

            parallaxLayers.forEach((layer) => {
                const depth = parseFloat(layer.getAttribute('data-depth') || '0.2');
                const px = (currentNormX * 18 * depth).toFixed(2);
                const py = (currentNormY * 18 * depth).toFixed(2);
                layer.style.setProperty('--px', `${px}px`);
                layer.style.setProperty('--py', `${py}px`);
            });

            ctx.clearRect(0, 0, viewWidth, viewHeight);

            particles.forEach(p => {
                p.update();
                p.draw();
            });

            burstParticles = burstParticles.filter(p => p.alpha > 0);
            burstParticles.forEach(p => {
                p.update();
                p.draw();
            });

            requestAnimationFrame(animateParticles);
        }

        /**
         * LÓGICA PRINCIPAL
         */
        const startOverlay = document.getElementById('start-overlay');
        const btnStart = document.getElementById('btn-start');
        const audioToggle = document.getElementById('audio-toggle');
        const iconSoundOn = document.getElementById('icon-sound-on');
        const iconSoundOff = document.getElementById('icon-sound-off');

        const giftEntrance = document.getElementById('gift-entrance');
        const topCaption = document.getElementById('top-caption');
        const giftFloater = document.getElementById('gift-floater');
        const giftShadow = document.getElementById('gift-shadow');
        const hintBanner = document.getElementById('hint-banner');
        const hintText = document.getElementById('hint-text');

        const giftBow = document.getElementById('gift-bow');
        const ribbonV = document.getElementById('ribbon-v');
        const ribbonH = document.getElementById('ribbon-h');
        const ribbonLid = document.getElementById('ribbon-lid');
        const giftLidGroup = document.getElementById('gift-lid-group');
        const giftBoxInterior = document.getElementById('gift-box-interior');
        const innerGlow = document.getElementById('inner-glow');
        const sideLetterWrapper = document.getElementById('side-letter-wrapper');

        const btnOpenLetter = document.getElementById('btn-open-letter');
        const letterModal = document.getElementById('letter-modal');
        const btnCloseLetter = document.getElementById('btn-close-letter');

        btnStart.addEventListener('click', () => {
            if (state !== 'waiting_start') return;
            state = 'appearing';

            music.startFloatingMusic();
            startOverlay.classList.add('hidden-overlay');
            spawnSparkles(viewWidth / 2, viewHeight / 2, 28);

            scheduleStep(() => {
                giftEntrance.classList.add('appeared');
                giftShadow.classList.add('visible');
                topCaption.classList.remove('opacity-0');
            }, 350);

            scheduleStep(() => {
                giftFloater.classList.add('floating');
                hintBanner.classList.add('visible');
                state = 'floating';
            }, 2500);
        });

        audioToggle.addEventListener('click', () => {
            const muted = music.toggleMute();
            audioToggle.setAttribute('aria-pressed', String(muted));
            iconSoundOn.classList.toggle('hidden', muted);
            iconSoundOff.classList.toggle('hidden', !muted);
        });

        function handleGiftTap() {
            if (state !== 'floating') return;
            state = 'opening';

            hintBanner.classList.remove('visible');
            music.playUnwrapAndOpenSound();
            spawnSparkles(viewWidth / 2, viewHeight / 2, 34);

            giftBow.classList.add('untying');
            ribbonLid.classList.add('untied');

            scheduleStep(() => {
                ribbonV.classList.add('untied');
                ribbonH.classList.add('untied');
            }, 450);

            scheduleStep(() => {
                giftLidGroup.classList.add('lid-opening');
                giftBoxInterior.classList.add('visible');
                innerGlow.classList.add('active');
            }, 1550);

            scheduleStep(() => {
                giftFloater.classList.remove('floating');
                giftFloater.classList.add('opened-state');
                bouquetContainer.classList.add('emerged');
            }, 2350);

            scheduleStep(() => {
                giftLidGroup.classList.add('lid-opened-away');
            }, 2800);

            scheduleStep(() => {
                sideLetterWrapper.classList.add('emerged');
                state = 'opened';
                music.startBouquetAmbient();
                revealNextRose();
            }, 3500);
        }

        giftFloater.addEventListener('click', handleGiftTap);
        giftFloater.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
                e.preventDefault();
                handleGiftTap();
            }
        });

        function openLetterModal(e) {
            if (e) e.stopPropagation();
            if (letterModal.classList.contains('open')) return;
            flowerToast.classList.remove('show');
            letterModal.classList.add('open');
            music.startHappyBirthdaySong();
            triggerPetalsBurst();
            spawnSparkles(viewWidth / 2, viewHeight / 2, 55);
            btnCloseLetter.focus();
        }

        function closeLetterModal() {
            if (!letterModal.classList.contains('open')) return;
            letterModal.classList.remove('open');
            if (state === 'opened') {
                music.startBouquetAmbient();
                if (activeRoseIndex >= 0) {
                    flowerToast.classList.add('show');
                }
            }
            btnOpenLetter.focus();
        }

        btnOpenLetter.addEventListener('click', openLetterModal);
        btnOpenLetter.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
                e.preventDefault();
                openLetterModal(e);
            }
        });

        btnCloseLetter.addEventListener('click', closeLetterModal);

        letterModal.addEventListener('click', (e) => {
            if (e.target === letterModal) {
                closeLetterModal();
            }
        });

        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && letterModal.classList.contains('open')) {
                closeLetterModal();
            }
        });

        initParticles();
        animateParticles();
    </script>
</body>
</html>
