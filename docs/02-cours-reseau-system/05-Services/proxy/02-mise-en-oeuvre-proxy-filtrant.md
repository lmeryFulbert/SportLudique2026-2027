# Mettre en œuvre un proxy filtrant

## Mission et critères de réussite

La direction de SportLudique souhaite sécuriser les accès à Internet
de ses utilisateurs en mettant en place une solution de filtrage web.

Vous devez installer, configurer et tester une solution permettant :

- De contrôler les accès aux sites Internet.
- D'appliquer des règles de filtrage en fonction des utilisateurs.
- De journaliser les accès autorisés et refusés.
- D'empêcher le contournement du proxy.

Trois niveaux de réalisation sont proposés, selon la solution
technique retenue.

| Niveau | Solution technique | Objectif |
|---|---|---|
| Socle | Stormshield SN210 | Exploiter les fonctionnalités de filtrage web du pare-feu. |
| Avancé | Artica Proxy | Déployer une solution de filtrage indépendante du pare-feu, administrable depuis une interface web. |
| Expert | Debian 13 et Squid | Installer et configurer manuellement un proxy filtrant avec authentification auprès de l'annuaire. |

Quelle que soit la solution retenue, les objectifs de filtrage
et de journalisation restent identiques.

Vous devrez être capables de démontrer le bon fonctionnement
de votre solution et de justifier vos choix techniques.

## Socle — Stormshield Network Security

Les pare-feu Stormshield disposent de fonctionnalités de filtrage
applicatif intégrées à leur moteur IPS (Intrusion Prevention System).

Ces fonctionnalités permettent notamment de contrôler les accès
aux sites Internet, de filtrer les URL par catégorie et de journaliser
les connexions.

Pour la mise en œuvre, vous disposez de la documentation technique
Stormshield, notamment de la [Fiche 08 - Filtrage applicatif](../../../04-stormshield/fiches/fiche08_filtrage_applicatifSNS.md).

## Avancé — Artica Proxy sur une VM indépendante

Artica Proxy est une solution française de filtrage des accès
à Internet, administrable depuis une interface web.

Historiquement, Artica s'appuie sur deux logiciels libres :

- **Squid** : serveur proxy permettant de contrôler les accès web,
  de gérer l'authentification et de journaliser les connexions.
- **SquidGuard** : logiciel complémentaire à Squid permettant
  de filtrer les accès à partir de listes de domaines et d'URL
  classés par catégorie.

Artica facilite l'installation, la configuration et l'administration
de ces services grâce à une interface graphique.

La solution sera déployée sur une machine virtuelle indépendante
du pare-feu.

Site officiel : [Artica Proxy](https://www.articaproxy.com/)

## Expert — Debian 13, sans console web

Vous devez construire votre propre solution de proxy filtrant
à partir de logiciels libres installés sur un serveur Debian 13.

Plusieurs logiciels peuvent être étudiés :

- **Squid** : serveur proxy permettant le contrôle des accès web,
  l'authentification et la journalisation des connexions.
- **SquidGuard** : solution historique de filtrage des domaines
  et des URL, complémentaire à Squid.
- **ufdbGuard** : alternative à SquidGuard pour le filtrage
  des sites Internet par catégorie.
- **E2Guardian** : successeur de DansGuardian, permettant
  le filtrage des URL mais également l'analyse du contenu
  des pages web.

Vous pourrez exploiter les listes de filtrage mises à disposition
par l'Université Toulouse Capitole.

La solution devra permettre l'authentification des utilisateurs
auprès de l'annuaire Active Directory de SportLudique.

Il vous appartient d'étudier ces différentes solutions,
de vérifier leur compatibilité avec Debian 13 et de retenir
la combinaison de logiciels répondant aux besoins de l'entreprise.

!!! warning "À destination des étudiants du niveau Expert"

    Si je connais et ai déjà utilisé Squid et SquidGuard,
    je n'ai personnellement jamais mis en œuvre E2Guardian.

    Le choix de cette solution nécessitera donc un véritable
    travail de recherche, d'expérimentation et de validation
    de votre part.

    C'est aussi cela, le métier d'administrateur systèmes
    et réseaux : savoir découvrir, évaluer et mettre en œuvre
    des solutions que l'on ne maîtrise pas encore.

    Vous pourrez ainsi me faire découvrir cette solution
    lors de votre restitution !

### Ressources

- [Squid](https://www.squid-cache.org/)
- [E2Guardian](https://github.com/e2guardian/e2guardian)
- [ufdbGuard](https://www.urlfilterdb.com/)
- [Listes de filtrage de Toulouse](https://dsi.ut-capitole.fr/blacklists/)  ou [ici](https://github.com/olbat/ut1-blacklists?utm_source=chatgpt.com)


