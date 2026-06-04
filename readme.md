
<div align="center">

# 📈 Finance PEA

**Suivi de portefeuille pour le PEA — une app de bureau macOS, simple et élégante.**

Garde un œil sur ton Plan d'Épargne en Actions : cours en direct, performance réelle,
dividendes à venir et comparaison aux placements de référence — le tout dans une interface
épurée, en français, pensée pour aller à l'essentiel.

![Plateforme](https://img.shields.io/badge/Plateforme-macOS-000?logo=apple&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-2b2e3a?logo=electron&logoColor=9feaf9)
![Universal](https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universel-5a5bf0)
![Données](https://img.shields.io/badge/Données-Yahoo%20Finance-7c3aed)

</div>

---

## ✨ C'est quoi ?

**Finance PEA** est une application de bureau pour **macOS** dédiée au suivi d'un
**PEA** (Plan d'Épargne en Actions français). Elle se concentre volontairement sur les
valeurs **éligibles au PEA** — la Bourse européenne (Euronext Paris, Amsterdam, Bruxelles,
Lisbonne, Dublin) — pour rester claire et pertinente.

L'app vit dans la **barre de menus** : elle reste discrètement en arrière-plan pour
surveiller tes cours et te prévenir, et s'ouvre en grand quand tu veux analyser ton portefeuille.

> 🔒 **Tes données restent chez toi.** Aucun compte, aucune inscription. Tout est stocké
> localement sur ton Mac. Les cours proviennent de Yahoo Finance (différés).

---

## 🧭 Les écrans

| Écran | Ce qu'il fait |
|-------|---------------|
| 🗂️ **Ma liste** | Tes valeurs favorites en un coup d'œil — cartes avec cours, variation et mini-graphique. Catégories, vue *heatmap*, glisser-déposer, alertes de prix. |
| ✉️ **Enveloppes** | Des portefeuilles virtuels : « et si j'avais investi tant, à telle date ? ». Backtest de la performance à partir d'achats datés. |
| 💼 **Mon PEA** | Ton portefeuille **réel** : valeur totale, plus/moins-value, liquidités, rendement, dividendes annuels, suivi du **plafond de 150 000 €**, répartition & alerte de concentration, courbe d'évolution. |
| 📊 **Comparateur** | Compare l'évolution réelle de ton PEA (ou d'une enveloppe) au **Livret A**, à l'**inflation** et à un **ETF Monde**. |
| 📝 **Notes** | Tes notes et idées d'investissement, au même endroit. |
| ⚙️ **Réglages** | Thème clair/sombre, couleur d'accent, densité d'affichage, **export / import de sauvegarde**. |

---

## 🎯 Fonctionnalités clés

- 💶 **Cours & graphiques** en direct (différés) des valeurs Euronext éligibles PEA
- 📐 **Performance réelle** : P&L latente, rendement annualisé (XIRR), courbe du portefeuille
- 💸 **Dividendes** : historique, prévisions, montant annuel estimé, crédit automatique en liquidités
- 🔔 **Alertes de prix** (seuil ou variation %) avec notifications macOS
- 📅 **Résumé quotidien** de ton portefeuille
- 🏦 **Suivi du plafond PEA** (150 000 €) et repères de fiscalité
- 🌗 **Thème clair / sombre** + couleur d'accent personnalisable
- 💾 **Sauvegarde** complète exportable dans un fichier (à faire avant de changer d'ordinateur)
- 🔄 **Mises à jour automatiques** : l'app se met à jour seule, en silence, sans réinstaller

---

## 🚀 Installation

1. Télécharge le fichier **`Finance-PEA-x.y.z.dmg`** depuis la page
   [**Releases**](../../releases/latest).
2. Ouvre le `.dmg` et glisse **Finance PEA** dans le dossier **Applications**.
3. **Au tout premier lancement** (l'app n'est pas signée par Apple) :
   **clic droit sur l'app → Ouvrir**, puis confirme **Ouvrir**.
   Les fois suivantes, ouverture normale — et les mises à jour sont ensuite automatiques.

> 💡 Le `.dmg` est **universel** : il fonctionne sur Mac **Apple Silicon** (M1/M2/M3…)
> **et Intel**. Pense à installer l'app dans **/Applications** (et non dans Documents).

---

## 🛠️ Pour les développeurs

Projet **Electron**. Le cœur métier est en modules ESM partagés (`shared/`) ; les calculs
financiers sont purs et testables (`shared/finance.js`).

```bash
npm install        # installer les dépendances (une fois)
npm start          # lancer l'app en local
npm run dist       # construire le .dmg + .zip universels → dist/
npm run publish    # construire ET publier sur GitHub Releases (nécessite GH_TOKEN)
```

L'architecture détaillée (couches, shim `chrome.*`, mises à jour) est décrite dans
[`CLAUDE.md`](CLAUDE.md) et [`desktop/README.md`](desktop/README.md).

---

<div align="center">
<sub>Fait avec soin pour suivre sereinement son PEA · Cours fournis par Yahoo Finance (différés)</sub>
</div>
