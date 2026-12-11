# Notes de version

## 1.3.1 — QR code Bitcoin lisible par tous les wallets

- `support` : le QR code Bitcoin contient l'adresse seule au lieu de l'URI `bitcoin:…`, refusé par des wallets (constaté par Arnaud le 11 déc. 2026 : QR lu puis refusé). Comme le QR EVM (commun D-012). Test : le QR doit être égal à l'adresse.

## 1.3.0 — Euro ou dollar (USDC)

- `currency` : devise d'un scénario, euro ou dollar USDC (commun D-011), repris de renfort-crypto (renfort D-019) : `formatter` (€ / $), `rateText`, `readAmount`, `convert`, `convertAmounts`, `eurUsdcRate` (EURUSDC), `priceUsdc` (XUSDC ; XUSDT ÷ USDCUSDT ; prix en euros × EURUSDC), `priceIn`. Seul changement : `convertAmounts` reçoit la liste des champs (`{ prices, amounts }`) au lieu de ceux de renfort, codés en dur.

## 1.2.0 — Cours à la minute

- `klines` : `MinuteKlines` (cours de clôture de la bougie d'une minute, liste des paires chargée une fois, cache, paires inconnues jamais interrogées) et `parisToUtcMs`, repris de pmpa-crypto (commun D-010). Se combine avec `priceEurAsync`.

## 1.1.0 — Long et Short

- `renfort` : formules pour les deux sens (commun D-008) : `effectivePrice`, `addQuantity`, `quantityForTarget`, `limitPriceFor`, `breakEvenFor`, `latentGainFor`, `exposureFor`, type `Side`. En Long, elles redonnent exactement les formules en montant de la 1.0, inchangées.

## 1.0.0 — 5 octobre 2026

Première version : extraction du code commun de pmpa-crypto, dca-crypto et renfort-crypto (commun D-001 à D-007).

- `money` : arithmétique décimale exacte (decimal.js).
- `csv` : lecteur et écrivain CSV (RFC 4180, séparateur détecté).
- `format` : formatage à la française, montants dans une devise de cotation (EUR, USDT, USDC…).
- `parse` : nombres saisis à la française ou à l'anglaise.
- `storage` : stockage local préfixé, repli en mémoire.
- `binance` : liste des cours (deux hôtes), chemins de conversion en euros, arrondi des cours.
- `support` : auteur, GitHub Sponsors, adresses de don vérifiées par test.
- `theme`, `theme.css`, `ThemeToggle.svelte` : thème auto, clair, sombre.
- `Support.svelte` : fenêtre de soutien, QR codes générés dans le navigateur.
- `renfort` : formules de renfort (montant pour un PMP cible, prix limite, exposition, scénarios).
- `vite` : plugin de service worker hors ligne.
