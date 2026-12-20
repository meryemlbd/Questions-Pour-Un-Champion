# Questions pour un Champion

Jeu de quiz multijoueur (buzzer local S/D/K/L, manches Paris et Rapidité, Tournoi, Mission) développé en JavaScript vanilla (HTML/CSS/JS), sans framework ni bundler.

Projet 3pH — PISTE, Semestre 2, HESTIM, Cycle Ingénieur 2025/2026.

**Démo en ligne** : _(lien Vercel à compléter par le groupe)_

## Sommaire

- [Lancer le projet en local](#lancer-le-projet-en-local)
- [Architecture du code](#architecture-du-code)
- [Fonctionnalités implémentées](#fonctionnalités-implémentées)
- [Algorithme de difficulté adaptative](#algorithme-de-difficulté-adaptative)
- [Équipe](#équipe)

## Lancer le projet en local

Le jeu est 100 % statique (pas de build, pas de serveur backend). Deux façons de le lancer :

1. **La méthode la plus simple** : ouvrir `index.html` directement dans un navigateur.
2. **Méthode recommandée** (évite les problèmes de CORS avec `fetch()` sur `data/questions.json`) :

   ```bash
   npx serve .
   # ou
   python3 -m http.server 8080
   ```

   Puis ouvrir `http://localhost:8080`.

Aucune dépendance à installer et aucune variable d'environnement n'est nécessaire.

## Architecture du code

Le JavaScript est découpé en modules à responsabilité unique, chargés dans cet ordre précis (voir la balise `<script>` en bas de chaque page HTML) :

| Fichier | Rôle | Contenu |
|---|---|---|
| `assets/js/router.js` | Navigation entre les pages | Mise en surbrillance du lien actif |
| `assets/js/data.js` | **Données** | Banque de questions, pool de questions (mélange et anti-répétition), lecture/écriture dans localStorage (coins, historique, sauvegarde de partie) |
| `assets/js/tts.js` | **Audio / Quizmaster** | Synthèse vocale (TTS), effets sonores (SFX, Web Audio API), personnage Quizmaster (animations, répliques) |
| `assets/js/state.js` | **État partagé** | Variables globales de la partie en cours (joueurs, scores, timers, index de question) |
| `assets/js/ui.js` | **Interface** | Rendu des écrans, tableau des scores, timer visuel, notifications (toasts), graphiques Chart.js — aucune règle de jeu ici |
| `assets/js/game.js` | **Logique métier** | Déroulement de la partie, buzzer, validation des réponses, manches Paris/Rapidité, jokers, mission, mini-jeu, recommandations |
| `assets/js/app.js` | **Point d'entrée** | Communication entre les modules (sauvegarde automatique, événements aléatoires), initialisation de la page |
| `assets/js/tournament.js` | **Mode Tournoi** | Tableau du tournoi (bracket), demi-finales, finale, classement — module indépendant, dédié à `tournament.html` |

Cette séparation suit le principe **données / logique métier / interface utilisateur** : `data.js` ne touche jamais au DOM, `ui.js` ne contient aucune règle de jeu et `game.js` orchestre les deux.

> Historique : le projet tenait auparavant dans un unique fichier `app.js` (~2 200 lignes). Il a été refactorisé en modules distincts sans changer le comportement (même ordre d'exécution, mêmes variables globales). Voir le commit `refactor: split app.js into modules`.

## Fonctionnalités implémentées

- **Génération de questions** : mélange aléatoire, aucune répétition au cours d'une même partie, banque de 480 questions (JSON externe avec solution de repli sur une banque intégrée si le fetch échoue).
- **Difficulté adaptative** en temps réel (voir la section dédiée ci-dessous).
- **Score avancé** : bonus de rapidité, malus en cas de mauvaise réponse, retour visuel (Quizmaster, fenêtres contextuelles) et sonore (voix TTS et effets sonores synthétisés).
- **Manche Paris** : mise de points avant la question, gain ou perte de la mise.
- **Manche Rapidité** : le premier joueur à buzzer répond, avec des bonus et des malus spécifiques.
- **Mode Tournoi** : tableau de tournoi à 4 joueurs, demi-finales, match pour la 3ᵉ place, finale, statistiques détaillées par joueur **et par match**.
- **Jokers** : 50/50, élimination de 2 réponses, révélation de la bonne réponse.
- **Mini-jeu bonus (Code Chrono)** : jeu de mémoire basé sur des séquences à reproduire dans un temps limité.
- **Événements aléatoires** : bonus de vitesse, doublement des points, temps supplémentaire, mélange des réponses, coins gratuits.
- **Historique, recommandations automatiques et sauvegarde/reprise de partie**.
- **Statistiques graphiques** (Chart.js) : évolution des scores, répartition par thème.
- **Buzzer tactile par joueur** (en plus des touches S/D/K/L) : utilisable au clavier, sur écran tactile ou à la souris, avec un bouton par joueur.

## Algorithme de difficulté adaptative

La difficulté (temps de réponse alloué) est recalculée **en continu**, à partir du taux de réussite global de la partie :

```js
function getAdaptiveTime() {
  const total = totalCorrect + totalWrong;
  if (total < 3) return 30;           // pas assez de données -> facile
  const rate = totalCorrect / total;
  if (rate > 0.75) return 12;         // > 75 % de réussite -> difficile (12 s)
  if (rate > 0.50) return 20;         // > 50 % de réussite -> moyen (20 s)
  return 30;                          // sinon -> facile (30 s)
}
```

Le badge de difficulté et la couleur du chronomètre suivent le même calcul (`getDifficultyLabel()`), offrant ainsi un retour visuel immédiat aux joueurs.

Le score bénéficie indirectement de cet ajustement : moins de temps disponible réduit la fenêtre permettant d'obtenir le bonus de rapidité. La difficulté influence donc à la fois le temps **et** la valeur potentielle du score.
