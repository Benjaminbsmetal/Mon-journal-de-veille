<!-- Modèle d'une entrée du journal de veille : copiez ce bloc en haut de README.md à chaque veille. -->
# Mon journal de veille
## 30/10/2026 — Les mots de passes

- **Source** : [google](https://www.google.com)
 — La CNIL (en anglais si possible)
- **Ce que j'ai appris** : Authentification à double facteur ou certificat electronique,
 renouveler régulièrement le mot de passe, créer un mot de passe robuste ( long et complèxe ).
- **Pourquoi c'est utile pour un développeur web** : C'est utile pour protéger ses données, son travail, ...
- **Ce que je vais faire ou vérifier** : Faire des connections à double facteur lorsque possibe et changer régulièrement mes mots de passe...

- semaine 07 : veille toSorted :
Nom : Change Array by Copy
Auteurs : Ashley Claymore et Robin Ricard
Année : 2023
Version ECMAScript : ES2023

toSorted vient de Change Array by Copy, année de publication prévue 2023 (liste vérifiée le 10/11/2026), avec toReversed, toSpliced et with.

-semaine 8 : veille / l’antisèche de l’OWASP sur la prévention du XSS.

Règles applicables au projet : afficher toute donnée avec textContent (« safe sinks ») ; ne jamais mettre une donnée extérieure dans innerHTML ; valider les saisies.

- Semaine 9 :  Cookies et traceurs : que dit la loi ? 

Le cadre juridique applicable
L'article 5(3) de la directive 2002/58/CE modifiée en 2009 pose le principe : 

d'un consentement préalable de l'utilisateur avant le stockage d'informations sur son terminal ou l'accès à des informations déjà stockées sur celui-ci ;
sauf si ces actions sont strictement nécessaires à la fourniture d'un service de communication en ligne expressément demandé par l'utilisateur ou ont pour finalité exclusive de permettre ou faciliter une communication par voie électronique.
L’article 82 de la loi Informatique et Libertés transpose ces dispositions en droit français.

La CNIL rappelle que le consentement prévu par ces dispositions renvoie à la définition et aux conditions prévues aux articles 4(11) et 7 du RGPD. Il doit donc être libre, spécifique, éclairé, univoque et l’utilisateur doit être en mesure de le retirer, à tout moment, avec la même simplicité qu’il l’a accordé.

Afin de rappeler et d’expliciter le droit applicable au dépôt et à la lecture de traceurs dans le terminal de l’utilisateur, la CNIL a adopté le 17 septembre 2020 des lignes directrices, complétées par une recommandation visant notamment à proposer des exemples de modalités pratiques de recueil du consentement.

 Les lignes directrices de la CNIL sur les cookies et autres traceurs (délibération n° 2020-091), point 13 et article 5 (CNIL, s. d.-b):
 
 
 
 
 
 
  Le localStorage est-il concerné ?

  Oui, le localStorage est concerné.
  
  
  Quels traceurs sont dispensés de consentement ?

  Traceurs exemptés du recueil du consentement
49. En l’état des pratiques portées à sa connaissance, la Commission estime que les
traceurs suivants peuvent, notamment, être regardés comme exemptés :
 les traceurs conservant le choix exprimé par les utilisateurs sur le dépôt de
traceurs ;
 les traceurs destinés à l’authentification auprès d’un service, y compris ceux
visant à assurer la sécurité du mécanisme d’authentification, par exemple en
limitant les tentatives d’accès robotisées ou inattendues ;
 les traceurs destinés à garder en mémoire le contenu d’un panier d’achat sur un
site marchand ou à facturer à l’utilisateur le ou les produits et/ou services
achetés ;
 les traceurs de personnalisation de l'interface utilisateur (par exemple, pour le
choix de la langue ou de la présentation d’un service), lorsqu’une telle
personnalisation constitue un élément intrinsèque et attendu du service ;
 les traceurs permettant l'équilibrage de la charge des équipements concourant
à un service de communication ;
 les traceurs permettant aux sites payants de limiter l’accès gratuit à un
échantillon de contenu demandé par les utilisateurs (quantité prédéfinie et/ou
sur une période limitée) ;
 certains traceurs de mesure d’audience, sous les réserves mentionnées ci-après.
  
  
   Les favoris de votre projet en font-ils partie ?

   les lignes directrices de 2020 (délibération n° 2020-091, point 13) citent explicitement « le “local storage” mis en œuvre au sein du standard HTML 5 » parmi les technologies visées par l’article 82 : le localStorage est bien un traceur au sens de la CNIL (CNIL, s. d.-b). Dispense : l’article 5 exempte les opérations « strictement nécessaires à la fourniture d’un service de communication en ligne à la demande expresse des utilisateurs » (point 46), et cite « notamment » les traceurs de personnalisation de l’interface « lorsqu’une telle personnalisation constitue un élément intrinsèque et attendu du service » (point 49). Les favoris ne sont pas cités nommément : les rattacher à ces exemptions (enregistrés à la demande de l’utilisateur, pour lui seul, sans autre finalité) reste une interprétation, à présenter comme telle. La recommandation du même jour (délibération n° 2020-092, point 49) conseille d’informer quand même les utilisateurs de ces traceurs exemptés, par exemple dans la politique de confidentialité (CNIL, s. d.-c) : lien direct avec les mentions légales de la semaine 10. Veille reprise de l’ancienne semaine 9 ; adresses des quatre sources contrôlées le 19/11/2026 (elles répondent), phrase de l’OWASP relue le même jour. Les deux délibérations de la CNIL (PDF) ont été relues le 19/11/2026 : délibération n° 2020-091, point 13 (le « local storage » cité mot pour mot), article 5 (titré « Articles 5 – Sur les traceurs exemptés de consentement » dans le PDF), point 46 (citation exacte) et point 49 (citation exacte, la liste est introduite par « notamment ») ; délibération n° 2020-092, point 49 (l’article 82 n’impose pas d’informer, mais la Commission le recommande, par exemple dans la politique de confidentialité). Chaque point cité est conforme : rien n’a été retiré.