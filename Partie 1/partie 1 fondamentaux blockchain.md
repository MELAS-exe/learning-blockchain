# Partie 1 : Fondamentaux de la Blockchain
 
## 1. Rappels de cryptographie
 
### Propriétés de sécurité
 
- **Confidentialité** : rendre les données illisibles pour les personnes qui ne doivent pas y avoir accès.
- **Intégrité** : s'assurer que l'information n'a pas été modifiée, ou détecter qu'elle l'a été.
- **Authentification** : permet de garantir l'identité d'un individu.
- **Non-répudiation** : empêche une personne de nier avoir effectué une action ou envoyé une information.
- **Partage de secret** : technique qui répartit un secret entre plusieurs participants, de sorte qu'un nombre minimal d'entre eux (un seuil) soit nécessaire pour le reconstituer (ex. : schéma de Shamir).
- **Preuves à divulgation nulle de connaissance (Zero-Knowledge)** : permettent de prouver qu'on connaît une information ou qu'une affirmation est vraie, sans rien révéler d'autre que cette validité.
 
---
 
### Fonctions de hachage
 
Une **fonction de hachage** prend en entrée un message de taille quelconque et retourne une sortie (empreinte) de **taille fixe**.
 
Une fonction de hachage **cryptographique** présente les propriétés suivantes :
 
| Propriété | Définition |
|---|---|
| **Résistance à la préimage** | Étant donnée une empreinte $y$, il est calculatoirement difficile de trouver $x$ tel que $H(x) = y$. |
| **Résistance à la seconde préimage** | Étant donné un message $m$, il est calculatoirement difficile de trouver un message distinct $m' \neq m$ tel que $H(m) = H(m')$. |
| **Résistance aux collisions** | Il est calculatoirement difficile de trouver deux messages distincts $m$ et $m'$ tels que $H(m) = H(m')$. |
 
#### Exemples
 
- **Obsolètes** : MD4, MD5, SHA-1
- **Famille SHA-2** : SHA-256, SHA-384, SHA-512
- **Famille SHA-3 (SHAKE)** : SHAKE-128, SHAKE-256
- **RIPEMD-160** : reste présent dans certains systèmes existants, notamment Bitcoin.
 
> **Remarque** : dans le nom d'une fonction de hachage, le nombre (« 512 » dans SHA-512) représente en général la **taille de la sortie en bits**. Intuitivement, plus la sortie est grande, plus la fonction est sûre. Pour les fonctions SHAKE, ce nombre correspond plutôt au niveau de sécurité, car la longueur de sortie y est variable.
 
> **Une fonction de hachage ne peut pas être injective** : l'ensemble des entrées est infini alors que celui des sorties est fini, donc des collisions existent forcément (principe des tiroirs). La sécurité repose sur le fait qu'elles sont **difficiles à trouver**, pas sur leur absence.
 
#### Applications
 
- **Stockage des mots de passe**
  - La résistance à la préimage empêche une personne ayant accès à l'empreinte du mot de passe de retrouver le mot de passe en clair.
  - La résistance à la seconde préimage l'empêche de trouver un mot de passe différent ayant la même empreinte, et donc d'accéder à vos données.
  - En pratique, on utilise un hachage **lent et salé** (Argon2, bcrypt, scrypt), car un mot de passe faible peut être deviné par force brute même si la fonction est résistante.
- **Intégrité des données**
- **Dérivation de clés**
- **Signatures numériques**
- **Blockchain**
- **Preuves à divulgation nulle de connaissance**
 
---
 
### OpenSSL
 
> *OpenSSL est une boîte à outils cryptographique libre et open source qui met en œuvre les protocoles de sécurité réseau SSL (Secure Sockets Layer) et TLS (Transport Layer Security) afin de sécuriser les communications sur Internet.*
 
```bash
# Liste les fonctions de hachage disponibles
openssl dgst -list
 
# Hache le message DIC3 avec la fonction SHA3-256
echo -n "DIC3" | openssl dgst -sha3-256
```
 
---
 
### Arbre de Merkle
 
Un **arbre de Merkle** est un arbre d'empreintes qui résume un grand nombre de données en une seule empreinte, la **racine**.
 
1. En bas de l'arbre (les **feuilles**), on place les données (par exemple les transactions) et on hache chacune d'elles.
2. On regroupe les empreintes **deux à deux** et on hache chaque paire.
3. On répète l'opération niveau par niveau jusqu'à obtenir une seule empreinte : la **racine de Merkle**.
 
