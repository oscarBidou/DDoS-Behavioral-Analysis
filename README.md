# Détection comportementale de DDoS par analyse de séries temporelles IRT

> Résumé de recherche — Juin 2026

---

## 1. Problématique

L'objectif est de **distinguer un flux de requêtes humain d'un flux bot** dans le cadre de la mitigation de DDoS, sans recourir aux méthodes classiques (rate limiting, IP blacklisting, CAPTCHAs, fingerprinting réseau).

L'approche retenue est **comportementale au sens cognitif** : elle s'appuie uniquement sur la **durée inter-requête (IRT — Inter-Request Time)** et l'analyse de séries temporelles associée.

### Hypothèse centrale

Les humains produisent des séries temporelles d'IRT avec une **structure statistique caractéristique**, héritée de leurs contraintes cognitives (attention, motricité, décision). Cette structure est difficile à imiter pour un bot sans connaissance précise du modèle.

---

## 2. Fondements cognitifs

Les délais inter-requêtes humains sont le reflet de plusieurs couches de traitement :

| Couche | Échelle temporelle | Phénomène |
|---|---|---|
| Réflexes moteurs | ~100 ms | Loi de Fitts (pointage) |
| Traitement de l'information | ~500 ms – 2 s | Loi de Hick-Hyman (décision) |
| Lecture / compréhension | ~1 – 10 s | Corrélé à la densité du contenu |
| Attention / distraction | ~10 – 60 s | Cycles d'attention vagabonde |
| Fatigue | minutes | Ralentissement progressif |

La **superposition de ces processus à différentes échelles** produit un signal avec des corrélations à longue portée — caractéristique du **bruit 1/f**.

---

## 3. Le bruit 1/f (bruit rose)

### Définition

Le bruit 1/f se définit par sa densité spectrale de puissance :

```
S(f) ∝ 1/f^α     avec α ≈ 1
```

| Type de bruit | α | Caractère |
|---|---|---|
| Bruit blanc | α ≈ 0 | Aléatoire pur, sans mémoire |
| **Bruit rose (1/f)** | **α ≈ 1** | **Corrélations longue portée — typique humain** |
| Bruit brun | α ≈ 2 | Trop lisse, intégrale du blanc |

### Lien avec l'exposant de Hurst H

```
α = 2H - 1   (pour un fractional Brownian motion)
```

- **H = 0.5** → mémoire nulle (random walk pur, bot naïf)
- **H ≈ 0.7–0.9** → persistance, corrélations longue portée (humain)

### Origine cognitive (Gilden, 2001 — *Science*)

Les temps de réaction humains sur tâches répétitives suivent du 1/f noise indépendamment de la tâche. Hypothèses explicatives : superposition de processus à différentes constantes de temps, criticité auto-organisée (SOC) du cerveau.

### Limites pratiques

- L'estimation spectrale fiable requiert **N > 1000–2000 points**
- Sur des sessions web (10–30 requêtes), les méthodes spectrales sont peu fiables
- La FFT naïve souffre de *spectral leakage* — préférer Welch, Whittle, ou DFA

---

## 4. Architecture de la solution proposée

### Pipeline général

```
Phase 1 — Profil de référence "humain" (offline)
  ├── Collecter des séries IRT légitimes sur la population cible
  ├── Extraire les features statistiques clés
  └── Construire un modèle de baseline par type de service/page

Phase 2 — Scoring en ligne (par session entrante)
  ├── Fenêtre glissante : 15–20 premières requêtes
  ├── Extraction des features en temps réel
  └── Comparaison au modèle de référence → score d'anomalie

Phase 3 — Décision et mitigation
  └── Seuil adaptatif → challenge / drop / throttle
```

### Features recommandées sur fenêtre courte (10–20 requêtes)

| Feature | Fenêtre minimale | Robustesse adversariale | Remarque |
|---|---|---|---|
| Coefficient de variation σ/μ | 8–10 req | Moyenne | Bot régulier → CV trop faible |
| Ratio burst / pause | 10–15 req | Bonne | Structure temporelle humaine |
| Distribution des IRT (log-normale vs exponentielle) | 15–20 req | Moyenne | Test KS vs baseline |
| Autocorrélation lag-1 | 10 req | Bonne | Persistance locale |
| **Entropie de permutation (Bandt-Pompe)** | **10–15 req** | **Très bonne** | **Recommandé en priorité** |
| Exposant de Hurst (R/S ou DFA) | 50+ req | Très bonne | Trop lent pour décision rapide |

---

## 5. L'entropie de permutation — méthode recommandée

Proposée par Bandt & Pompe (2002), elle est particulièrement adaptée aux **séries courtes et non-stationnaires**.

### Principe

1. Découper la série IRT en motifs d'ordre local de longueur `m` (ex : m=3)
2. Encoder chaque triplet par son pattern de rang : `(↑↑↓)`, `(↓↑↑)`, etc. — il y a `m!` patterns possibles
3. Calculer l'entropie de Shannon sur la distribution des patterns observés

### Interprétation

| Profil | Entropie de permutation |
|---|---|
| Bot régulier (fixed delay) | Très basse — un seul pattern dominant |
| Bot aléatoire pur | Maximale — distribution uniforme |
| **Humain** | **Élevée mais pas maximale — structure cognitive présente** |

C'est cette zone intermédiaire structurée qui est la signature humaine.

### Avantages

