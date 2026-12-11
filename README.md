<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="color-scheme" content="only light">
<title>JB Studio Criativo</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Jost:wght@200;300;400&display=swap" rel="stylesheet">
<style>
  :root { color-scheme: only light; }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --terracotta: #C47A45;
    --olive: #6B6840;
    --sage: #A8B5A2;
    --linen: #EDE5D8;
    --linen-light: #F5F0EA;
    --linen-dark: #E0D5C5;
    --text: #2E2A24;
    --muted: #7A7060;
  }

  html { scroll-behavior: smooth; color-scheme: only light; background-color: #F5F0EA; }

  body {
    background-color: #F5F0EA !important;
    color: #2E2A24 !important;
    font-family: 'Jost', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
    -webkit-text-size-adjust: 100%;
    color-scheme: only light;
  }

  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 100;
  }

  .palette { display: flex; height: 5px; width: 100%; position: fixed; top: 0; left: 0; z-index: 200; }
  .palette span { flex: 1; }

  .cover {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 80px 40px;
    position: relative;
    background: linear-gradient(150deg, #F5F0EA 0%, #EDE5D8 50%, #E0D5C5 100%);
    overflow: hidden;
  }

  .blob { position: absolute; border-radius: 50%; pointer-events: none; }
  .blob-1 { top: -100px; right: -100px; width: 500px; height: 500px; background: radial-gradient(circle, rgba(196,122,69,0.10) 0%, transparent 65%); }
  .blob-2 { bottom: -80px; left: -80px; width: 400px; height: 400px; background: radial-gradient(circle, rgba(107,104,64,0.08) 0%, transparent 65%);
