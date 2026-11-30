# Sécuriser les accès à Internet des utilisateurs

## 1. Le besoin de SportLudique

La direction de SportLudique souhaite sécuriser les accès à Internet de ses salariés afin de :

- Limiter l'accès aux sites dangereux ou inadaptés.
- Réduire les risques de téléchargement de fichiers malveillants.
- Adapter les droits d'accès aux besoins des différents services.
- Conserver des traces permettant d'analyser un incident de sécurité.

Par exemple, le service communication doit pouvoir accéder aux plateformes vidéo pour présenter les produits de l'entreprise, contrairement aux postes de l'atelier pour lesquels cet accès n'est pas nécessaire.

Le filtrage par adresse IP et par port réalisé par un pare-feu ne suffit pas toujours à répondre à ces besoins. SportLudique envisage donc la mise en place d'un **proxy filtrant**.

## 2. Le cadre légal

Une entreprise peut contrôler et limiter l'utilisation de sa connexion Internet. Elle doit cependant respecter les droits de ses salariés.

- Les salariés doivent être informés des dispositifs de contrôle avant leur mise en service (article L1222-4 du Code du travail).
- Les restrictions doivent être justifiées et proportionnées (article L1121-1).
- Le CSE doit être informé et consulté lorsque les dispositions légales applicables l'exigent.
- Les journaux contenant des données personnelles doivent être protégés conformément au RGPD.

Une **charte informatique** permet notamment de présenter les règles d'utilisation d'Internet et les modalités de contrôle.

!!! info "Durée de conservation des journaux"

    La CNIL recommande une durée maximale de six mois pour
    les journaux de contrôle de la navigation des salariés,
    et de six mois à un an pour les journaux de sécurité.

    Les fournisseurs d'accès à Internet sont soumis à des
    obligations spécifiques de conservation des données
    de connexion.

    Dans le cadre pédagogique de SportLudique, nous retiendrons
    une durée de conservation et d'archivage des journaux
    d'un an, en nous inspirant des pratiques des opérateurs.

    Dans une entreprise réelle, cette durée devra être adaptée
    à la nature des données collectées et à la réglementation.


## 3. Le fonctionnement d'un proxy

Un proxy direct (*forward proxy*) est un intermédiaire entre les utilisateurs et les serveurs web sur Internet. Il reçoit les demandes des navigateurs et décide de les transmettre ou de les refuser.

```mermaid
flowchart LR
    A[Poste utilisateur] --> P[Proxy filtrant]
    P --> F[Pare-feu]
    F --> I[Internet]
```

Un proxy peut assurer plusieurs fonctions : filtrage, authentification, journalisation et, lorsque cela est possible, mise en cache des ressources web.

On distingue deux modes de fonctionnement :

- **Proxy explicite** : le navigateur est configuré pour utiliser le proxy.
- **Proxy transparent** : certains flux sont redirigés vers le proxy par le réseau, sans configuration explicite du navigateur.

!!! note "Proxy ou reverse proxy ?"
    Le proxy direct contrôle les accès des utilisateurs vers Internet. Le reverse proxy, déjà étudié, reçoit les demandes des internautes à destination des serveurs web de l'entreprise.

## 4. Le filtrage et l'authentification

### Le filtrage des accès

Le proxy peut appliquer des règles selon différents critères :

- Le nom de domaine ou, lorsqu'elle est accessible, l'URL demandée.
- La catégorie du site : vidéo, jeux, réseaux sociaux, sites malveillants, etc.
- L'utilisateur ou son groupe.
- Les horaires de connexion.

Une liste noire (*blacklist*) contient des destinations interdites. Une liste blanche (*whitelist*) contient des destinations autorisées, par exemple pour un poste dédié à quelques applications.

L'Université Toulouse Capitole met à disposition des [listes de filtrage](https://dsi.ut-capitole.fr/blacklists/) organisées par catégories. L'administrateur choisit les catégories à bloquer et veille à leur mise à jour.

### L'authentification des utilisateurs

Le filtrage par adresse IP ne permet pas toujours d'identifier le salarié, notamment lorsque plusieurs personnes utilisent le même poste.

Le proxy peut s'appuyer sur l'annuaire Active Directory de l'entreprise pour identifier les utilisateurs et appliquer des règles selon leurs groupes. Selon la solution, cette intégration peut utiliser LDAP sécurisé ou Kerberos.

Exemple de politique de filtrage :

| Catégorie | Communication | Atelier |
|---|---|---|
| Sites professionnels | Autorisé | Autorisé |
| Plateformes vidéo | Autorisé | Interdit |
| Sites malveillants | Interdit | Interdit |

## 5. Le filtrage des connexions HTTPS

### Sans déchiffrement

Avec un proxy explicite, le navigateur demande l'ouverture d'un tunnel HTTPS à l'aide de la méthode HTTP `CONNECT`.

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant P as Proxy
    participant W as Site web
    N->>P: CONNECT site.fr:443
    P->>W: Connexion TCP
    P-->>N: Tunnel accepté
    N->>W: Échanges TLS à travers le tunnel
