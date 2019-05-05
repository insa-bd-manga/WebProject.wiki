# Environement de développement #

## Pré-requis ##

### Nécessaire ###
- Python (3.7.3) : https://www.python.org/downloads/
- Git (2.21.0) : https://git-scm.com/downloads

### Recommandé ###
- PyCharm (2019.1.1) : https://www.jetbrains.com/pycharm/download/

## Installation ##

### A. Via PyCharm (méthode recommandée) ###

#### 1. Cloner le répertoir Git ####

1. Dans la fenêtre principale de PyCharm, dans le menu, ouvrir _VCS > Checkout from Version Control > Git_.
2. Dans le dialogue _Clone Repository_, entrer l'URL et le répertoire de destination :
    * URL: https://github.com/insa-bd-manga/WebProject.git
    * Directory: `C:\Users\ClubBDManga\Workspace`
3. Cliquer sur _Clone_.

#### 2. Configurer l'environement virtuel Python ####

Une fois le projet ouvert :

1. Aller dans _File > Settings > Project > Project Interpreter_.
2. L'interpréteur devrait être marqué comme invalide. Cliquer sur l'engrenage, puis _Add…_.
3. Sélectionner _Virtualenv Environment_, puis _New Environment_, configurer _Location_ (l'endroit où sera créé l'environement virtuel), sélectionner le bon _Base interpreter_ si besoin, et enfin cliquer sur _OK_.

Un nouvel environement virtuel est créé.

#### 3. Importer les dépendances Python ####

Ouvrir le fichier `./requirements.txt`. Un bandeau devrait s'afficher au sommet de l'éditeur, proposant d'importer les paquets requis : cliquer sur _Install requirements_, sélectionner tous les paquets dans le dialogue affiché, et cliquer sur _Install_.

#### 4. Lancer le serveur ####

Si tout s'est bien passé, le serveur de développement Django peut être lancé : _Run > Run 'WebProject'_.
Le message suivant devrait apparaître dans la console :

>     May 05, 2019 - 18:49:32
>     Django version 2.2.1, using settings 'WebProject.settings'
>     Starting development server at http://127.0.0.1:8000/
>     Quit the server with CTRL-BREAK.

### B. Manuelle ###

#### 1. Cloner le répertoir Git ####

Aller dans le répertoire où le projet doit être cloné et lancer la commande :
```$ git clone https://github.com/insa-bd-manga/WebProject.git```

Un répertoire `WebProject`, contenant le projet, est créé.

#### 2. Configurer l'environement virtuel Python ####

La façon recommandée de configurer l'environement de développement est d'utiliser un environement virtuel (`virtualenv`).

À lire : https://python-guide-pt-br.readthedocs.io/fr/latest/dev/virtualenvs.html

##### 2.1. Installer virtualenv #####

Pour cela, nous avons besoin du package Python `virtualenv`:
```$ pip install virtualenv```

Pour faciliter son utilisation, le mieux est d'utiliser le package `virtualenvwrapper`:
```$ pip install virtualenvwrapper```

> Sur Windows, il faut également installer `virtualenvwrapper-win`:
> ```$ pip install virtualenvwrapper-win```

Les environements virtuels seront créés dans le répertoire désigné par la variable d'environement `WORKON_HOME`, il faut donc s'assurer de la configurer.

##### 2.2. Créer un virtualenv #####

Créer un environement virtuel :
```$ mkvirtualenv WebProject```

Un environement virtuel `WebProject` est créé dans `WORKON_HOME`.

Pour activer cet environement :
```$ workon WebProject```

Pour identifier le fait que l'on travaille dans un environement virtuel, le nom de celui-ci est affiché entre paranthèses au début de l'invite : ```(WebProject) [...] $```.

Désormais, lorsqu'on voudra exécuter une commande dans l'**environement du projet**, il faudra lancer un shell dans le répertoire du projet, avec l'environement virtuel activé:
```(WebProject) /path/to/WebProject $```

#### 3. Importer les dépendances Python ####

Dans l'environement du projet :
```$ pip install -r requirements.txt```

#### 4. Lancer le serveur ####

Dans l'environement du projet :
```$ python manage.py runserver```

***

## Dépendances Python ##

La liste des dépendances Python se trouve dans le fichier [requirements.txt](https://github.com/insa-bd-manga/WebProject/blob/Master/requirements.txt).

