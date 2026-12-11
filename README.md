# Kage — templo em Three.js

Landing page de uma experiência fictícia: uma caminhada noturna em cinco capítulos por um templo na montanha, em Kyoto, com um santuário 3D renderizado ao vivo no fundo da página.

**No ar:** https://kage-kappa-sooty.vercel.app

![Kage — primeira tela](docs/captura.jpg)

## Destaques

- **Cena 3D ao vivo** em Three.js, com névoa, chuva, folhas e reflexos, guiada pela rolagem.
- **Modo leve para celular:** em telas de toque o site desliga chuva e reflexos, limita a resolução e usa um regulador de quadros que baixa a resolução se a média passar de 23 ms. Num iPhone emulado, o site roda a 60 fps.
- **Janelas ao vivo:** os cards recortam a cena 3D por trás (recorte por tesoura no WebGL), medindo o DOM contra o canvas.
- **Escala de 80% no desktop feita com `rem`**, não com `zoom`, para o JavaScript e a cena continuarem medindo a tela certo.
- **Tipografia em pt-BR:** as máscaras de revelação do texto cortavam o acento das maiúsculas e foram corrigidas; o recorte da fonte japonesa (Noto Sans JP, 9,5 KB) cobre todos os caracteres usados.
- **Acessível sem WebGL:** `?nogl=1` mostra a versão sem 3D.

## Stack

HTML, CSS e JavaScript puros, sem etapa de build. Three.js r149.

## Rodar

Precisa de um servidor HTTP (aberta direto do disco, o navegador bloqueia a textura dos cards):

```bash
python -m http.server 4431 --directory site
```

Parâmetros na URL: `?nogl=1` (sem WebGL), `?lite=1` (força o modo leve) e `?shot=N` (abre parado na seção N).

## Estrutura

```
site/
├── index.html
├── css/kage.css     todo o estilo
├── css/fonts.css    fontes locais
├── js/kage.js       cena 3D, rolagem, menu
└── assets/          three.min.js, fontes, imagens das cenas
```

> Projeto de portfólio: Kage é uma marca fictícia.
