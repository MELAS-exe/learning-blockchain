# Bitcoin blockchain

---

## Introduction

> **Bitcoin** est un système monétaire électronique pair-à-pair, ouvert à tous (*permissionless*). Il est décentralisé, sans émetteur central. Il a été publié par Satoshi Nakamoto en 2008.

**Satoshi Nakamoto** est un pseudonyme : on ne sait pas s'il désigne un groupe ou un individu.

### Chronologie

- **Août 2008** : enregistrement du domaine bitcoin.org.
- **Octobre 2008** : publication du livre blanc de Bitcoin.
- **Janvier 2009** : création du premier bloc (bloc *genesis*) et lancement de la première version de Bitcoin.
- **Mai 2010** : Laszlo Hanyecz achète deux pizzas pour 10 000 BTC (première transaction commerciale connue contre un bien physique).
- **Décembre 2010** : dernier message public de Satoshi sur le forum ; il cesse ensuite de communiquer avec la communauté (derniers échanges privés en 2011).
- **Février 2011** : le BTC atteint approximativement la parité avec le dollar américain.

---

## Transactions

Bitcoin utilise le modèle **UTXO** (*Unspent Transaction Output*) : il n'y a pas de « soldes » de comptes, seulement des sorties de transactions non encore dépensées.

Une transaction de A vers B fonctionne comme suit :

1. A choisit parmi ses UTXO celles qu'il va dépenser : ce sont les **entrées** (*inputs*) de la transaction.
2. A crée les **sorties** (*outputs*) : une pour B (montant + adresse de B) et, si les entrées dépassent le montant à envoyer, une sortie de **monnaie rendue** vers lui-même.
3. A **signe** chaque entrée avec la clé privée correspondante, pour prouver qu'il a le droit de la dépenser.
4. A **diffuse** la transaction sur le réseau P2P. Les nœuds la vérifient : signatures valides, entrées non déjà dépensées, somme des entrées supérieure ou égale à la somme des sorties.
5. Un mineur l'inclut dans un bloc. La différence entre entrées et sorties constitue les **frais de transaction**, qui reviennent au mineur.

