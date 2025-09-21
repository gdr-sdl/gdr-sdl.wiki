## Création d’un contenu avec Hugo

- Il faut créer un fichier **.md** directement dans un dossier.  
- Chaque fichier commence par un bloc **Front Matter** en YAML.  
- Le champ `type` peut être :  
  - `news` → affiché dans les actualités  
  - `page` → affiché comme page classique  
- `date` est obligatoire pour l’archivage et l’affichage.  
- `archives: ["AAAA-MM"]` permet d’ajouter l’article dans le menu des archives.  
- Pour ajouter une page dans un menu, utiliser le champ `menu`. Exemple :  
  ```yaml
  menu:
    hero:
      weight: 0
      name: "Nom de la page"


## Mise à jour du thème 

Le thème du site est géré en tant que **sous-module Git**.  
Pour le mettre à jour, plusieurs commandes sont possibles selon le besoin. 



### 1. Initialiser et mettre à jour vers la dernière version distante
```
git submodule update --init --recursive --remote
```
- `--init` initialise le sous-module s’il n’est pas encore présent.

- `--recursive` applique aussi aux sous-modules imbriqués.

- `-remote` récupère la dernière version de la branche par défaut du thème (main ou master).

À utiliser pour mettre le thème à jour avec la version la plus récente disponible en ligne.



### 2. Synchroniser les URLs des sous-modules  

```
git submodule sync --recursive
```

- Met à jour les adresses locales des sous-modules si elles ont changé dans le fichier `.gitmodules`.
- Utile si l’URL du dépôt du thème a été modifiée, ou après un premier clonage du projet.



### 3. Mettre à jour en fusionnant avec d’éventuelles modifications locales

```
git submodule update --remote --merge
```
- Met à jour le sous-module depuis la branche suivie.

- Tente de fusionner automatiquement les changements si des modifications locales existent.

 À utiliser uniquement si vous avez aussi modifié le thème en local et souhaitez conserver vos ajustements.