```
                 Racine
               /        \
          H(H1‖H2)    H(H3‖H4)
           /    \       /    \
         H1     H2    H3     H4
         |      |     |      |
        Tx1    Tx2   Tx3    Tx4
```
 
- Seule la **racine** est stockée dans l'en-tête du bloc.
- Pour prouver qu'une transaction appartient au bloc, il suffit de fournir le **chemin de Merkle** (les empreintes « sœurs » le long du chemin jusqu'à la racine) : le nombre d'empreintes à fournir est logarithmique par rapport au nombre de transactions.
- Si une transaction est modifiée, la racine change.
 
---
 
### Cryptographie symétrique
 
> *Le chiffrement symétrique consiste à utiliser une unique clé pour chiffrer et déchiffrer les données.*
 
**Exemples** : AES-GCM, ChaCha20-Poly1305, DES (obsolète)
 
---
 
### Cryptographie asymétrique
 
> *Le chiffrement asymétrique consiste à utiliser une paire de clés : une **clé publique** pour chiffrer les données et une **clé privée** pour les déchiffrer. Les deux clés sont mathématiquement liées, et il est calculatoirement difficile de déterminer l'une à partir de l'autre.*
 
**À retenir :** pour le **chiffrement**, on chiffre avec la clé publique et on déchiffre avec la clé privée. Pour la **signature**, c'est l'inverse : on signe avec la clé privée et on vérifie avec la clé publique.
 
---
 
### Schéma de signature
 
> Un schéma de signature permet à une personne de **signer** un message avec sa clé privée, et à n'importe qui de **vérifier** la signature avec la clé publique correspondante. Il est composé de trois algorithmes : génération des clés, signature, vérification.
 
#### Propriétés
 
- **Vérifiabilité publique** : toute personne disposant de la clé publique peut vérifier une signature.
- **Infalsifiabilité** (*unforgeability*) : sans la clé privée, produire une signature valide sur un nouveau message doit être calculatoirement difficile.
- **Liaison au message** : une signature valide pour $m$ ne doit pas être transférable à un message distinct $m'$ ; cette propriété découle de la sécurité du schéma et de son implémentation.
 
#### Exemples
 
DSA, ECDSA, EdDSA et Schnorr, ainsi que les signatures post-quantiques, qui deviennent le nouveau standard.
 
---
 
### Protocole Zero-Knowledge
 
> *Un protocole Zero-Knowledge permet à un **prouveur** de convaincre un **vérifieur** qu'une affirmation est vraie, sans rien révéler d'autre que sa validité.*
 
#### Propriétés
 
- **Complétude** : si l'affirmation est vraie, un prouveur honnête convainc le vérifieur.
- **Solidité** (*soundness*) : si l'affirmation est fausse, un prouveur malhonnête ne peut pas convaincre le vérifieur (sauf avec une probabilité négligeable).
- **Divulgation nulle** (*zero-knowledge*) : le vérifieur n'apprend rien d'autre que la validité de l'affirmation.
 
---
 
### Cryptographie post-quantique
 
> *C'est une cryptographie qui repose sur des algorithmes post-quantiques. Un algorithme post-quantique est un algorithme qui résiste aux attaques menées avec des ordinateurs quantiques, tout en étant capable de fonctionner sur les ordinateurs actuels.*
 
---
 
## 2. Blockchain : définition et concepts de base
 
### Problématique
 
1. **Comment se passer d'une autorité centrale ?**
   - La monnaie est supervisée par une banque centrale.
   - Les brevets sont gérés par un office des brevets.
   - Les élections sont organisées par une autorité.
2. **Comment empêcher les fraudes, les piratages et les falsifications ?**
3. **Comment instaurer la confiance au-delà de la sécurité ?**
4. **Comment créer une monnaie non contrôlée par une banque centrale ?**
5. **Comment mettre en place les garanties nécessaires aux transactions financières ?**
 
### Définition
 
> **Blockchain** : liste ordonnée de blocs de données, organisés en ordre chronologique, liés entre eux par des preuves cryptographiques et mise en œuvre via un réseau pair-à-pair (P2P). La première preuve de concept est **Bitcoin**.
 
---
 
### Transaction
 
> **Transaction** : une transaction représente une interaction entre deux utilisateurs d'une blockchain.
 