- Fonctionne sur N = 10–20 points
- Robuste au bruit et aux outliers
- Utilisé en neurosciences pour les mêmes raisons (séries courtes, non-stationnaires)
- Rapide à calculer en temps réel

---

## 6. Génération de flux humain synthétique

Pour entraîner et valider le modèle, il est nécessaire de générer des flux IRT réalistes. La recette recommandée est une **superposition de couches** :

```
IRT(t) = base_rate(t)           ← Log-normale ou Weibull
        + attention_drift(t)    ← Ornstein-Uhlenbeck (processus lent, corrélé)
        + burst_process(t)      ← Processus de Hawkes (bursts auto-excités)
        + pink_noise(t)         ← fractional Gaussian noise, H ≈ 0.8
```

### Ce qu'il ne faut PAS faire

```python
# Bot naïf — trop aléatoire
irt = np.random.exponential(scale=2.0, size=N)

# Bot régulier — trop uniforme
irt = np.ones(N) * 2.0 + small_noise
```

### Génération du composant 1/f

**Algorithme de Voss-McCartney** : génère du bruit rose en temps réel sans FFT, par superposition de registres aléatoires mis à jour à des fréquences dyadiques (1/2, 1/4, 1/8...). Adapté au streaming.

En Python, les librairies `stochastic` et `fbm` fournissent directement un fractional Gaussian noise avec paramètre H.

### Principes à respecter dans le générateur

- Distribution de base **log-normale** (μ, σ) — les IRT humains sont asymétriques à droite
- **Bursts** : courtes séquences de requêtes rapides (processus de Hawkes)
- **Pauses** : pertes d'attention modélisables par un processus de Poisson inhomogène
- **Persistance** : composant fGn avec H ∈ [0.65, 0.90]
- Variations selon le **type de page** (API JSON ≠ navigation HTML ≠ formulaire)

---

## 7. Limites de l'approche

### Limites intrinsèques

- **Fenêtre de décision courte** : 10–20 requêtes donnent peu d'information statistique ; les premières requêtes d'une session sont forcément incertaines
- **Non-stationnarité** : le comportement humain varie selon l'heure, la fatigue, le device, la qualité du réseau
- **Variabilité inter-individuelle** forte : certains humains cliquent très vite, d'autres très lentement
- **Cold start** : impossible de scorer les toutes premières requêtes d'une nouvelle session

### Limites adversariales

- Un attaquant **averti** qui connaît le modèle peut générer du fGn synthétique et contourner la détection
- L'imitation du 1/f noise est computationnellement accessible (cf. Voss-McCartney) — ce n'est pas une barrière technique infranchissable
- Les bots headless (Playwright, Puppeteer) avec randomisation peuvent approcher des distributions réalistes sur les features simples (CV, distribution)

### Limites opérationnelles

- Nécessite un **corpus de référence** de trafic légitime propre à chaque service — pas de modèle universel
- Sensible aux **CDN et proxies** qui agrègent plusieurs utilisateurs sur une même IP
- Les **utilisateurs mobiles sur réseau dégradé** peuvent présenter des IRT artificiellement longs et irréguliers

---

## 8. Références bibliographiques

### Fondements cognitifs et 1/f noise

- **Gilden, D.L. (2001)**. *Cognitive emissions of 1/f noise*. Science, 294(5); article fondateur sur le bruit rose dans les RT humains
- **Van Orden, G.C. et al. (2003)**. *Self-organization of cognitive performance*. Journal of Experimental Psychology: General
- **Bandt, C. & Pompe, B. (2002)**. *Permutation entropy: A natural complexity measure for time series*. Physical Review Letters, 88(17)

### Détection bot via timing comportemental

- **Chu, Z. et al. (2012)**. *Detecting Automation of Twitter Accounts: Are You a Human, Bot, or Cyborg?* IEEE Transactions on Dependable and Secure Computing
- **Sheng, C. et al. (2018)**. *Bot or Human? Deep Learning for Behavioral Distinction* — utilise les inter-arrival times comme feature principale

### Analyse de séries temporelles pour la cybersécurité

- **Shibahara, T. et al. (2017)**. *Malicious URL Sequence Detection using Event De-noising Convolutional Neural Network*
- **Bhuyan, M.H. et al. (2014)**. *Network Anomaly Detection: Methods, Systems and Tools*. IEEE Communications Surveys & Tutorials
- **Zhu et al. (2022)**. *HMM-based behavioral fingerprinting for DDoS mitigation*

---

## 9. Pistes de développement

### Prototype recommandé (ordre de priorité)

1. **Générateur de flux synthétique** : fGn (H=0.8) + Hawkes + log-normale, paramétrable
2. **Extracteur de features** : entropie de permutation, CV, autocorrélation lag-1, ratio burst/pause
3. **Baseline humain** : entraîné sur trafic légitime réel, par type de service
4. **Scorer en ligne** : fenêtre glissante 15–20 req, KS-test + entropie de permutation, score composite
5. **Évaluation adversariale** : tester avec des bots qui ajoutent du bruit, du fGn, des délais log-normaux

### Combinaisons possibles avec d'autres signaux

L'approche IRT peut être combinée, sans perdre l'esprit behavioral, avec :
- **Séquences de navigation** (ordre des URLs visitées)
- **Entropie des user-agents et headers HTTP**
- **Patterns de mouse movement / scroll** (si côté client disponible)

---

*Document généré à partir d'une session de recherche exploratoire. Les références sont à vérifier avant usage académique ou production.*
