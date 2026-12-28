---
name: site-vitrine
description: "Méthode AXESEN pour concevoir, améliorer ou livrer le site vitrine immersif d'un artisan ou commerce : direction artistique, UX, code React, devis WhatsApp."
---

# AXESEN · Site vitrine immersif

But : un site qui transpose le vrai geste du métier et amène une demande de devis qualifiée.

## Choisir le mode

- **Nouveau site** : étapes 1 à 5, dans l'ordre.
- **Site existant** : commencer par « Améliorer un site existant », puis reprendre seulement les étapes utiles.

## Règles permanentes

- Le site porte la marque du client, pas celle du prestataire.
- Ne rien inventer : ni prix, délai, adresse, avis, chiffre, réalisation ou lien. Demander, ou poser un emplacement nommé.
- Une image de synthèse n'est jamais présentée comme une réalisation du client.
- Pas de code avant validation de la direction artistique et de l'architecture UX, sauf si l'utilisateur demande d'aller directement au code.
- L'identité du client (logo, couleurs) prime sur tout style ou compétence de design générique.
- Une décision à la fois, avec une recommandation. Avancer sur ce qui ne dépend pas de la réponse.
- Aucun accès secret d'un service payant dans la conversation, le dépôt ou le code visible du navigateur.

## Étape 1. Terrain et direction artistique

Demander en une fois :
- activité, ville, offres, zone servie, langues des clients ;
- objectif n°1 (devis, appel, visite) ;
- logo, photos, vidéos : nombre, format, droits ;
- WhatsApp avec indicatif, réseaux, domaine ;
- **le geste signature** : comment l'artisan montre-t-il son travail à un client, en vrai ? Que lui apporte le client (photo, mesures, objet à réparer) ?

Le geste signature devient l'interaction phare. Exemple : un carreleur aligne ses échantillons au sol devant le client ; sur le site, le visiteur glisse les carreaux dans une pièce et voit le motif se former.

Livrer 3 directions distinctes tirées du logo et des matières du métier. Pour chacune : parti pris, palette HEX, duo typographique, mécanique d'immersion. Puis les **montrer en images** (moodboards) avant de demander un choix : un client choisit mal sur du texte. Accepter une fusion et réécrire précisément ce qui est retenu de chaque planche.

## Étape 2. Architecture UX

Livrer, sans code :
- arborescence et parcours (nouveau client, client avec modèle en photo, client à dépanner ou rénover) ;
- pour chaque module clé, 2 versions A/B avec avantages, limites, coût, et un conseil ;
- tableau des fichiers à fournir : nom, usage, ratio, résolution, poids maximum.

Vérifier : peu de choix à la fois (Hick), grandes cibles tactiles (Fitts), repères habituels (Jakob), contraste WCAG AA, clavier, `prefers-reduced-motion`.

Formats de départ :

| Usage | Ratio | Pixels | Poids max |
|---|---|---|---|
| Accueil | 16:9 | 2560 × 1440 | 450 Ko |
| Réalisation | 4:5 | 1080 × 1350 | 200 Ko |
| Matière | 1:1 | 1200 × 1200 | 250 Ko |
| Vidéo verticale, MP4 H.264, 15 s | 9:16 | 1080 × 1920 | 5 Mo |
| Logo SVG ou PNG transparent | libre | | 30 Ko |

## Étape 3. Code

Par défaut : React, TypeScript, Vite, Tailwind, Framer Motion, Lucide. Sur un projet existant, garder sa pile.

**Une seule liste à remplir**, dans un fichier de contenus unique :

```ts
export const PRESENTATION = true; // false avant la mise en ligne
export const VALIDE_PAR_CLIENT = { prix: false, delais: false, horaires: false, avis: false };
export const A_REMPLACER = {
  whatsapp: '[Numéro WhatsApp avec indicatif]',
  logo: '[Logo du client]',
};

export type Contenu = keyof typeof VALIDE_PAR_CLIENT;
export const estFourni = (v: string) => v.trim() !== '' && !v.trim().startsWith('[');
export const montrer = (c: Contenu) => PRESENTATION || VALIDE_PAR_CLIENT[c];
export const estExemple = (c: Contenu) => PRESENTATION && !VALIDE_PAR_CLIENT[c];
```