- **Authenticité et intégrité** : elle est signée avec la clé privée de l'émetteur, ce qui prouve son origine et garantit que les données n'ont pas été altérées.
- **Immuabilité et irréversibilité** : une fois intégrée dans un bloc scellé par hachage cryptographique et validé par le réseau, la transaction ne peut ni être modifiée ni effacée.
- **Traçabilité et transparence** : sur une blockchain publique, l'historique est horodaté et consultable par tous, ce qui permet de suivre le flux des valeurs ou des données.
- **Décentralisation et absence d'intermédiaire** : la transaction est diffusée en pair-à-pair (P2P) et validée collectivement par le réseau via un mécanisme de consensus (comme la preuve de travail ou la preuve d'enjeu), sans autorité centrale.
- **Prévention de la double dépense** : le réseau vérifie la disponibilité des fonds et empêche qu'un même actif soit dépensé deux fois.
- **Disponibilité continue** : le réseau fonctionne en continu (24 h/24 et 7 j/7), avec un délai de confirmation qui dépend du réseau et des frais de transaction (ou *gas*).
 
---
 
### Fork
 
> **Fork** : un fork désigne soit une divergence temporaire de la chaîne, soit une modification des règles du protocole.
 
- **Soft fork** : le changement est **rétrocompatible**. Les nouvelles règles *restreignent* les conditions de validité, donc les blocs créés par les nouveaux nœuds restent acceptés par les anciens.
- **Hard fork** : le changement est **non rétrocompatible**. Les anciens nœuds peuvent rejeter les blocs acceptés par les nouveaux, ce qui peut entraîner l'éclatement d'une blockchain en deux. *Exemple : Bitcoin et Bitcoin Cash, en août 2017, au bloc 478 558.*
 
---
 
### Cryptomonnaies et stablecoins
 
> Les cryptomonnaies sont des monnaies numériques reposant sur des mécanismes cryptographiques et utilisant généralement une blockchain pour enregistrer et sécuriser les transactions.
 
On distingue notamment deux grandes catégories :
 
1. **Cryptomonnaies à valeur fluctuante** : leur prix évolue en fonction de l'offre et de la demande (Bitcoin, Ether…).
2. **Stablecoins (cryptomonnaies à valeur stable)** : ils sont conçus pour maintenir une valeur relativement stable, généralement indexée sur une monnaie de référence, comme le dollar américain (USDT, USDC).
 
---
 
### Types de blockchain
 
La classification des blockchains repose sur **deux critères indépendants** :
 
1. **Accès en lecture (visibilité)**
   - **Publique** : les données du registre sont accessibles à tous.
   - **Privée** : l'accès au registre est réservé à des participants autorisés.
2. **Participation à la validation (droits)**
   - **Permissionless** : toute personne peut participer à la validation.
   - **Permissioned** : la validation est réservée à des validateurs autorisés.
 
Il y a donc **quatre configurations possibles** :
 
| | **Permissionless** | **Permissioned** |
|---|---|---|
| **Publique** | Bitcoin, Ethereum | Ripple (XRP Ledger), EOS, Sovrin, VeChain |
| **Privée** | TO Network (couche privée), Holochain (réseaux fermés) | Hyperledger Fabric, R3 Corda, Quorum, Multichain |
 
---
 
### Évolution des blockchains
 
![Évolution des blockchains](./images/image1.png)
 
---
 
### Attaques à prendre en considération
 
Plusieurs problèmes et attaques peuvent survenir au sein d'un réseau blockchain.
 
| Attaque | Description |
|---|---|
| **Double dépense** | Tentative de faire accepter deux dépenses incompatibles d'un même actif. |
| **Attaque Sybil** | Un adversaire contrôle plusieurs nœuds (fausses identités) sur un réseau, sans que les autres membres ne le sachent. |
| **Attaque des 51 %** | Un attaquant contrôle plus de 50 % de la puissance de calcul ou de validation. Il peut s'en servir pour réécrire les derniers blocs (double dépense) et censurer des transactions. |
| **Attaque DDoS** | Attaque par déni de service distribué : les nœuds ou le réseau sont saturés de requêtes afin de les rendre indisponibles. |
| **Attaque Eclipse** | L'attaquant isole un nœud en contrôlant toutes ses connexions, de sorte que la victime ne voit qu'une version falsifiée du réseau. |
 
#### Problème des généraux byzantins
 
Plusieurs généraux, chacun à la tête d'une armée, doivent décider ensemble d'attaquer ou de se retirer. Certains d'entre eux sont des traîtres et peuvent envoyer des messages contradictoires pour faire échouer l'opération coordonnée. L'objectif est que les généraux loyaux s'accordent sur un plan commun.
 
![Problème des généraux byzantins](./images/image2.png)
 
