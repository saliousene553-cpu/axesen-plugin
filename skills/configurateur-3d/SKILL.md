---
name: configurateur-3d
description: "Méthode AXESEN pour créer ou rendre plus réaliste un studio 3D ou configurateur de produit (modèle, matière, couleur), avec catalogue unique et vues synchronisées."
---

# AXESEN · Configurateur 3D réaliste

Pour meubles, tissus, portes, bijoux, carrelage : tout produit avec modèles, matières et couleurs.

## Principe

Trois briques, une seule source de vérité :
1. **Catalogue** : une fiche par modèle alimente toutes les vues.
2. **Studio 3D** en direct (Three.js) : tourner autour, zoomer.
3. **Décor témoin** : images calculées hors ligne, teintes dans le navigateur. Plus réaliste et léger pour un téléphone.

## Commencer

- L'enseigne et le décor 3D sont ceux du client.
- Demander 3 à 5 vraies photos du produit et du lieu. Sans photo, prévenir que les formes seront provisoires.
- Projet existant : le lancer, capturer l'état actuel, lister les écarts avec les photos. Garder disposition et navigation.
- Travailler sur une branche, livrer un avant / après.

## 1. Catalogue unique

```ts
export interface Modele {
  id: string;          // stable : des projets enregistrés l'utilisent
  nom: string;
  famille: string;     // décide mesures et prix
  forme3D: string;     // volume 3D et nom des images du décor
  photo?: string;      // sans photo : absent de la galerie
  description: string;
}
export interface Nuance { id: string; nom: string; couleur: string }
```

- Ajouter un modèle = ajouter une fiche. Une forme très différente demande un nouveau volume 3D.
- Marquer PROVISOIRE noms, dimensions et couleurs non confirmés par le client.

## 2. État partagé

- `modele`, `matiere` et `nuance` vivent dans un seul contexte. Chaque vue lit et écrit ce contexte, jamais une copie locale.
- Le choix doit suivre dans **toutes** les vues, dans les deux sens, jusqu'au devis envoyé.
- Piège vécu : un décor fait d'images fixes d'un seul modèle. La matière suivait, pas le modèle, et la couleur se perdait dans le devis.
- Test obligatoire : changer modèle, matière et couleur dans chaque onglet, vérifier les autres, puis lire le message de devis.

## 3. Réalisme en direct (Three.js)

Ordre, du plus au moins visible :
1. **Lumière** : scène de reflets maison (panneaux lumineux aux places des vraies lampes) passée dans `PMREMGenerator`, une ou deux sources avec ombres, appoint très faible.
2. **Silhouette** : épaisseurs, arrondis, coutures, capitons, d'après les photos. Pas de boîtes à angles vifs.
3. **Contact au sol** : ombre de contact redessinée selon l'emprise de chaque modèle.
4. **Matières** : `MeshPhysicalMaterial`, relief à la bonne échelle, `sheen` pour les tissus, `clearcoat` pour laque et sol brillant.
5. **Décor** : sol, murs, enseigne, quelques objets vrais du lieu.

Réglages de base :
- sortie `SRGBColorSpace`, tone mapping ACES ou AgX, anisotropie jusqu'à 8 ;
- `setPixelRatio(Math.min(devicePixelRatio, mobile ? 1.5 : 2))` ;
- décor fixe : `shadowMap.autoUpdate = false`, puis `needsUpdate = true` seulement quand le modèle change ;
- **rendu à la demande** : une image quand quelque chose bouge, pas de boucle permanente ;
- ombres 1024 sur mobile, 2048 sur ordinateur ; maillage plus grossier sur mobile ;
- `OrbitControls` bornés (distance, angles) pour ne traverser ni mur ni objet, sans déplacement latéral ;
- champ de vision élargi en portrait pour garder le produit entier ;
- gérer `webglcontextlost` et tout libérer (`dispose`) au démontage ;
- repli sans ombres ni animation si WebGL est logiciel.

## 4. Décor témoin photoréaliste

Avec Blender et son moteur Cycles, même sans carte graphique. Vérifier d'abord que Blender est disponible. Sinon, le dire à l'utilisateur, lui laisser le choix de l'ajouter lui-même, et rester sur le studio en direct (partie 3) en attendant.

1. Exporter chaque volume depuis le code Three.js en `.obj`, **un fichier par matière**, avec coordonnées de texture et matrices appliquées (instances comprises).
2. Monter une pièce unique : même caméra, même lumière pour tous les modèles.
3. Rendre le revêtement en **gris neutre `#898989`** (0,25 en linéaire), une image par matière, plus un **masque** noir et blanc du revêtement.
4. Réglages éprouvés : 1440 × 900, 32 échantillons, OpenImageDenoise, échantillonnage adaptatif 0,04, 6 rebonds, vue AgX « Medium High Contrast ». Masque : vue Raw, émission blanche ou noire, sans débruitage.
5. Tester d'abord **une** image en petit, corriger lumière et échelle, puis lancer la série. Sept modèles à cinq images ont pris plus de 30 minutes sur CPU.
6. Encoder en WebP : qualité 84 pour les photos, 60 pour les masques. Nommer chaque image par sa forme 3D puis sa matière, et chaque masque par sa forme 3D puis « masque ».

Intérêt : matières × modèles images à calculer, au lieu de matières × modèles × couleurs. Une nouvelle couleur ne demande aucun calcul.