```

Le proxy connaît le nom du site demandé et peut autoriser ou refuser la connexion. En revanche, il ne peut pas lire le contenu des pages ni connaître le chemin exact de l'URL.

### Avec déchiffrement

Pour analyser le contenu HTTPS, certaines solutions proposent une inspection TLS. Le proxy établit alors deux connexions TLS distinctes.

```mermaid
flowchart LR
    N[Navigateur] <-->|TLS 1| P[Proxy avec inspection TLS]
    P <-->|TLS 2| W[Site web]
```

Le proxy déchiffre les données, les analyse puis les rechiffre. Il présente au navigateur un certificat signé par sa propre autorité de certification.

Les postes clients doivent donc faire confiance à cette autorité, comme dans les travaux précédents sur les certificats et la PKI.

!!! warning "Inspection HTTPS"
    Cette technique consomme des ressources et présente des risques pour la confidentialité. Elle doit être justifiée et limitée. Les sites sensibles, notamment bancaires ou médicaux, doivent être exclus de l'inspection. En TP, utiliser uniquement un site de test maîtrisé.

## 6. Intégrer le proxy dans l'infrastructure

Le proxy peut être intégré au pare-feu ou installé sur un serveur indépendant.

SportLudique privilégie un serveur indépendant afin de séparer les fonctions et de ne pas surcharger le pare-feu, notamment lors de l'inspection HTTPS.

```mermaid
flowchart LR
    U[Postes utilisateurs] --> P[Serveur proxy]
    P --> F[Pare-feu]
    F --> I[Internet]
    P --> A[Active Directory]
    P -.-> J[Serveur de journaux]
```

Pour mettre en place le service, il faut :

1. Installer et configurer le proxy.
2. Définir les règles de filtrage et d'authentification.
3. Configurer les postes clients, manuellement ou par GPO.
4. Configurer le pare-feu pour empêcher les accès web directs non autorisés, y compris en IPv6 si celui-ci est utilisé.
5. Vérifier les accès autorisés, les blocages et les journaux.

## 7. La journalisation et l'archivage

Le proxy peut enregistrer les événements liés aux accès Internet dans des fichiers de journaux (*logs*).

| Information | Exemple |
|---|---|
| Date et heure | 30/11/2026 10:15 |
| Utilisateur | alice |
| Adresse IP source | 192.168.10.25 |
| Domaine demandé | video.example.org |
| Décision | Refusé |
| Motif | Catégorie vidéo interdite |

Ces informations permettent de comprendre un blocage, de diagnostiquer un problème ou d'analyser un incident de sécurité.

Il faut distinguer :

- **Journalisation** : enregistrement des événements.
- **Rotation** : renouvellement des fichiers de journaux pour limiter leur taille.
- **Centralisation** : transfert des journaux vers un serveur dédié.
- **Archivage** : conservation sécurisée des journaux pendant une durée définie.

Les journaux doivent être accessibles uniquement aux personnes habilitées et supprimés à l'expiration de leur durée de conservation. La synchronisation des horloges par NTP facilite leur exploitation.

!!! question "Vers la prochaine mission"
    Si le disque du proxy tombe en panne, comment retrouver les traces d'un incident survenu la veille ?

    Cette problématique justifie la mise en place d'un serveur indépendant de centralisation et d'archivage des journaux.

## 8. Validation des connaissances

<quiz>
Quel est le rôle principal d'un proxy direct filtrant ?

- [x] Contrôler les accès web des utilisateurs
- [ ] Publier les applications internes
- [ ] Attribuer des adresses IP
</quiz>

<quiz>
Pourquoi intégrer le proxy à Active Directory ?

- [x] Appliquer des règles selon les utilisateurs et leurs groupes
- [ ] Remplacer le pare-feu
- [ ] Héberger les sites web publics
</quiz>

<quiz>
Sans inspection TLS, quelle information reste accessible au proxy explicite lors d'un CONNECT ?

- [x] Le nom du site demandé
- [ ] Le mot de passe saisi sur le site
- [ ] Le contenu de la page HTTPS
</quiz>

<quiz>
Combien de connexions TLS sont établies lors d'une inspection HTTPS ?

- [ ] Une
- [x] Deux
- [ ] Trois
</quiz>

<quiz>
Quel élément doit être distribué aux postes clients pour l'inspection TLS ?

- [x] Le certificat public de l'autorité de certification du proxy
- [ ] La clé privée de cette autorité
- [ ] Le mot de passe de l'administrateur
</quiz>

<quiz>
Quand les salariés doivent-ils être informés du dispositif de contrôle ?

- [x] Avant sa mise en service
- [ ] Après un incident
- [ ] Après six mois
</quiz>

<quiz>
Pourquoi configurer le pare-feu en complément du proxy ?

- [x] Empêcher le contournement du proxy par un accès direct non autorisé
- [ ] Générer les certificats des sites distants
- [ ] Remplacer Active Directory
</quiz>

<quiz>
Pourquoi centraliser les journaux sur un serveur indépendant ?

- [x] Pouvoir les exploiter même après une panne du proxy
- [ ] Accélérer la navigation
- [ ] Supprimer le besoin de filtrage
</quiz>
