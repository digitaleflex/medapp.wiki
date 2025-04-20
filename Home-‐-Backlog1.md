
Pour réaliser ce backlog d'authentification et gestion des rôles, voici comment nous pourrions procéder:

## Implémentation proposée

1. **Formulaires d'inscription**:
   - Créer deux formulaires distincts: un pour les patients et un pour les médecins
   - Les données seront enregistrées dans les tables `patient` et `medecin` respectivement
   - Le champ `role` stockera "patient" ou "medecin" selon le cas

2. **Système de connexion**:
   - Créer une page de login unique qui vérifiera les identifiants dans les trois tables (admin, patient, medecin)
   - Utiliser une fonction PHP qui interroge ces tables selon l'email fourni
   - Vérifier le mot de passe hashé avec password_verify()

3. **Gestion de session**:
   - Utiliser $_SESSION pour stocker les informations de l'utilisateur connecté
   - Implémenter session_start() au début de chaque page
   - Définir une durée d'expiration avec session.gc_maxlifetime dans php.ini
   - Créer un middleware qui vérifie les autorisations selon le rôle

4. **Récupération de mot de passe**:
   - Utiliser la fonction PHP mail() ou une bibliothèque comme PHPMailer
   - Générer un token unique stocké en base de données avec une date d'expiration
   - Créer une page de réinitialisation accessible via le lien envoyé

5. **Gestion des rôles**:
   - Utiliser le champ `role` déjà présent dans les tables pour filtrer les accès
   - Créer des pages/fonctionnalités accessibles selon le rôle (admin, patient, medecin)
   - Implémenter des redirections automatiques vers les espaces correspondants après connexion

Les tables de notre base de données sont déjà bien structurées pour supporter cette implémentation.