### Teinter dans le navigateur

Multiplier la couleur directement donne un aspect peint. Il faut défaire la courbe AgX, teinter en lumière linéaire, puis la refaire. `COURBE` a été mesurée pour AgX « Medium High Contrast », **exposition 0,1** : autre réglage, la remesurer en rendant une rampe de gris de 2^-11 à 2^5 par pas de 0,25.

```ts
const COURBE=[0,0,0,.0001,.0003,.0006,.001,.0016,.0025,.0036,.0052,.0072,.0099,.0134,.0177,.0234,.0307,.0398,.0505,.0625,.0753,.0894,.1053,.1224,.1413,.1628,.186,.2117,.2408,.2722,.3065,.3451,.3859,.4294,.4748,.5197,.5634,.604,.6426,.6791,.7121,.7432,.7724,.7984,.823,.846,.8664,.8856,.9037,.9198,.935,.9494,.9622,.9743,.9857,.9957,1,1,1,1,1,1,1,1,1];
type M3=number[][];const GRIS=.25,BAS=-11,PAS=.25;
const fois=(m:M3,v:number[])=>m.map(l=>l[0]*v[0]+l[1]*v[1]+l[2]*v[2]);
const VERS_2020=[[.6274,.3293,.0433],[.0691,.9195,.0113],[.0164,.088,.8956]];
const DEPUIS_2020=[[1.6605,-.5876,-.0728],[-.1246,1.1329,-.0083],[-.0182,-.1006,1.1187]];
const ENTREE=[[.85663,.09512,.04825],[.13732,.76124,.10144],[.1119,.0768,.8113]];
const SORTIE=[[1.1271,-.11061,-.01649],[-.14133,1.15782,-.01649],[-.14133,-.11061,1.25194]];
const developper=(l:number)=>{const x=Math.min(63.999,Math.max(0,(Math.log2(Math.max(l,1e-9))-BAS)/PAS)),i=Math.floor(x);return COURBE[i]+(COURBE[i+1]-COURBE[i])*(x-i)};
const relever=(g:number)=>{let i=0;while(i<63&&COURBE[i+1]<g)i++;return 2**(BAS+PAS*(i+Math.min(1,Math.max(0,(g-COURBE[i])/Math.max(1e-6,COURBE[i+1]-COURBE[i])))))};

/** Niveau de gris de l'image (0-255) vers couleur affichée. reflet : 0.012 tissu, 0.016 cuir. */
export function tableDeTeinte(hex:string,reflet=.012){
  const lin=[1,3,5].map(i=>parseInt(hex.slice(i,i+2),16)/255).map(v=>v<=.04045?v/12.92:((v+.055)/1.055)**2.4);
  const k=.5+.45*(lin[0]*.21+lin[1]*.72+lin[2]*.07); // retient les teintes soutenues
  const fil=lin.map(c=>(c*k+reflet)/GRIS),table=new Float32Array(768);
  for(let g=0;g<256;g++){const l=relever(g/255);
    const c=fois(ENTREE,fois(VERS_2020,fil.map(f=>f*l))).map(v=>developper(v)**2.2);
    fois(DEPUIS_2020,fois(SORTIE,c)).forEach((v,i)=>{table[g*3+i]=Math.min(1,Math.max(0,v))**(1/2.2)*255});}
  return table;
}
/** photo, masque : ImageData.data de même taille. */
export function teindre(photo:Uint8ClampedArray,masque:Uint8ClampedArray,table:Float32Array){
  const d=new Uint8ClampedArray(photo);
  for(let i=0;i<d.length;i+=4){const m=masque[i]/255;if(m<.01)continue;
    const gris=photo[i]*.3+photo[i+1]*.59+photo[i+2]*.11,g=Math.min(254,Math.floor(gris)),f=gris-g;
    for(let c=0;c<3;c++){const t=table[g*3+c]*(1-f)+table[g*3+3+c]*f;d[i+c]=photo[i+c]*(1-m)+t*photo[i+c]/Math.max(1,gris)*m;}}
  return d;
}
```

- Garder peu d'images décodées en mémoire (4 environ) : un téléphone en manque vite.
- Précharger les autres matières du modèle choisi.
- Ignorer un calcul dépassé si le visiteur a déjà changé de choix.

## 5. Matières crédibles

- Travailler à l'échelle réelle : grain, fil et boucle visibles seulement de près.
- Bouclette : relief Voronoï déformé, creux plus sombres. Lin : trame croisée et fils irréguliers. Velours : reflet rasant (`sheen`) et variations douces ; c'est le plus difficile de près. Cuir : grain fin, plis larges, brillance variable.
- Comparer côte à côte avec une photo réelle. Vérifier les dérives de teinte : un cuir cognac peut virer au rose.

## 6. Contrôle final

- [ ] ordinateur et mobile, thèmes clair et sombre, console propre
- [ ] tous les modèles × matières, quelques couleurs claires, sombres et vives
- [ ] synchronisation dans les deux sens, jusqu'au devis
- [ ] poids total des images mesuré, chargées à la demande
- [ ] fluidité sur vrai téléphone, sinon le dire
- [ ] images de synthèse jamais présentées comme des réalisations du client
- [ ] fichiers sources et modèles rangés avec le projet pour refaire une image