![Schéma d'une transaction](./images/image.png)

Il y a deux types de transactions :

- **Transaction ordinaire** : elle dépense des sorties existantes (UTXO) et en crée de nouvelles.
- **Transaction coinbase** : transaction particulière ajoutée à chaque bloc par le mineur. Son unique entrée est spéciale : elle ne dépense aucune UTXO. La transaction crée de nouveaux bitcoins (la subvention du bloc, 3,125 BTC depuis le halving d'avril 2024) et collecte les frais de transaction du bloc.

### Exemple : transaction entre Alice et Bob

![Schéma : transaction entre Alice et Bob](./images/image-8.png)

*(Chiffres illustratifs)* Alice possède une UTXO de 0,5 BTC et veut envoyer 0,2 BTC à Bob, avec 0,0001 BTC de frais :

- **Entrée** : l'UTXO de 0,5 BTC d'Alice, signée avec sa clé privée.
- **Sortie 1** : 0,2 BTC vers l'adresse de Bob.
- **Sortie 2** : 0,2999 BTC de monnaie rendue vers une adresse d'Alice.
- **Frais** : $0{,}5 - 0{,}2 - 0{,}2999 = 0{,}0001$ BTC, pour le mineur.

---

## Unités du bitcoin

| Unité | Valeur |
|---|---|
| 1 bitcoin (BTC) | 100 000 000 satoshis |
| 1 millibitcoin (mBTC) | 0,001 BTC |
| 1 microbitcoin (µBTC) | 0,000001 BTC |
| 1 satoshi (sat) | 0,00000001 BTC ($10^{-8}$ BTC) |

---

## Bloc

Un bloc comporte un **en-tête de 80 octets** et une **liste de transactions**.

- **En-tête** :

  | Champ | Taille |
  |---|---|
  | Version | 4 octets |
  | Hash du bloc précédent | 32 octets |
  | Racine de Merkle | 32 octets |
  | Horodatage | 4 octets |
  | Cible, encodée sous forme compacte (*nBits*) | 4 octets |
  | Nonce | 4 octets |

- **Corps** : compteur de transactions et liste des transactions, dont la coinbase (en première position).

La **hauteur** du bloc est une métadonnée déduite de sa position dans la chaîne : elle ne figure pas dans l'en-tête.

Avant SegWit (2017), la taille maximale d'un bloc Bitcoin était limitée à 1 Mo. Depuis l'activation de SegWit, la limite est exprimée en **poids** (*weight*) : 4 millions d'unités de poids par bloc. Les données de signature (*witness*) comptent pour moins que les autres, ce qui porte la taille réelle d'un bloc à environ 1,5 à 2 Mo en pratique.

---

## ECDSA

La signature historique de Bitcoin est **ECDSA** (*Elliptic Curve Digital Signature Algorithm*), un schéma de signature fondé sur les **courbes elliptiques**.

### Théorie

Bitcoin utilise la courbe **secp256k1**, d'équation :

$$ y^2 = x^3 + 7 \pmod{p}, \quad p = 2^{256} - 2^{32} - 977 $$

Paramètres publics : un point générateur $G$ et son ordre $n$ (le nombre de multiples distincts de $G$).

**Génération des clés**

- Clé privée : un entier aléatoire $d \in [1, n-1]$.
- Clé publique : le point $Q = d \cdot G$. Retrouver $d$ à partir de $Q$ est le problème du logarithme discret sur courbe elliptique, calculatoirement difficile.

**Signature** d'un message dont l'empreinte est $h$ :

1. Choisir un nombre aléatoire secret $k \in [1, n-1]$.
2. Calculer $R = k \cdot G$ et $r = x(R) \bmod n$.
3. Calculer $s = k^{-1}(h + r \cdot d) \bmod n$.
4. La signature est le couple $(r, s)$.

**Vérification** avec la clé publique $Q$ :

1. Calculer $w = s^{-1} \bmod n$, puis $u_1 = h \cdot w \bmod n$ et $u_2 = r \cdot w \bmod n$.
2. Calculer le point $P = u_1 \cdot G + u_2 \cdot Q$.
3. La signature est valide si $x(P) \bmod n = r$.

> **Attention** : le nombre $k$ ne doit jamais être réutilisé ni prévisible, sinon la clé privée peut être retrouvée. En pratique, on le dérive de façon déterministe (RFC 6979).

![Schéma ECDSA](./images/image-2.png)

Dans Bitcoin, les signatures ECDSA sont encodées au format DER.

### Clés privées

La clé privée est un **scalaire de 256 bits** : un entier aléatoire compris entre 1 et $n-1$.

### Clés publiques

La clé publique est un **point $(x, y)$ de la courbe**, obtenu par $Q = d \cdot G$. Comme $y$ se déduit de $x$ (au signe près), il suffit de stocker $x$ et un préfixe qui indique la **parité** de $y$.

Le préfixe identifie le format de la clé :

- **Non compressée** (65 octets) : préfixe `0x04`, suivi de $x$ (32 octets) et de $y$ (32 octets).
- **Compressée** (33 octets) : préfixe `0x02` si $y$ est pair, `0x03` si $y$ est impair, suivi de $x$ (32 octets).

![Schéma : clé privée et clé publique](./images/image-3.png)

---

## Signature de Schnorr (BIP-340) et Taproot

> Signature introduite avec **Taproot** en novembre 2021. Grâce à sa **linéarité**, elle permet d'agréger des clés et des signatures (ex. : MuSig2) et de faire une **vérification par lots** (*batch verification*).

Format des clés et des signatures :

- **Clé publique** au format *x-only* : 32 octets.
- **Signature** de 64 octets, constituée de deux composantes $(r, s)$ de 32 octets, sans encodage DER.

---

## Clés, adresses et wallets

### Adresses

> Une **adresse** est, en général, l'encodage d'un haché de la clé publique (ou d'un script), plus court que la clé elle-même et qui évite de la révéler avant la première dépense. Pour une adresse P2PKH ou P2WPKH, ce haché est $\text{RIPEMD-160}(\text{SHA-256}(Q))$. C'est la raison pour laquelle RIPEMD-160 est encore présent dans Bitcoin.
>
> **Exception** : une adresse Taproot (P2TR) encode directement une clé publique *x-only* modifiée (*tweaked*), et non un haché.

![Schéma : adresses (1/2)](./images/image-4.png)

![Schéma : adresses (2/2)](./images/image-5.png)

#### Types d'adresses

| Type d'adresse | Préfixe | Encodage | Script associé | Compatibilité |
|---|---|---|---|---|
| Legacy (P2PKH) | `1` | Base58Check | Pay-to-PubKey-Hash | Wallets anciens et modernes |
| P2SH | `3` | Base58Check | Pay-to-Script-Hash (multisig, SegWit v0 « enveloppé ») | Wallets anciens et modernes |
| Bech32 (P2WPKH) | `bc1q` | Bech32 | Pay-to-Witness-PubKey-Hash (SegWit v0 natif) | Wallets modernes |
| Bech32 (P2WSH) | `bc1q` | Bech32 | Pay-to-Witness-Script-Hash (SegWit v0 natif) | Wallets modernes |
| Bech32m (P2TR) | `bc1p` | Bech32m | Pay-to-Taproot (SegWit v1) | Wallets récents |

> **Remarque** : P2WPKH et P2WSH ont le même préfixe `bc1q`. On les distingue par leur longueur : 42 caractères pour P2WPKH, 62 pour P2WSH.

#### Adresses « vanity »

Certaines adresses, appelées **vanity addresses**, contiennent des motifs ou des mots spécifiques choisis par leur propriétaire. Elles sont difficiles à générer : il faut essayer un très grand nombre de clés privées jusqu'à obtenir une adresse qui correspond au motif (recherche par force brute), et chaque caractère supplémentaire multiplie le temps de recherche.

### Wallets

> Un **wallet** (portefeuille) est un outil qui gère les clés et qui construit et signe les transactions. Il ne stocke pas les bitcoins, qui restent sur la blockchain.

#### Types de wallets

- **Custodial** : un tiers contrôle les clés. **Non-custodial** : l'utilisateur les contrôle lui-même.
- **Hot wallet** : wallet connecté à Internet. **Cold wallet** : wallet hors ligne.

**Exemples**

- Logiciels : Electrum (desktop, mobile), Sparrow (desktop), BlueWallet (mobile).
- Matériels : Ledger, Trezor.

#### Portefeuilles déterministes

Un wallet **déterministe** dérive toutes ses clés à partir d'une **seule graine** (*seed*). Une seule sauvegarde suffit pour restaurer toutes les clés, contrairement aux anciens wallets qui généraient des clés aléatoires indépendantes (il fallait sauvegarder chacune d'elles).

- **Wallet HD** (*Hierarchical Deterministic*, **BIP-32**) : les clés sont organisées en **arbre**.
  - À partir de la graine, on calcule (avec HMAC-SHA512) une **clé maître** et un *chain code*.
  - Chaque clé peut avoir des **clés enfants**. Une dérivation « *hardened* » (notée `'`) utilise la clé privée du parent ; une dérivation normale permet de dériver les clés publiques enfants à partir de la seule **clé publique étendue** (`xpub`), sans exposer de clé privée.
  - Avantages : une **nouvelle adresse pour chaque transaction** (meilleure vie privée) et la possibilité de créer un wallet en **lecture seule** (*watch-only*) avec la `xpub`.
- **Phrase mnémonique** (**BIP-39**) : une entropie aléatoire est encodée par 12 à 24 mots, faciles à noter et à recopier. 12 mots correspondent à 128 bits d'entropie (plus une somme de contrôle) et 24 mots à 256 bits. La phrase est ensuite transformée en graine de 512 bits par PBKDF2-HMAC-SHA512 (2048 itérations), avec une **passphrase** optionnelle.
- **Chemins de dérivation** (**BIP-44** et suivants) : ils indiquent où se trouve chaque clé dans l'arbre.

  $$ m \,/\, \text{purpose}' \,/\, \text{coin}' \,/\, \text{account}' \,/\, \text{change} \,/\, \text{index} $$

  | Type d'adresse | Chemin typique (Bitcoin) |
  |---|---|
  | P2PKH | `m/44'/0'/0'/0/0` |
  | P2SH-P2WPKH | `m/49'/0'/0'/0/0` |
  | P2WPKH | `m/84'/0'/0'/0/0` |
  | P2TR | `m/86'/0'/0'/0/0` |

> **À retenir** : la phrase mnémonique **est** le wallet. Quiconque la possède contrôle tous les fonds (sauf si une passphrase les protège), et si on la perd sans autre sauvegarde, on risque de perdre définitivement l'accès aux fonds.

---

## Protocole de consensus et minage

Bitcoin utilise un mécanisme de consensus fondé sur la **preuve de travail** (*Proof of Work*).

Pour trouver une preuve de travail, il faut trouver un en-tête de bloc dont la **double empreinte SHA-256**, interprétée comme un entier, vérifie :

$$ \text{SHA256}(\text{SHA256}(\text{BlockHeader})) \le \text{Target} $$

- La cible (*Target*) est encodée dans le champ `nBits` de chaque en-tête et doit respecter les règles de consensus.
- Plus la cible est **faible**, plus la preuve est **difficile** à trouver.
- Le nonce de 32 bits n'est qu'un paramètre de recherche parmi d'autres : les mineurs font aussi varier l'*extra-nonce* de la coinbase.

### Difficulté

La cible est **recalculée tous les 2016 blocs**, pour viser environ **10 minutes par bloc** (soit $2016 \times 10 \text{ min} = 2$ semaines par période). Le protocole limite l'ajustement d'une période à un **facteur 4**, vers le haut ou vers le bas.

**Notations** (pour la période $n$) :

- $T_n$ : la cible (*Target*) ; $D_n$ : la difficulté.
- $T_{\max}$ : la cible maximale, qui correspond à la difficulté 1 : $T_{\max} = (2^{16} - 1) \cdot 2^{208}$.
- $t_n$ : le temps **réel** écoulé (en secondes) pour miner les 2016 blocs de la période.

**Formules**

$$ D_n = \frac{T_{\max}}{T_n} $$

$$ T_{n+1} = T_n \cdot \frac{t_n}{2016 \times 600} \qquad\Longleftrightarrow\qquad D_{n+1} = D_n \cdot \frac{2016 \times 600}{t_n} $$

avec $t_n$ borné entre $\frac{2016 \times 600}{4}$ et $4 \times 2016 \times 600$ (limite du facteur 4). La cible ne peut jamais dépasser $T_{\max}$.

> **Exemple** : si les 2016 derniers blocs ont été minés en 1 semaine au lieu de 2 ($t_n = 604\,800$ s), la difficulté est multipliée par 2.

> **Attention** : $t_n$ n'est pas le temps *moyen* par bloc, mais le temps **total** de la période. De plus, Bitcoin le mesure entre le premier et le dernier bloc de la période (2015 intervalles), un petit décalage historique du protocole.

**Lien avec la puissance de calcul** : en moyenne, il faut environ $D \times 2^{32}$ essais de hachage pour trouver un bloc. Le taux de hachage du réseau (*hashrate*) est donc d'environ $\frac{D \times 2^{32}}{600}$ hachés par seconde.

### Algorithme 1 : minage

```text
Entrée : en-tête de bloc (sans le nonce), difficulté D
Sortie : nonce

target := Max_target / D
/* Max_target = (2^16 - 1) << 208, soit 0x00000000FFFF suivi de 52 zéros (en hexadécimal) */

pour nonce de 0 à 2^32 - 1 faire
    en_tete := métadonnées || nonce
    digest := SHA256(SHA256(en_tete))
    si digest <= target alors
        retourner nonce
    fin si
fin pour

/* aucun nonce ne convient : modifier l'en-tête et recommencer */
```

Pour un en-tête fixe, il n'existe que $2^{32}$ nonces possibles. Si aucun ne convient (`digest > target` pour tous), on recommence après avoir modifié l'en-tête. On peut changer :

- l'**horodatage** (dans les limites fixées par les règles de consensus) ;
- l'**extra-nonce** de la coinbase : cela change la transaction coinbase, donc la racine de Merkle ;
- l'**ensemble ou l'ordre des transactions** du bloc : cela change aussi la racine de Merkle ;
- les **bits de version** (*version rolling*, BIP-320).

> En pratique, un mineur moderne (environ 200 TH/s) épuise les $2^{32}$ essais (environ 4,3 milliards) en quelques dizaines de microsecondes : c'est pourquoi l'extra-nonce est indispensable.

### Processus de minage

Les transactions sont propagées de proche en proche entre les nœuds du réseau. Chaque mineur procède ensuite ainsi :

1. Il **sélectionne des transactions** valides dans le *mempool* (en général celles qui offrent le taux de frais le plus élevé) pour construire un **bloc candidat**.
2. Il crée la **transaction coinbase** (subvention du bloc + frais) vers sa propre adresse.
3. Il calcule la **racine de Merkle** et assemble l'**en-tête**.
4. Il fait varier le nonce (et le reste de l'en-tête, voir ci-dessus) jusqu'à trouver un haché inférieur ou égal à la cible.
5. Il **diffuse le bloc** sur le réseau. Les nœuds complets le vérifient indépendamment : un seul double SHA-256 pour la preuve de travail, puis la validité des transactions. Ils ne l'acceptent que si toutes les transactions sont valides et si leurs entrées n'ont pas déjà été dépensées.
6. Il reçoit la **récompense** (subvention + frais) si son bloc est retenu dans la chaîne. Les sorties de la coinbase ne sont dépensables qu'après **100 confirmations**.

Les mineurs construisent ensuite un nouveau bloc candidat sur la chaîne valide ayant le plus grand travail cumulé.

![Schéma : processus de minage](./images/image-6.png)

![Schéma : propagation et validation d'un bloc](./images/image-7.png)

### Protocole de Nakamoto

> En cas de branches concurrentes valides, les nœuds suivent celle qui représente le **plus grand travail cumulé** (et non simplement le plus grand nombre de blocs).

- C'est cette règle qui résout les **forks temporaires** : la branche abandonnée devient une branche « orpheline » (*stale*), et ses transactions retournent dans le mempool si elles ne figurent pas dans la branche retenue.
- Plus un bloc est profond dans la chaîne (plus il a de **confirmations**), moins il a de chances d'être remplacé : c'est la finalité **probabiliste**.

![Schéma : choix de la chaîne selon le protocole de Nakamoto](./images/image-9.png)

### Minage individuel et pools de minage

On distingue notamment le minage individuel (*solo mining*) et le minage en pool (*pool mining*).

- Le **minage individuel** produit des revenus très irréguliers, car la probabilité de trouver un bloc dépend de la part de hashrate détenue.
- Les **pools** regroupent le hashrate de plusieurs mineurs et répartissent les paiements selon les *shares* soumises et leur méthode de rémunération.
- Les pools **réduisent la variance** des revenus, mais une concentration excessive peut accroître le risque de **centralisation**.

### Rémunération du mineur

La rémunération brute associée à un bloc comprend deux composantes :

$$ R_{\text{brute}} = \text{block subsidy} + \text{frais} $$

- **Block subsidy** (subvention du bloc)
  - Nouveaux bitcoins émis selon les règles du protocole.
  - Réclamés dans la transaction coinbase, placée en première position du bloc.
- **Frais** (*transaction fees*)
  - Différence entre la somme des valeurs d'entrée et celle des sorties.
  - Ils dépendent de la demande d'espace dans les blocs et du marché des frais.

> **Remarque** : la subvention du bloc crée de nouveaux bitcoins : c'est **le seul moyen** d'en créer.
> Tous les **210 000 blocs** (environ tous les quatre ans), elle est **divisée par deux** : c'est le *halving*.

$$ \text{subsidy}(h) = \frac{50}{2^{\lfloor h / 210\,000 \rfloor}} \text{ BTC} $$

| Période | Block subsidy |
|---|---|
| Janvier 2009 – novembre 2012 | **50 BTC** |
| Novembre 2012 – juillet 2016 | **25 BTC** |
| Juillet 2016 – mai 2020 | **12,5 BTC** |
| Mai 2020 – avril 2024 | **6,25 BTC** |
| Depuis le bloc 840 000 (avril 2024), jusqu'au prochain halving attendu vers 2028 | **3,125 BTC** |

### Plafond de bitcoins

> **Exercice** : sachant que le protocole Bitcoin est tel qu'un bloc est créé toutes les 10 minutes, estimer :
>
> 1. le nombre de blocs en 2 semaines ;
> 2. le nombre de blocs par an ;
> 3. le nombre de blocs tous les quatre ans.

**Corrigé**

1. En 2 semaines : $6 \times 24 \times 14 = 2\,016$ blocs (c'est la période d'ajustement de la difficulté).
2. Par an : $6 \times 24 \times 365 = 52\,560$ blocs.
3. Tous les quatre ans : $4 \times 52\,560 = 210\,240 \approx 210\,000$ blocs (c'est l'intervalle entre deux halvings).

L'émission est **plafonnée à environ 21 millions de BTC**. Cela vient d'une série géométrique :

$$ \sum_{i=0}^{\infty} 210\,000 \times \frac{50}{2^i} = 210\,000 \times 100 = 21\,000\,000 $$

(en pratique un peu moins, à cause de l'arrondi au satoshi). Le dernier bitcoin sera miné vers **2140** ; ensuite, les mineurs ne seront rémunérés que par les **frais**.

### Sécurité et centralisation du minage

- **Fraude individuelle** : pour un individu qui travaille seul, il est très difficile de frauder. Les nœuds complets vérifient indépendamment chaque bloc et rejettent ceux qui sont invalides. Pour réécrire l'historique, il faudrait en plus contrôler la majorité de la puissance de calcul (attaque des 51 %).
- **Faiblesse actuelle** : le hashrate est concentré dans un petit nombre de grands pools de minage. Si une coalition de pools dépassait 50 % du hashrate, elle pourrait censurer des transactions ou réorganiser les derniers blocs (attaque des 51 %).
- **Atténuations** : les mineurs peuvent changer de pool à tout moment, et les pools ne contrôlent pas les règles de consensus, qui sont appliquées par les nœuds complets.

---

## Hard forks

Un **hard fork** est **non rétrocompatible** : une scission durable survient si des groupes maintiennent des règles différentes.

- **Bitcoin Cash** (août 2017, bloc 478 558) : désaccord sur la capacité des blocs.
- **Bitcoin Gold** (octobre 2017) : changement de l'algorithme de PoW (Equihash), pour favoriser le minage sur GPU.
- **Bitcoin Diamond** (novembre 2017, bloc 495 866) : nouvel algorithme de PoW (X13), blocs plus grands et émission multipliée par 10 (210 millions d'unités).
- **Bitcoin SV** (novembre 2018) : scission de Bitcoin Cash.

![Schéma : hard forks de Bitcoin](./images/image10.png)

---

## Avantages de Bitcoin

- **Décentralisation** : absence d'émetteur et d'autorité centrale.
- **Vérifiabilité** : les nœuds complets appliquent indépendamment les règles du protocole.
- **Transparence** : registre public et historique vérifiable.
- **Résistance à la censure** : transfert sans autorisation d'un intermédiaire central, sous réserve des contraintes du réseau.
- **Portabilité** : contrôle des fonds par des clés cryptographiques, si elles sont correctement protégées.
- **Pseudonymat** : les adresses ne révèlent pas directement l'identité, mais les transactions restent traçables.

---

## Inconvénients de Bitcoin

- **Énergie** : consommation importante liée au Proof of Work ; l'impact dépend du mix énergétique.
- **Gestion des clés** : perte, vol, phishing ou sauvegarde insuffisante peuvent entraîner une perte irréversible.
- **Confidentialité limitée** : registre public, analyse des transactions et ré-identification possibles.
- **Capacité on-chain** : limite de 4 millions d'unités de poids (WU) par bloc ; le débit varie selon le poids des transactions.
- **Scalabilité** : le Lightning Network (canaux de paiement) améliore le débit, mais ajoute des contraintes de liquidité et d'usage.
- **Volatilité et réglementation** : le prix du BTC et son cadre juridique varient selon les marchés et les juridictions.

---

## Bitcoin à l'ère post-quantique

### Le problème

Les signatures de Bitcoin (ECDSA et Schnorr) reposent sur la difficulté du **logarithme discret** sur courbe elliptique. L'**algorithme de Shor**, exécuté sur un ordinateur quantique suffisamment puissant, résout ce problème efficacement : il permettrait de retrouver une clé privée à partir d'une clé publique.

Les fonctions de hachage (SHA-256, RIPEMD-160) sont beaucoup moins touchées : l'algorithme de Grover n'apporte qu'une accélération quadratique, ce qui revient à diviser par deux leur niveau de sécurité en bits.

On distingue deux types d'attaques :

- **Exposition longue** (*long-exposure*) : la clé publique est déjà visible sur la blockchain (anciennes sorties, adresses réutilisées, Taproot), et l'attaquant a tout le temps de la casser.
- **Exposition courte** (*short-exposure*) : la clé publique n'est révélée que lors de la dépense ; l'attaquant doit casser la clé entre la diffusion de la transaction et sa confirmation.

**Le défi** : concevoir des algorithmes qui fonctionnent sur nos machines actuelles tout en résistant aux ordinateurs quantiques. Plusieurs solutions ont été proposées.

### 1. BIP-360

- **Principe** : BIP-360 propose un nouveau type de sortie Bitcoin, appelé **Pay-to-Merkle-Root (P2MR)**, inspiré de Taproot (P2TR).
- **Mécanisme** : P2MR supprime le chemin de dépense par clé (*key-path*) et conserve la dépense par script (*script-path*), fondée sur un arbre de Merkle. La sortie ne contient que la racine de Merkle.
- **Intérêt quantique** : la clé publique n'est pas directement exposée dans la sortie non dépensée, ce qui réduit le risque d'attaques à **longue exposition**.
- **Limite** : P2MR n'intègre pas de schéma de signature post-quantique. Il fournit une structure qui permet d'envisager leur intégration future dans les scripts.
- **Risque résiduel** : lors d'une dépense, les données nécessaires à la validation sont révélées. P2MR ne protège donc pas contre les attaques quantiques à **courte exposition**.
- **Statut** : brouillon (soft fork), pas encore activé.

### 2. BIP-361

- **Objectif** : proposer une stratégie de **migration** vers des sorties post-quantiques et organiser l'abandon progressif des signatures classiques ECDSA et Schnorr.
- **Phase A, migration** : 160 000 blocs (environ 3 ans) après l'activation du BIP, les transferts ne seraient autorisés que **vers** des sorties post-quantiques.
- **Phase B, restriction** : deux ans après la phase A, les conditions de validation des dépenses ECDSA/Schnorr seraient renforcées, afin d'exiger un **mécanisme de secours** (*rescue protocol*) résistant aux attaques quantiques.
- **Piste envisagée** : exploiter les propriétés de la dérivation HD (BIP-32). Le propriétaire légitime pourrait prouver qu'il connaît un secret que l'attaquant quantique ne peut pas retrouver (la clé parent d'une dérivation *hardened*, ou la graine BIP-39), par exemple avec une preuve à divulgation nulle de connaissance.
- **Limites** : BIP-361 dépend d'un autre BIP qui définirait la signature post-quantique, et il est débattu, car les fonds non migrés risqueraient d'être gelés.

### 3. SHRINCS et signatures fondées sur le hachage

- **Principe** : SHRINCS (*Shrunken SPHINCS*) est un schéma de signature post-quantique **fondé sur le hachage**. Il adapte aux contraintes de Bitcoin la famille SPHINCS+, standardisée par le NIST sous le nom **SLH-DSA** (FIPS 205).
- **Combinaison de deux modes de signature**, sous une seule clé publique de 32 octets :
  - **Stateful** : signatures à usage unique organisées dans un arbre **XMSS déséquilibré**, ce qui donne des signatures compactes. Le wallet doit mémoriser les clés déjà utilisées, car en réutiliser une est dangereux.
  - **Stateless** : variante de SLH-DSA sans état. Elle est plus volumineuse (environ 5,8 Ko) mais sert de **secours** si l'état est perdu (par exemple après une restauration depuis la graine).
- **Taille** : de l'ordre de 0,5 Ko pour les premières signatures stateful, contre 64 octets pour une signature Schnorr.
- **Statut au 18 décembre 2026** : projet **BIP 363** (PR #2407). Il ne définit que la cryptographie, pas les règles de consensus.

> **Mise à jour récente** : le 17 décembre 2026, Pieter Wuille a publié **Waystone**, une proposition révisée qui adapte BIP-360. Elle ajoute un type de sortie P2MR acceptant des signatures P-521, SHRINCS ou une combinaison des deux, et abandonne le mécanisme de restriction automatique (*tripwire*) après des critiques. Elle est à un stade très préliminaire.

### 4. DilithiumRK et wallets HD (proposition du professeur)

*Towards Post-Quantum Bitcoin Blockchain using Dilithium Signature*, Michel Seck et Adeline Roux-Langlois, IACR Communications in Cryptology, 2(3), 2025.

- **Dilithium** est un schéma de signature post-quantique fondé sur les **réseaux euclidiens** (*lattices*), standardisé par le NIST sous le nom ML-DSA (FIPS 204).
- Proposition de **DilithiumRK**, une variante de Dilithium à **clés rerandomisables**, qui permet de dériver des clés de sessions ou des clés enfants.
- Construction de **wallets déterministes post-quantiques**, en versions *stateless* et *stateful*.
- Objectifs étudiés : **infalsifiabilité**, **non-traçabilité** (*unlinkability*) des clés publiques dérivées et efficacité de la dérivation.
- Prototype expérimental en Python et comparaison des tailles et des performances selon les paramètres.
- **Contribution centrale** : retrouver une propriété essentielle des wallets HD (la dérivation de clés) dans un contexte de signatures post-quantiques. C'est important car la dérivation non *hardened* de BIP-32 est difficile à obtenir avec des signatures fondées sur le hachage.

### Comparaison

| Proposition | Nature | Idée principale | Limite |
|---|---|---|---|
| **BIP-360 (P2MR)** | Type de sortie | Supprime le *key-path* | Pas de signature post-quantique ; courte exposition non couverte |
| **BIP-361** | Stratégie de migration | Phases A et B, abandon d'ECDSA/Schnorr | Dépend d'un BIP de signature post-quantique ; risque de gel de fonds |
| **SHRINCS (BIP-363)** | Signature fondée sur le hachage | Mode stateful compact + mode stateless de secours | État à gérer ; signatures plus grandes que Schnorr |
| **DilithiumRK** | Signature fondée sur les réseaux euclidiens | Clés rerandomisables, wallets HD post-quantiques | Prototype de recherche ; clés et signatures volumineuses |