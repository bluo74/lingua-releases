<div align="center">

<img src="docs/icon.png" width="96" alt="Icône de Lingua">

# Lingua

**Apprends l'anglais en utilisant ton PC, tout simplement.**

Lingua est un compagnon d'apprentissage pour Windows. Une petite mascotte, **Bubbo**,
vit sur ton bureau : elle traduit ce que tu lis à l'écran, t'explique les mots et te fait réviser au bon moment.

[![Télécharger pour Windows](https://img.shields.io/badge/T%C3%A9l%C3%A9charger-Windows%2010%20%2F%2011-2EE6D6?style=for-the-badge&logo=windows&logoColor=white&labelColor=141B2E)](https://github.com/bluo74/lingua-releases/releases/latest)

![Dernière version](https://img.shields.io/github/v/release/bluo74/lingua-releases?label=version&color=8B5CF6&labelColor=141B2E)
![Bêta publique](https://img.shields.io/badge/statut-b%C3%AAta%20publique-8B5CF6?labelColor=141B2E)
![Gratuit](https://img.shields.io/badge/prix-gratuit-2EE6D6?labelColor=141B2E)
![IA locale](https://img.shields.io/badge/IA-100%25%20sur%20ton%20PC-2EE6D6?labelColor=141B2E)

</div>

<p align="center">
  <img src="docs/lecture-ecran.jpg" width="820" alt="Lingua lit une phrase anglaise à l'écran et la traduit juste à côté">
</p>

> [!NOTE]
> Lingua est en **bêta publique**. Tout ce qui est décrit ici fonctionne, mais tu peux encore croiser des bugs.
> Ton avis compte : voir [Donner ton avis](#donner-ton-avis).

## Pourquoi Lingua ?

Lingua n'est ni un simple traducteur, ni une appli de leçons de plus. L'idée : transformer ce que tu fais
déjà sur ton ordinateur (jeux, vidéos, sites, messages) en **immersion en anglais**, sans changer tes habitudes.

## Ce que Lingua sait faire

### 🔍 Lire l'écran
Appuie sur **Ctrl + Alt + L**, entoure un texte anglais dans un jeu, une vidéo ou un site :
Lingua le lit et te le traduit juste à côté, avec les mots à retenir. **Ctrl + Alt + Maj + L** relit la même zone.

### 🎬 Suivre les sous-titres en direct
Lingua relit la zone des sous-titres deux fois par seconde et affiche la traduction dans une petite bulle que tu peux déplacer.

<p align="center"><img src="docs/sous-titres.jpg" width="620" alt="Bulle de sous-titres traduits en direct"></p>

### 🫧 Bubbo, ta mascotte
Il vit dans un coin de ton écran, te propose une question de temps en temps, se met en pause quand tu le demandes
et se fait oublier en mode silencieux.

<p align="center"><img src="docs/bubbo.png" width="360" alt="Bubbo et sa bulle de dialogue"></p>

### 🇫🇷 ↔ 🇬🇧 Immersion bilingue
Colle une phrase : tu la vois dans les deux langues, avec les expressions surlignées, des exemples et des astuces.
Si tu écris en anglais avec une faute, Lingua te montre la bonne phrase et t'explique pourquoi.

<p align="center"><img src="docs/immersion.jpg" width="760" alt="Page Immersion : phrase en français et en anglais, vocabulaire à retenir"></p>

### 🧠 Révisions espacées
Les mots que tu gardes reviennent au bon moment pour que tu ne les oublies pas.
Les réponses sont tolérantes (contractions, petites fautes de frappe).

<table>
  <tr>
    <td><img src="docs/revision.jpg" alt="Révision avec Bubbo"></td>
    <td><img src="docs/vocabulaire.jpg" alt="Liste de vocabulaire"></td>
  </tr>
</table>

### Et aussi
- Lecture à voix haute en anglais (voix de Windows).
- Pack débutant de 40 mots et expressions du quotidien.
- Lancement avec Windows et icône près de l'horloge.
- **Mises à jour automatiques** : une fois installé, Lingua se met à jour tout seul.

## Installer Lingua

1. Va sur la **[dernière version](https://github.com/bluo74/lingua-releases/releases/latest)**.
2. Dans **Assets**, télécharge `Lingua_x.y.z_x64-setup.exe` et lance-le.
3. Windows peut afficher « Windows a protégé votre ordinateur » : c'est normal pour une petite application
   pas encore connue de Microsoft. Clique sur **Informations complémentaires**, puis **Exécuter quand même**.

C'est tout. Les versions suivantes s'installent toutes seules (**Paramètres → Mises à jour**).

**Configuration :** Windows 10 ou 11, 64 bits. Pour la traduction par IA, 8 Go de RAM conseillés.

## Activer la traduction (gratuit, sur ton PC)

La traduction utilise [Ollama](https://ollama.com), qui fait tourner l'IA **directement sur ton ordinateur**.

1. Installe Ollama depuis <https://ollama.com/download>.
2. Dans Lingua, va dans **Paramètres → IA locale** et clique sur **Installer le modèle conseillé** (environ 3 Go).

Sans Ollama, le vocabulaire, les révisions et Bubbo fonctionnent quand même.

## Vie privée

- L'IA tourne **sur ton PC** : tes textes ne sont envoyés nulle part.
- La lecture de l'écran ne se fait **que quand tu la lances**, et aucune image n'est enregistrée.
- Pas de compte, pas de publicité.

## Ce qui arrive ensuite

| Étape | Contenu | État |
| --- | --- | --- |
| 0.1 | Mascotte, immersion bilingue, vocabulaire, révisions | ✅ |
| 0.2 | Mises à jour automatiques, animations fluides, lecture de l'écran | ✅ bêta |
| 0.3 | Questions de l'IA selon ce que tu fais, adaptation à ton niveau | 🔜 |
| 0.4 | Conversation vocale avec Bubbo | 🔜 |
| 1.0 | Immersion complète | 🔜 |

## Donner ton avis

Un bug, une idée, une traduction bizarre ? Ouvre une [issue](https://github.com/bluo74/lingua-releases/issues/new)
en décrivant ce que tu faisais, ce qui s'est passé et ta version de Lingua (**Paramètres → Mises à jour**).
Une capture d'écran aide beaucoup.

## Historique des versions

Toutes les nouveautés de chaque version sont sur la page [Releases](https://github.com/bluo74/lingua-releases/releases).

---

<sub>Ce dépôt sert à distribuer Lingua et ses mises à jour. Le code source n'est pas public pour le moment.</sub>
