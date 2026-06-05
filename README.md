<img width="453" height="673" alt="Снимок экрана — 2026-06-05 в 10 33 41" src="https://github.com/user-attachments/assets/a3a9e17f-63f8-424d-8b16-950e26ea65c2" />
# 🌙 MapToSelf

> Bot Telegram conversationnel basé sur LLM qui génère des analyses 
> psychologiques personnalisées en 3 langues (RU/FR/EN).

🤖 **Essayer le bot :** [@MapToSelfBot](https://t.me/MapToSelfBot)

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-green.svg)](https://openai.com/)
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)]()
[![Status](https://img.shields.io/badge/status-Beta-orange.svg)]()

---

## 📖 À propos

MapToSelf est un bot Telegram qui génère des analyses psychologiques 
approfondies en s'appuyant sur l'astrologie comme grille de lecture 
jungienne. Le bot combine :

- 🤖 **GPT-4o** pour la génération de texte personnalisé
- 🌌 **Swiss Ephemeris** pour les calculs astronomiques précis
- 🗣️ **3 langues** (russe, français, anglais) avec accord grammatical
- 💬 **Conversation libre** avec mémoire de contexte
- 🔒 **Conformité RGPD** intégrée

Le bot est conçu de A à Z : architecture, prompt engineering, 
infrastructure, design des flux utilisateurs, conformité légale.

---

## 🖼️ Aperçu

### Écran d'accueil

<img width="450" height="666" alt="Снимок экрана — 2026-06-05 в 10 34 53" src="https://github.com/user-attachments/assets/b6e50cdb-2358-4334-9c44-34310230590b" />

### Exemple d'analyse

<img width="453" height="673" alt="Снимок экрана — 2026-06-05 в 10 33 41" src="https://github.com/user-attachments/assets/16bd4802-43a9-47ba-a457-ae6d3e0e0d48" />

<img width="312" height="293" alt="Снимок экрана — 2026-06-05 в 10 25 05" src="https://github.com/user-attachments/assets/d5a4e6d8-1155-409d-bf69-46eb31d3afa7" />

### Conversation libre

<img width="637" height="427" alt="Снимок экрана — 2026-06-05 в 10 28 33" src="https://github.com/user-attachments/assets/68568b53-160a-46b0-9976-62e446af9be3" />


## 🏗️ Architecture

```

┌─────────────────┐
│  Utilisateur    │
│   (Telegram)    │
└────────┬────────┘
│
▼
┌─────────────────┐      ┌──────────────────┐
│   Bot Python    │◄────►│  SQLite Database │
│  (Telegram API) │      │  (Users, Cache)  │
└────────┬────────┘      └──────────────────┘
│
├──────────────┬──────────────────┐
▼              ▼                  ▼
┌─────────────┐  ┌─────────────┐  ┌──────────────┐
│  GPT-4o     │  │   Swiss     │  │ Nominatim    │
│ (analyses)  │  │  Ephemeris  │  │ (géocodage)  │
└─────────────┘  └─────────────┘  └──────────────┘

```

**Approche multi-modèle** pour optimiser les coûts :
- `GPT-4o` → analyses complexes (analyse natale, prévisions, synastrie)
- `GPT-4o-mini` → réponses aux questions, textes courts

**Résultat :** ~30€/mois pour 200 utilisateurs actifs.

---

## 🛠️ Stack technique

| Catégorie | Technologies |
|-----------|--------------|
| **Backend** | Python 3.11, python-telegram-bot |
| **LLM** | OpenAI API (GPT-4o, GPT-4o-mini) via proxy GPTunnel |
| **Calculs** | Swiss Ephemeris (pyswisseph) |
| **Géocodage** | OpenStreetMap Nominatim |
| **Base de données** | SQLite |
| **Infrastructure** | Hetzner Cloud (Ubuntu 24.04), Docker |
| **Monitoring** | systemd, journalctl |

---

## ✨ Fonctionnalités

### 🆓 Gratuit
- Analyse natale personnalisée (1500+ mots)
- Conversation libre avec le bot
- 3 langues (RU/FR/EN)

### 💎 Sections approfondies
- 🔮 Mission de vie
- ♾ Tâches karmiques
- 💚 Santé et corps
- 💼 Carrière
- 💰 Finances
- 💕 Relations

### 🤝 Autres modules
- 💞 Synastrie (compatibilité de couple, 7 sphères notées)
- 📅 Prévisions annuelles (transits détaillés mois par mois)
- 👶 Cartes d'enfants (6 sections dédiées aux parents)

---

## 🧠 Prompt engineering

Le cœur du produit est un système de **15+ system prompts** structurés, 
chacun :

- Adapté à chaque langue (RU/FR/EN) avec accord grammatical
- Conçu pour minimiser les hallucinations
- Inclut un "black list" de phrases interdites (stéréotypes, formules vides)
- Force la précision astrologique (degrés, orbes, maisons)
- Génère des sorties de 2000-3000 mots structurées en 7 parties

**Exemple de défi résolu :** GPT-4o a tendance à utiliser le masculin 
par défaut en russe. Solution : passage du champ `user.gender` dans le 
prompt + règles d'accord explicites + liste de constructions interdites 
("ты человек, который..." → "тебе свойственно...").

---

## 📊 Métriques

| Métrique | Valeur |
|----------|--------|
| Langues supportées | 3 (RU/FR/EN) |
| System prompts | 15+ |
| Longueur moyenne d'analyse | 2 500 mots |
| Coût moyen par utilisateur | ~0,15€ |
| Temps de génération | 30-60 secondes |

---

## 🔒 Conformité

- ✅ Politique de confidentialité trilingue (RGPD)
- ✅ Consent flow avant collecte de données
- ✅ Mineurs : flux dédié pour les cartes d'enfants avec garde-fous
- ✅ Disclaimers médicaux et juridiques sur les sections sensibles
- ✅ Données hébergées en Europe (Hetzner, Allemagne)

---

## 🚧 Statut

**Beta privée** — bot en cours de test avec utilisateurs proches.
Lancement public prévu une fois validés :
- ✅ Qualité des analyses (en cours, itération continue)
- ✅ Conformité RGPD
- 🔄 Système de paiement externe (en développement)
- 🔄 Onboarding utilisateur affiné

---

## 👤 Auteure

**Anastasiia Belosludtseva**
Junior AI Engineer — Paris, France

- 🔗 [LinkedIn](https://linkedin.com/in/a-belosludtseva)
- 📧 a.belosludtseva@hotmail.com
- 🐙 [GitHub](https://github.com/madamanastasia)

---

## 📝 Note

Ce dépôt contient la **documentation architecturale** du projet.
Le code de production n'est pas open source.
Pour toute question technique ou démo, n'hésitez pas à me contacter.

