# Blockchain : Ethereum

## Plan

1. Introduction
2. Adresses et comptes
3. Smart contracts
4. Messages et transactions
5. Blocs
6. Protocole de consensus et minage (Ethereum 1.0)
7. Applications décentralisées et outils
8. Hacks connus
9. Changements
10. Ethereum 2.0 : Proof of Stake

---

## 1. Introduction

> **Ethereum** est une plateforme de blockchain programmable. Sa cryptomonnaie est l'**ether** (ETH).

- **Novembre 2013** : Vitalik Buterin rédige le livre blanc.
- **25 janvier 2014** : annonce publique à la North American Bitcoin Conference, à Miami.
- **30 juillet 2015** : lancement du réseau principal.
- **15 septembre 2022** : passage du *Proof of Work* au *Proof of Stake* avec **The Merge**.

![Présentation d'Ethereum](./images/image.png)

### Objectif principal

Ethereum reprend les idées de Bitcoin pour faire plus que du transfert de monnaie. C'est une blockchain avec :

- des langages de programmation pour les contrats (ex. : *Solidity*) ;
- des contrats intelligents (*smart contracts*) ;
- un environnement d'exécution, l'*Ethereum Virtual Machine* (EVM) ;
- des comptes (*accounts*) ;
- la possibilité de créer des applications décentralisées (*DApps*).

### Les différentes versions d'Ethereum

![Les différentes versions d'Ethereum](./images/image-1.png)

- **Phase 1 (Frontier), 2015** : introduction des smart contracts, des transactions et du minage.
- **Phase 2 (Homestead), 2016** : première version stable, essor des applications décentralisées.
- **Phase 3 (Metropolis), 2017-2019** : amélioration de la sécurité et de la protection de la vie privée, en deux étapes : Byzantium (octobre 2017) et Constantinople (février 2019).
- **Phase 4 (Serenity), 2020-2022** : migration de la preuve de travail vers la preuve d'enjeu. Une partie des mineurs a refusé ce passage et a créé un fork qui continue en PoW : **EthereumPoW** (ETHW).

> À ne pas confondre avec **Ethereum Classic** (ETC), issu du fork de 2016 qui a suivi le hack de The DAO.

### Types de réseaux Ethereum

- **Mainnet** : le réseau principal, public.
- **Testnets** : les réseaux de test publics (Sepolia, Hoodi).
- **Réseaux privés** : réseaux dont l'accès est restreint.

### Unités

![Tableau des unités d'Ethereum](./images/image-2.png)

À retenir : 1 ETH = $10^9$ gwei = $10^{18}$ wei. Les prix du gaz s'expriment généralement en gwei.

### Les papiers officiels

- **White Paper** (Vitalik Buterin) : présente l'idée et le fonctionnement général d'Ethereum.
- **Yellow Paper** (Gavin Wood) : spécification technique et formelle du protocole.
- **Beige Paper** (Micah Dameron) : réécriture plus accessible du Yellow Paper.

---

## 2. Adresses et comptes

> **Définition** : un compte est une entité identifiée par une adresse, possédant un état (dont le solde en ETH) et pouvant participer aux interactions du réseau.

Il existe deux types de comptes :

- **Externally Owned Account (EOA)** : contrôlé par une clé privée.
- **Contract Account (CA)** : associé à un contrat et contrôlé par son code.

### Différences entre EOA et CA

| | EOA | CA |
|---|---|---|
| Création | Gratuite | Payante (gaz consommé au déploiement) |
| Contrôle | Clé privée | Code du contrat |
| Initier une transaction | Oui | Non : il réagit à un appel reçu, en envoyant des **messages** (appels internes) |
| Code | Aucun, sauf délégation (EIP-7702, depuis 2025) | Oui |

- Une transaction entre deux EOA sert essentiellement à transférer des ethers.
- Une transaction d'un EOA vers un CA déclenche l'exécution de son code, qui peut réaliser de nombreuses actions : transfert de jetons, création d'un nouveau contrat, etc.

> **Remarque** : il y a plus de 71 millions de comptes actifs dans Ethereum *(chiffre à dater et à sourcer)*.

### Caractéristiques d'un compte

- Une **adresse** unique de 20 octets.
- Un **état** (*state*) défini par quatre valeurs :
  - **Nonce** : pour un EOA, nombre de transactions envoyées ; pour un CA, compteur lié aux contrats qu'il a créés. Il garantit que chaque transaction n'est traitée qu'une seule fois.
  - **Balance** : solde du compte, en wei.
  - **StorageRoot** : racine de l'arbre de Merkle-Patricia qui contient le stockage du compte (vide pour un EOA ordinaire).
  - **CodeHash** : haché du code du compte (haché de la chaîne vide pour un EOA ordinaire).

### Fonction de hachage

Ethereum utilise la fonction de hachage **Keccak-256**. Keccak-256 et SHA3-256 sont proches, mais leur *padding* diffère : elles donnent donc des empreintes différentes pour la même entrée.

![Fonction de hachage Keccak-256](./images/image-3.png)

### Paire de clés

La paire de clés (publique $pk$, privée $sk$) est générée comme dans Bitcoin, avec ECDSA sur la courbe secp256k1 : $sk$ est un entier aléatoire et $pk = sk \cdot G$.

### Adresse d'un EOA

L'adresse d'un EOA est dérivée de sa clé publique $pk$ :

1. Appliquer Keccak-256 à la clé publique non compressée (64 octets, sans le préfixe `0x04`).
2. Prendre les **20 derniers octets** de l'empreinte obtenue.

### Adresse d'un CA

Elle est calculée au déploiement, de l'une des deux manières suivantes (on garde les 20 derniers octets du haché) :

- **CREATE** (cas classique) : à partir de l'adresse du créateur et de son nonce.

  $$ \text{Keccak256}(\text{RLP}(\text{créateur}, \text{nonce})) $$

- **CREATE2** : à partir de l'adresse du créateur, d'un sel et du code d'initialisation. L'adresse est alors prévisible sans dépendre du nonce.

  $$ \text{Keccak256}(\texttt{0xff} \,\|\, \text{créateur} \,\|\, \text{sel} \,\|\, \text{Keccak256}(\text{init\_code})) $$

---

## 3. Smart contracts

> Un **smart contract** est un programme stocké sur la blockchain et exécuté par l'EVM lorsqu'on l'appelle.

Les smart contracts sont écrits dans un langage **Turing-complet** et servent à construire des applications décentralisées (DApps). Il y a plus de 50 millions de smart contracts dans Ethereum *(chiffre à dater et à sourcer)*.

### Langages

Le langage le plus célèbre est **Solidity**, un langage de haut niveau à typage statique, à la syntaxe proche de JavaScript. Il y a aussi **Vyper**, proche de Python.

![Langages de smart contracts](./images/image-4.png)

### EVM

L'EVM fonctionne un peu comme la JVM. Le contrat est écrit dans un langage de haut niveau, puis compilé. La compilation produit deux éléments :

- **Bytecode** : représentation de bas niveau du contrat, une séquence d'*opcodes*. C'est lui qui est déployé et exécuté par l'EVM.
- **ABI** (*Application Binary Interface*) : description, au format JSON, des fonctions et des événements du contrat. Elle n'est pas exécutée : les applications l'utilisent pour savoir comment appeler le contrat.

![Compilation et exécution dans l'EVM](./images/image-5.png)

![Bytecode et ABI](./images/image-6.png)

### Coût d'exécution : le gaz

Chaque opération a un coût, exprimé en **gaz** (*gas*). Quelques exemples (règles en vigueur après la mise à jour Fusaka, décembre 2025 ; le barème évolue avec les mises à jour) :

| Data (octet) | Opcode | Gas | Rôle |
|---|---|---|---|
| `0x00` | STOP | 0 | Arrêter l'exécution |
| `0x01` | ADD | 3 | Addition |
| `0x02` | MUL | 5 | Multiplication |
| `0x20` | KECCAK256 | 30 + 6 par mot de 32 octets * | Hachage |
| `0x51` | MLOAD | 3 * | Lire la mémoire |
| `0x52` | MSTORE | 3 * | Écrire en mémoire |
| `0x54` | SLOAD | 2 100 (1er accès), puis 100 | Lire le stockage |
| `0x55` | SSTORE | 22 100 (1er accès, de zéro à non nul) | Écrire dans le stockage |
| `0x56` | JUMP | 8 | Saut |
| `0x60` | PUSH1 | 3 | Empiler 1 octet |
| `0xf0` | CREATE | 32 000 + coût du code déployé | Créer un contrat |
| `0xf1` | CALL | 2 600 (1er accès), puis 100, hors surcoûts | Appeler un compte |

\* Plus le coût éventuel d'extension de la mémoire.

S'y ajoute un coût de base de **21 000 gaz** par transaction.

- C'est le compte qui **envoie la transaction** qui paie le gaz, et non le contrat. Si son solde est insuffisant, la transaction n'est pas acceptée.
- L'expéditeur fixe un budget maximal (*gas limit*). Si ce budget est épuisé, l'exécution s'arrête et ses effets sont annulés, mais le gaz consommé reste payé.
- Un smart contract ne peut donc pas tourner à l'infini.

### Immuabilité

Une fois déployé sur le réseau :

- le **code** d'un smart contract est immuable au niveau du protocole. Une mise à jour n'est possible que si elle a été prévue dès la conception, par exemple avec un *proxy* ;
- un contrat ne peut en général plus être supprimé : depuis 2024 (EIP-6780), `SELFDESTRUCT` n'efface un contrat que dans la transaction même de sa création ;
- son **état** peut évoluer à travers les fonctions prévues par le contrat ;
- son bytecode et son état sont **consultables par tous** : il ne faut jamais y stocker de secret en clair.

> **Conséquence** : si des vulnérabilités sont trouvées, il est difficile d'apporter des corrections.

---

## 4. Messages et transactions

- Une **transaction** est une instruction signée par un EOA et enregistrée dans un bloc.
- Un **message** est un appel interne émis par un contrat vers un autre compte pendant l'exécution d'une transaction. Il n'est pas signé et n'apparaît pas comme une transaction dans le bloc.

Une transaction est composée de :

- **Nonce** : numéro d'ordre de la transaction pour l'expéditeur ; il empêche le rejeu.
- **Frais** : prix que l'expéditeur accepte de payer par unité de gaz.
  - Avant EIP-1559 : `gasPrice`.
  - Depuis EIP-1559 (août 2021) : `maxFeePerGas` (prix total maximal) et `maxPriorityFeePerGas` (pourboire maximal).
- **Gas limit** : quantité maximale de gaz autorisée pour l'exécution de la transaction.
- **To** : adresse Ethereum de destination (vide pour la création d'un contrat).
- **Value** : quantité d'ether à envoyer à la destination, en wei.
- **Data** : données optionnelles : fonction appelée et arguments, ou code d'initialisation d'un nouveau contrat.
- **Signature** : valeurs $(v, r, s)$ de la signature ECDSA. Elles prouvent l'accord de l'expéditeur et permettent de retrouver son adresse, qui ne figure donc pas dans la transaction.

Depuis EIP-1559, les frais payés sont :

$$ \text{frais} = \text{gasUsed} \times (\text{baseFee} + \text{priorityFee}) $$

La `baseFee` est **brûlée** (détruite) ; seule la `priorityFee` revient au producteur du bloc.

---

## 5. Blocs

Comme dans Bitcoin, un bloc comporte un **en-tête** (*header*) et un **corps** (*body*).

**En-tête** (principaux champs)

| Champ | Rôle |
|---|---|
| Parent Hash | Haché de l'en-tête du bloc précédent |
| Ommers Hash | Haché de la liste des blocs ommers |
| Beneficiary | Adresse qui reçoit les récompenses et les frais |
| State Root | Racine de l'arbre de l'état global |
| Transactions Root | Racine de l'arbre des transactions |
| Receipts Root | Racine de l'arbre des reçus |
| Logs Bloom | Filtre de Bloom pour rechercher les événements |
| Difficulty | Difficulté du bloc (0 depuis The Merge) |
| Number | Numéro (hauteur) du bloc |
| Gas Limit / Gas Used | Gaz maximal du bloc / gaz consommé |
| Timestamp | Horodatage |
| Extra Data | Données libres (32 octets au maximum) |
| Mix Hash | Avec le nonce, prouve le travail effectué (remplacé par `prevRandao` depuis The Merge) |
| Nonce | Valeur de 8 octets de la preuve de travail (0 depuis The Merge) |
| Base Fee Per Gas | Frais de base par unité de gaz (depuis EIP-1559) |

**Corps**

- La liste des **transactions**.
- La liste des en-têtes de **blocs ommers** (vide depuis The Merge).
- La liste des **retraits** (*withdrawals*) des validateurs (depuis 2023).

![Structure d'un bloc](./images/image-7.png)

### Les blocs ommers (Ethereum 1.0)

Les blocs **ommers** (ou *uncles*) sont des blocs valides qui n'ont pas été retenus dans la chaîne principale, car un autre bloc a été miné presque en même temps. Un bloc ultérieur peut les référencer (2 au maximum, sur 6 générations). Ils servent à :

- **récompenser** les mineurs de ces blocs, fréquents parce que les blocs étaient rapides (environ 13 secondes) ;
- **sécuriser** le réseau, en valorisant ce travail et en réduisant l'avantage des grands pools.

![Blocs ommers](./images/image-8.png)

---

## 6. Protocole de consensus et minage (Ethereum 1.0)

### Proof of Work

Comme Bitcoin, Ethereum 1.0 utilisait la preuve de travail, avec l'algorithme **Ethash**, une version modifiée de Dagger-Hashimoto. Ethash demande beaucoup de mémoire : il est conçu pour résister aux ASIC, sans garantir une résistance absolue (des ASIC sont apparus en 2018).

> **Remarque** : le but était d'éviter le monopole du minage par les grandes entreprises et de donner plus de chances aux particuliers, grâce au minage sur GPU.

![Ethash](./images/image-9.png)

### Fork et algorithme GHOST

En cas de fork, l'algorithme **GHOST** (*Greedy Heaviest Observed SubTree*) choisit la chaîne valide. L'ensemble des blocs forme un arbre, et le **poids** d'un bloc est le travail total de son sous-arbre (lui-même et tous ses descendants) :

1. On part du bloc genesis.
2. Parmi les enfants du bloc courant, on choisit celui dont le sous-arbre est le plus lourd.
3. On recommence jusqu'à atteindre un bloc sans enfant.

La chaîne retenue n'est donc pas forcément la plus longue.

> En pratique, Ethereum 1.0 utilisait une version simplifiée : les clients suivaient la chaîne de plus grande **difficulté totale**, et les blocs ommers étaient récompensés.

![Algorithme GHOST](./images/image-10.png)

### Récompense du mineur

Le mineur d'un bloc valide reçoit la somme de trois récompenses :

- **Récompense de bloc** : 5 ETH au lancement, 3 ETH après Byzantium, puis 2 ETH après Constantinople et jusqu'à la fin du PoW.
- **Frais de transaction** : `gasPrice × gasUsed` avant EIP-1559 ; seulement les frais de priorité ensuite.
- **Récompense supplémentaire** : 1/32 de la récompense de bloc pour chaque bloc ommer inclus.

### Ethereum 1.0 vs Bitcoin

![Tableau comparatif entre Ethereum 1.0 et Bitcoin](./images/image-11.png)

---

## 7. Applications décentralisées et outils

> **Définition** : une **DApp** (*decentralized application*) est une application dont la logique principale s'exécute dans des smart contracts sur une blockchain, plutôt que sur un serveur contrôlé par une seule entité.

Une DApp est composée d'un :

- **Frontend** : interface web, qui communique avec la blockchain au moyen d'un wallet (ex. : MetaMask).
- **Backend** : un ou plusieurs smart contracts, éventuellement complétés par un stockage décentralisé.

### Exemples et cas d'usage

- **Finance décentralisée (DeFi)** : Uniswap (échange), Aave (prêt).
- **NFT** : OpenSea (place de marché).
- **Identité et noms** : ENS (*Ethereum Name Service*).
- **Gouvernance** : DAO (*Decentralized Autonomous Organizations*).

### Outils de développement

- **IDE et frameworks** : Remix, Hardhat, Foundry.
- **Outils de sécurité** : Slither, Mythril.
- **Stockage décentralisé** : IPFS, Swarm, Filecoin.

**Outils développés par Consensys**

- **MetaMask** : wallet.
- **Infura** : accès aux nœuds Ethereum par API.
- **Besu** et **Teku** : clients d'exécution et de consensus.
- **Truffle** et **Ganache** : framework et blockchain locale de test, abandonnés depuis fin 2023.

---

## 8. Hacks connus

| Date | Cible | Cause | Conséquence |
|---|---|---|---|
| Juin 2016 | The DAO | Réentrance | Environ 3,6 millions d'ETH détournés ; hard fork et séparation entre ETH et ETC |
| Juillet 2017 | Wallet multisig Parity | Fonction d'initialisation non protégée | Environ 150 000 ETH volés |
| Novembre 2017 | Wallet multisig Parity | Bibliothèque partagée détruite par un utilisateur | Environ 513 000 ETH bloqués |
| Mars 2022 | Pont Ronin | Clés de validateurs compromises | Environ 620 millions de dollars volés |
| Février 2025 | Bybit | Interface de signature du wallet compromise | Environ 1,5 milliard de dollars volés |

> **Réentrance** : le contrat envoie des fonds *avant* de mettre à jour son état. L'attaquant rappelle la fonction de retrait pendant l'envoi et retire plusieurs fois la même somme. Il faut donc mettre à jour l'état **avant** tout appel externe.

---

## 9. Changements

Principales mises à jour depuis 2021 :

| Date | Mise à jour | Changement principal |
|---|---|---|
| Août 2021 | London | EIP-1559 : frais de base brûlés |
| Septembre 2022 | The Merge | Passage au Proof of Stake |
| Avril 2023 | Shanghai / Capella | Retrait des ETH mis en jeu |
| Mars 2024 | Dencun | EIP-4844 : *blobs*, données moins chères pour les *rollups* |
| Mai 2025 | Pectra | EIP-7702 (délégation de code pour les EOA), jusqu'à 2 048 ETH par validateur |
| Décembre 2025 | Fusaka | PeerDAS : vérification des blobs par échantillonnage |

---

## 10. Ethereum 2.0 : Proof of Stake

> Le nom « Ethereum 2.0 » n'est plus utilisé officiellement depuis 2022. On parle de **couche d'exécution** (transactions, EVM) et de **couche de consensus** (Proof of Stake).

### Étapes de la transition

1. **1er décembre 2020** : lancement de la **Beacon Chain**, chaîne PoS parallèle au réseau principal.
2. **15 septembre 2022** : **The Merge**, fusion du réseau principal et de la Beacon Chain ; fin du minage.
3. **Avril 2023** : ouverture des retraits.

### Fonctionnement

- Les mineurs sont remplacés par des **validateurs**, qui déposent au moins **32 ETH** en garantie (*stake*).
- Le temps est divisé en **slots** de 12 secondes ; 32 slots forment une **époque** (*epoch*) de 6,4 minutes.
- À chaque slot, un validateur choisi pseudo-aléatoirement **propose** un bloc. Un comité de validateurs **atteste** de sa validité.
- Le choix de la chaîne suit **LMD-GHOST** : le poids d'un bloc vient des votes des validateurs, et non plus du travail.
- **Casper FFG** assure la **finalité** : un bloc est finalisé après environ 2 époques (près de 13 minutes) si au moins 2/3 de la mise totale l'ont approuvé.

### Récompenses et pénalités

- **Récompenses** : pour les propositions de blocs et les attestations correctes.
- **Pénalités** : pour les validateurs hors ligne.
- **Slashing** : perte d'une partie de la mise et exclusion en cas de comportement malveillant (ex. : proposer deux blocs pour le même slot).

### Proof of Work vs Proof of Stake

| | Proof of Work | Proof of Stake |
|---|---|---|
| Participants | Mineurs | Validateurs |
| Ressource engagée | Puissance de calcul | ETH mis en jeu |
| Temps par bloc | Environ 13 s (variable) | 12 s (slots fixes) |
| Finalité | Probabiliste | Explicite (environ 13 min) |
| Consommation d'énergie | Très élevée | Réduite d'environ 99,95 % |