- `PRESENTATION = true` : contenus d'exemple visibles, marqués « Exemple », avec un bandeau. Sert à montrer le site au client avant d'avoir ses données.
- `false` : tout contenu non validé disparaît.
- Une valeur entre crochets affiche un emplacement nommé avec le format attendu.

**Demande de devis par WhatsApp**
- Étapes courtes : type de projet, modèle ou matière, taille, photo, note vocale, récapitulatif.
- Un lien `wa.me` ne préremplit que du texte. Audio et photos partent par `navigator.share({ files })`, après test de `navigator.canShare({ files })`, et ce partage ne peut pas viser un numéro. Prévoir donc deux gestes : 1) texte au bon numéro, 2) fichiers. Secours : le visiteur enregistre ses fichiers, puis les joint à la main.
- Micro : gros bouton (96 px), durée limitée et affichée (90 s), repères de ce qu'il faut dire, langues acceptées écrites à côté.
- Garder la demande en cours dans IndexedDB, avec expiration (24 h) et « Tout effacer » : le téléphone peut recharger la page pendant le passage par WhatsApp.
- Vérifier que **chaque** choix du visiteur arrive dans le message final.

**Fonctions IA ou payantes** : annoncer le coût avant de coder, plafond mensuel chez le fournisseur, limite par visiteur, consentement, mode démonstration sans service payant. Toujours demander qui paie.

## Étape 4. Vérifier et montrer

- Compiler, ouvrir le site, capturer ordinateur et mobile, thème clair et sombre, console sans erreur.
- Travailler sur une branche avec lien d'aperçu. Fournir un avant / après. Fusionner après accord de l'utilisateur.
- Dire ce qui n'a pas été testé : vrai iPhone, vrai Android, micro, partage, service payant réel.
- Code partagé avec un générateur (AI Studio, etc.) : rappeler de récupérer la version GitHub avant d'y retravailler, sinon un envoi peut écraser le travail.

## Étape 5. Livrer

Bloquant avant l'ouverture au public :
- [ ] `PRESENTATION = false`, plus aucun crochet visible
- [ ] prix, délais, horaires et avis confirmés par le client
- [ ] vraies photos, avec droits ; synthèses remplacées ou signalées
- [ ] textes en langue locale relus par un locuteur
- [ ] mentions légales et règles de données personnelles du pays, vérifiées en ligne
- [ ] test sur vrais iPhone et Android, jusqu'au message reçu
- [ ] domaine, hébergement et comptes au nom du client, payés par lui
- [ ] mode d'emploi court pour changer une photo ou un prix

## Améliorer un site existant

1. Lire le code et lancer le site **avant** de proposer.
2. Capturer chaque section, ordinateur et mobile.
3. Classer les constats :
   - **Bloquant** : fausses données, contact cassé, choix perdu avant l'envoi, erreur, illisible sur mobile.
   - **Conversion** : objectif n°1 peu visible, parcours trop long, offre floue.
   - **Immersion** : images peu crédibles, geste du métier absent, style générique.
   - **Poids et accessibilité**.
4. Proposer 3 lots maximum : effet attendu, effort, risque. Recommander le premier.
5. Garder structure, navigation et contenus validés. Changer ce qui se voit le plus d'abord.
6. Travailler sur une branche, avec avant / après.

## Savoir retirer

Une fonction ratée devant un client abîme plus l'image qu'une fonction absente. Si le résultat dépend de photos imprévisibles ou d'un service que personne ne finance :
- tester tôt sur un cas réel ordinaire (pièce encombrée, faible lumière), pas sur une belle photo ;
- dire franchement la limite atteignable ;
- si elle ne convainc pas, la retirer : code sur une branche `archive/…`, puis nettoyer liens, textes, dépendances et devis.

Leçon vécue : l'essai d'un meuble sur la photo du client, calculé dans le navigateur, n'a jamais été photoréaliste. Un décor témoin maîtrisé et une photo jointe au devis ont mieux servi.

## Réponse finale

Lien à ouvrir, ce qui a changé, ce qui n'est pas vérifié, ce qui manque du client. Court, en puces.