# Retour top 10 questions.

1) ## Quelles démarches sont prioritaires pour le MVP ?,

Pour le MVP, on se concentre sur : 

- l'intégration FranceConnect,   
- le système de gamification de base (niveaux, badges, quêtes), et les tests utilisateurs restreints.  
-  En termes de démarches spécifiques:   
  - les démarches fiscales (déclaration d'impôts) sont clairement identifiées comme démarche phare — c'est notre pic de trafic x5 qu'on a anticipé. Mais la liste précise des démarches intégrées en V1 n'est pas définie dans mes spécifications actuelles. C'est une question légitime à creuser.

2) ## Quelles APIs administratives sont disponibles ?,

On a avancé sur plusieurs fronts :

- FranceConnect :  
  -  POC technique validé,  
  -  convention en cours de signature  
- API Particulier :  
  -  accès bac à sable obtenu  
  -  production prévue Q3 2024  
- DGFIP :   
  - réunions exploratoires  
  -  pas d'engagement formel pour l'instant  
- Pour les autres APIs gouvernementales:  
  -  l'intégration est prévue mais les accès spécifiques ne sont pas encore tous confirmés.

3) ## Quelles contraintes RGPD spécifiques ?,

Plusieurs points très précis :

- Minimisation des données : on collecte uniquement ce qui est strictement nécessaire  
- Anonymisation analytics : pseudonymisation immédiate, agrégation minimum 10 users par cohorte  
- Conservation : documents fiscaux 4 ans, documents d'identité supprimés après vérification (max 30 jours), reste : 1 an par défaut  
- BureauBot : zéro apprentissage sur données personnelles, patterns anonymisés uniquement  
- Suppression PII : automatique après 90 jours d'inactivité  
- Consentement explicite requis, droit à l'oubli implémenté

4) ## Quel niveau de gamification est acceptable côté État ?,

On a une règle claire : 

- jamais d'avantages administratifs réels liés aux points (c'est une question légale). 

Les récompenses restent dans l'univers de la plateforme : 

- skins pour BureauBot,   
- badges décoratifs,   
- mois premium,   
- dons associations. 


La gamification doit rendre l'expérience engageante sans créer d'inégalités dans le traitement administratif.   
Pour les publics réticents, on propose un mode "zen" sans gamification visible.

## 5\) Quels KPIs de succès ?,

Le KPI principal : 

- taux de complétion des démarches et engagement utilisateur actif.   
- On vise 50K utilisateurs actifs mensuels en année 1\.   
- Les indicateurs de suivi incluent :   
  - taux de rétention,   
  - progression dans les niveaux,   
  - NPS,   
  - réduction du taux d'abandon de démarches.

Les chiffres cibles précis par KPI ne sont cependant pas encore formalisés dans mes spécifications.

## 6\) Quelle cible prioritaire (persona) ?

Pas de hiérarchisation explicite dans nos specs.   
Les 7 personas ont été définis pour couvrir un spectre large.   
Cela dit, Marie Dubois (la citoyenne occasionnelle) est le persona de référence pour le parcours simplifié (80% des cas). Elle représente l'utilisateur médian qu'on doit absolument satisfaire. Si vous devez prioriser pour l'UX, c'est elle.

## 7\) Quel niveau d'accessibilité (RGAA) requis ?,

RGAA niveau AA obligatoire — c'est non négociable, c'est une exigence légale pour tout service public numérique. Pas de flexibilité là-dessus.

## 8\) Quelle volumétrie réelle (utilisateurs simultanés) ?

Les chiffres précis :

- Objectif année 1 : 50K utilisateurs actifs mensuels  
- Pic prévu : 10K concurrent (période déclaration impôts, 15 avril \- 15 mai)  
- Architecture Kubernetes auto-scaling de 2 à 50 pods pour absorber les pics  
- 

## 9\) Quel rôle pour les agents administratifs ?,

Sylvie Rousseau (persona 7, agent d'accueil en préfecture) illustre le cas d'usage. Les agents bénéficient d'outils d'aide à l'accompagnement, d'une interface d'administration claire, et d'une réduction des questions répétitives. L'objectif secondaire explicite est de réduire leur charge de travail. 

Le rôle précis dans les workflows (validation, modération, supervision) n'est pas encore spécifié dans le détail.

## 10\) Quel modèle de gouvernance multi-administration ?,

L'architecture multi-tenant est prévue (Phase 3), les APIs ouvertes pour partenaires aussi. Mais le modèle de gouvernance (qui valide quoi, qui administre les contenus de chaque administration, comment se répartissent les responsabilités) n'est pas défini dans mes spécifications. C'est clairement un sujet à construire.