Pour être sécurisé, un réseau blockchain doit, entre autres :
 
- pouvoir **supporter les fautes byzantines** ;
- être capable d'**établir un consensus** sur des valeurs satisfaisantes pour les nœuds honnêtes, malgré la présence de nœuds potentiellement malicieux.
 
> **Remarque** : Lamport, Shostak et Pease ont formalisé ce problème en 1982. Avec des messages non signés, le consensus n'est possible que si moins d'un tiers des participants sont malveillants : pour tolérer $f$ nœuds byzantins, il faut au moins $n \geq 3f + 1$ nœuds au total.
 
---
 
### Protocoles de consensus
 
> Dans un système distribué, le consensus vise à faire converger les participants vers une décision commune malgré les défaillances et les délais de communication.
 
Il existe plusieurs protocoles de consensus, chacun avec ses avantages et ses inconvénients :
 
- Proof of Work (PoW)
- Proof of Stake (PoS)
- Delegated Proof of Stake (DPoS)
- Proof of Authority / Identity (PoA)
- Practical Byzantine Fault Tolerance (PBFT)
- Delegated Byzantine Fault Tolerance (dBFT)
- Ripple Consensus Algorithm, Paxos
 
#### Preuve de travail (Proof of Work)
 
- Un utilisateur (le **mineur**) publie le prochain bloc en étant le premier à résoudre un puzzle à forte intensité de calcul.
- La solution à ce puzzle est la preuve que l'utilisateur a effectué un travail.
- Le puzzle est conçu de manière à être **difficile à résoudre mais facile à vérifier** : le mineur cherche, par essais successifs, une valeur (le *nonce*) telle que le haché de l'en-tête du bloc soit inférieur à une cible fixée par la difficulté. Les autres nœuds vérifient le résultat avec un seul calcul de haché.
- La difficulté est ajustée régulièrement pour que le temps moyen entre deux blocs reste stable (environ 10 minutes sur Bitcoin).
 
**Exemple simple en Python** : trouver une entrée dont le hash SHA-256 commence par deux zéros.
 
```python
import hashlib
 
prefixe = "00"  # Nombre de zéros recherchés au début du hash
base_texte = ""
nonce = 0
 
while True:
    # Créer l'entrée en combinant le texte de base et le nonce
    entree = f"{base_texte}{nonce}"
 
    # Calculer le hash SHA-256 en hexadécimal
    hash_resultat = hashlib.sha256(entree.encode('utf-8')).hexdigest()
 
    # Vérifier si le hash commence par le préfixe recherché
    if hash_resultat.startswith(prefixe):
        print(f"Entrée trouvée : {entree}")
        print(f"Hash SHA-256   : {hash_resultat}")
        print(f"Tentatives     : {nonce + 1}")
        break
 
    nonce += 1
```
 
> **Mineur** : nœud participant à la création de nouveaux blocs dans les blockchains qui utilisent la preuve de travail comme protocole de consensus.
 
![Schéma : preuve de travail](./images/image3.png)
 
Les blockchains qui utilisent la preuve de travail sont **très lentes** et **très gourmandes en énergie**.
 
**Concurrence** : si deux mineurs trouvent un bloc valide en même temps, il se produit un **fork temporaire**. Il se résout lorsqu'une des deux branches devient plus longue (celle qui cumule le plus de travail) : les nœuds la retiennent et abandonnent l'autre.
 
![Schéma : fork temporaire](./images/image4.png)
 
---
 
#### Preuve d'enjeu (Proof of Stake)
 
Le modèle de preuve d'enjeu repose sur l'idée que plus un utilisateur a investi d'enjeu dans le système, plus il est probable qu'il souhaite que le système réussisse, et moins il est probable qu'il veuille le subvertir.
 
- L'enjeu est souvent un montant de cryptomonnaie que l'utilisateur a investi dans le système.
- Une fois mis en jeu, ce montant ne peut généralement plus être dépensé.
- La probabilité qu'un utilisateur publie un nouveau bloc est liée au rapport entre sa mise et le montant global de cryptomonnaies mis en jeu dans le réseau.
- Un validateur malhonnête risque de perdre une partie de sa mise (*slashing*).
 
Ce modèle est **très rapide** et consomme **peu d'énergie**.
 
---
 
#### Preuve d'autorité / d'identité (Proof of Authority)
 
Le modèle de consensus par preuve d'autorité repose sur la confiance partielle accordée aux nœuds de publication, grâce à leur lien connu avec des identités du monde réel.
 
