# Yukon — Client da Club Penguin Journey (CPJ)

Source doobfuscated do client **Yukon** que roda a Club Penguin Journey
(`https://play.cpjourney.net`). Phaser 4 + socket.io, cenas em TypeScript/JS
compiladas via webpack. Este repo é a base customizada usada pelo
[cpj-native](https://github.com/carloscardoso-prog/cpj-native) (shell Electron
com gamepad).

## O que é customizado aqui

- **Seleção de servidor**: o client lista os servidores na cena `Servers`
  (ex: `Zipline`). As rows ficam em containers aninhados — para clicar via
  automação/gamepad, percorra a display tree da cena e ache a row pelo
  `name.text`. O shell cpj-native faz isso em `src/patches/direct-launch.js`
  e `autologin.js` (seleciona o Zipline e entra no mundo).
- **Login direto**: as cenas `Start` → `Login` → `PenguinSelect` →
  `PenguinLogin` → `Servers` → mundo são dirigíveis por DOM/cena; o device
  secret (`localStorage['secret']`) precisa ser o mesmo que a conta usou
  originally, senão o servidor rejeita com "Incorrect password".

## Build

```
npm install
npm run dev       # webpack serve
npm run build     # bundle de produção -> assets/scripts/client/
```

## Rodando com o shell cpj-native

O shell carrega a origem live do CPJ no Chromium do Electron e injeta os
patches (auto-login, seleção de servidor, gamepad). Para usar este source
compilado no lugar do bundle live, sirva `assets/scripts/client/yukon.min.js`
num origin próprio e aponte o `LIVE_URL` do cpj-native pra ele.

## Estrutura

- `src/scenes/` — cenas do client (Start, Login, Servers, interface, games)
- `src/engine/` — rede, penguin, pathfinding, widgets, input
- `editor/` — Phaser Editor 2D project (`.scene` files compilam pra código)
- `utils/` — scripts de build (crumbs etc.)

Upstream original: [wizguin/yukon](https://github.com/wizguin/yukon) (MIT).