- Les nœuds de publication doivent avoir leur identité prouvée et vérifiable au sein du réseau.
- Les validateurs sont peu nombreux et choisis à l'avance : leur réputation est en jeu, et un nœud malhonnête peut être identifié puis exclu.
- Ce modèle convient aux blockchains privées ou *permissioned* : il est rapide et peu coûteux en énergie, mais moins décentralisé.
 
---
 
#### Comparaison des protocoles de consensus (NIST)
 
Le NIST publie un document qui compare les avantages et les inconvénients des protocoles de consensus.
 
Pour choisir un protocole de consensus, il faut prendre en compte trois critères :
 
- la **décentralisation** ;
- la **sécurité** ;
- la **scalabilité**.
 
> **Finalité** : garantie qu'un bloc ou une transaction ne sera plus réorganisé selon les règles normales du protocole.
 
Il existe deux formes de finalité :
 
- **Probabiliste** : le risque de réorganisation diminue avec les confirmations.
- **Déterministe / protocolaire** : la révocation d'un bloc finalisé suppose une violation des hypothèses de sécurité ou une intervention exceptionnelle.
 
---
 
### Smart contracts
 
> Un **smart contract** est un programme autonome qui exécute automatiquement les conditions et les termes d'un contrat, sans nécessiter d'intervention humaine : du « code intelligent ».
 
- Ils trouvent un terrain propice sur la blockchain (popularisés par Ethereum).
- Leur champ d'application est immense : ils pourraient révolutionner le domaine juridique et l'organisation des métiers du droit (le non-respect des clauses est sanctionné par le smart contract lui-même, sans intervention du juge).
 
---
 
### Avantages de la blockchain
 
1. **Blockchain publique / permissionless**
   - Protocole de consensus décentralisé
   - Pas de contrôle d'accès
   - Pseudo-anonymat des participants
   - Pas besoin de faire confiance à une seule entité du réseau ni à un tiers
 
2. **Blockchain privée**
   - Gestion possible de la vie privée et de la confidentialité
   - Participants connus
   - Protocole de consensus simplifié
   - Coût d'une transaction faible
   - Temps de confirmation d'une transaction potentiellement faible
 
3. **Avantages communs à toutes les blockchains**
   - Intégrité et immuabilité des données enregistrées
   - Traçabilité et auditabilité des transactions
   - Résilience : pas de point unique de défaillance, car les données sont répliquées sur tous les nœuds
   - Automatisation possible grâce aux smart contracts
 
---
 
### Inconvénients de la blockchain
 
1. **Blockchain publique**
   - Consommation énergétique (surtout avec la preuve de travail)
   - Faible débit de transactions (de l'ordre de 7 transactions par seconde pour Bitcoin) et frais variables
   - Aucune confidentialité par défaut : les données sont visibles de tous
 
2. **Blockchain privée**
   - Moins décentralisée : il faut faire confiance aux validateurs autorisés
   - Risque de collusion entre les validateurs
   - Moins de transparence vis-à-vis de l'extérieur
 
3. **Inconvénients communs à toutes les blockchains**
   - Immuabilité : une erreur est difficile à corriger, et le droit à l'effacement (RGPD) est difficile à respecter
   - Perte de la clé privée : les fonds ou l'accès sont perdus définitivement
   - Bugs des smart contracts : un code erroné s'exécute quand même
   - Coût de stockage : chaque nœud conserve une copie de la chaîne
 
---
 
## 3. Cas d'usage de la blockchain
 
![Schéma : cas d'usage](./images/image5.png)
 
Avant d'utiliser une blockchain, il faut se poser les questions suivantes :
 
- Avez-vous besoin d'une base de données distribuée et cohérente ?
- Y a-t-il plus d'un contributeur dans la base de données ?
- Les données écrites sont-elles inchangeables et non supprimables une fois enregistrées ?
- Les données à enregistrer sont-elles dénuées d'informations sensibles ?
- Y a-t-il un problème de confiance entre les parties qui écrivent et les parties qui contrôlent la base de données ?
- Avez-vous besoin d'un système de journalisation qui ne permet aucune modification ni falsification, afin de réaliser des audits ?
 
Si la réponse à toutes ces questions est oui, le NIST estime que vous pourriez avoir besoin d'une blockchain.
 
> **En bref** : la blockchain est utile lorsque les protagonistes souhaitent contourner l'autorité centrale, ne se font pas confiance, ont besoin de fiabilité et veulent empêcher les falsifications des résultats des transactions, et lorsqu'ils ont besoin de traçabilité des transactions à des fins de vérification.
 