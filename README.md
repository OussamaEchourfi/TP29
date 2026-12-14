# TP 29 : RabbitMQ (Management) avec Docker + Exchange/Queue/Binding + Publish/Consume

## Objectif

Mettre en place **RabbitMQ** via **Docker** (image `management`), puis manipuler l’interface web d’administration pour :

1. Créer un **exchange** (`2iteExchange`) ;
2. Créer une **queue** (`2iteQueue`) ;
3. Effectuer un **binding** entre l’exchange et la queue ;
4. **Publier** un message depuis l’exchange ;
5. **Lire (consommer)** le message depuis la queue.

---

## Environnement et configuration

| Élément | Valeur |
| --- | --- |
| Image Docker | `rabbitmq:3.12.9-management` |
| Version RabbitMQ / Erlang | `RabbitMQ 3.12.9` / `Erlang 25.3.2.7` |
| Nom du conteneur | `rabbit-server` |
| Hostname | `rabbit` (nœud `rabbit@rabbit`) |
| Port AMQP | `5672:5672` |
| Port Interface Web (Management) | `15672:15672` (`http://localhost:15672/`) |
| Utilisateur par défaut | `guest` |
| Virtual Host | `/` |
| Exchange | `2iteExchange` (type : `direct`, durable : `true`) |
| Queue | `2iteQueue` (type : `classic`, durable : `D`) |
| Routing Key | *(vide)* |

```mermaid
flowchart LR
    P["Publisher (Web UI)"] -->|"Publish message"| E["Exchange: 2iteExchange (direct, durable)"]
    E -->|"Binding (routing key vide)"| Q["Queue: 2iteQueue (classic, durable)"]
    Q -->|"Get Message(s)"| C["Consumer (Web UI)"]
```

---

## Étapes de réalisation

### Étape 1 : Téléchargement de l’image Docker RabbitMQ Management

Récupération de l’image officielle intégrant le plugin d’interface web (`management`) :

```powershell
docker pull rabbitmq:3.12.9-management
```

![Étape 1 - Téléchargement de l'image rabbitmq:3.12.9-management](Captures/1.png)

*Digest téléchargé : `sha256:fe80978eb1d442d2fd48cc389f033f4b51c3ce923ba5db2b8c47f79683acd85c`.*

---

### Étape 2 : Lancement du conteneur RabbitMQ

Démarrage du conteneur en arrière-plan (`-d`) avec l’exposition des ports `15672` (interface web Management) et `5672` (protocole AMQP) :

```powershell
docker run -d --hostname rabbit --name rabbit-server -p 15672:15672 -p 5672:5672 rabbitmq:3.12.9-management
```

![Étape 2 - Lancement du conteneur rabbit-server](Captures/2.png)

- **ID du conteneur** : `aef20a2e77d5` (`aef20a2e77d55acad0c1497b0602a61a57b5856fd04e3a2fca3dd0b6a9f24448`)
- **Ports mappés** : `15672:15672` et `5672:5672`
- **État** : actif (*running*) dans Docker Desktop.

---

### Étape 3 : Accès au tableau de bord RabbitMQ (Overview)

Ouverture de l’interface web sur [http://localhost:15672/#/](http://localhost:15672/#/) et connexion avec l’utilisateur `guest`.

![Étape 3 - Tableau de bord RabbitMQ Management](Captures/3.png)

- **Cluster / Nœud** : `rabbit@rabbit`
- **Versions** : `RabbitMQ 3.12.9` / `Erlang 25.3.2.7`
- **Compteurs initiaux** : `Connections: 0`, `Channels: 0`, `Exchanges: 7` (exchanges système par défaut), `Queues: 0`, `Consumers: 0`
- **Ressources du nœud** : `141 MiB` de mémoire utilisée, `925 GiB` d’espace disque disponible, `397` processus Erlang.

---

### Étape 4 : Création de l’exchange `2iteExchange`

Dans l’onglet **Exchanges** (`http://localhost:15672/#/exchanges`), la section **All exchanges (7)** affiche les 7 exchanges par défaut du virtual host `/` (`(AMQP default)`, `amq.direct`, `amq.fanout`, `amq.headers`, `amq.match`, `amq.rabbitmq.trace`, `amq.topic`).

Dans le formulaire **Add a new exchange**, un nouvel exchange est configuré puis ajouté via **Add exchange** :

- **Name** : `2iteExchange`
- **Type** : `direct`
- **Durability** : `Durable`
- **Auto delete** : `No`
- **Internal** : `No`

![Étape 4 - Création de l'exchange 2iteExchange](Captures/4.png)

---

### Étape 5 : Vérification de l’exchange `2iteExchange`

La page de détail de l’exchange (`http://localhost:15672/#/exchanges/%2F/2iteExchange`) confirme sa création avec ses caractéristiques :

- **Type** : `direct`
- **Features** : `durable: true`

![Étape 5 - Détails de l'exchange 2iteExchange](Captures/5.png)

---

### Étape 6 : Création et vérification de la queue `2iteQueue`

Dans l’onglet **Queues and Streams** (`http://localhost:15672/#/queues`), la queue `2iteQueue` est créée et apparaît dans la liste **All queues (1)** :

- **Virtual host** : `/`
- **Name** : `2iteQueue`
- **Type** : `classic`
- **Features** : `D` (*Durable*), `Args`

![Étape 6 - Liste des queues avec 2iteQueue](Captures/6.png)

---

### Étape 7 : Binding entre `2iteExchange` et `2iteQueue`

Depuis la page de `2iteExchange`, dans la section **Bindings** (*Add binding from this exchange*), la liaison suivante est créée vers la queue `2iteQueue` :

- **To queue** : `2iteQueue`
- **Routing key** : *(vide)*
- **Arguments** : *(vide)*

![Étape 7 - Binding entre 2iteExchange et 2iteQueue](Captures/7.png)

Le tableau de bindings confirme la relation `2iteExchange` → `2iteQueue`.

---

### Étape 8 : Publication d’un message dans `2iteExchange`

Dans la section **Publish message** de `2iteExchange` :

- **Routing key** : *(vide)*
- **Headers** : *(vide)*
- **Properties** : *(vide)*
- **Payload** : `Hi I'm Oussama ECH-CHOURFI from RabbitMQ WebUI`
- **Payload encoding** : `String (default)`

Un clic sur le bouton **Publish message** envoie le message à l’exchange, qui le route vers `2iteQueue` grâce au binding configuré (même clé de routage vide).

![Étape 8 - Formulaire de publication d'un message](Captures/8.png)

---

### Étape 9 : Confirmation de la publication

L’interface affiche la fenêtre de confirmation **`Message published.`** indiquant que le message a bien été accepté par le broker RabbitMQ.

![Étape 9 - Confirmation de publication du message](Captures/9.png)

---

### Étape 10 : Vérification de la file `2iteQueue`

Sur la page de détail de `2iteQueue` (`http://localhost:15672/#/queues/%2F/2iteQueue`), les graphiques **Queued messages (last minute)** et **Message rates (last minute)** confirment la présence du message en attente de consommation :

- **Ready** : `1`
- **Unacked** : `0`
- **Total** : `1`
- Un pic de publication apparaît autour de `22:25:20` (taux courant revenu à `0.00/s` après l’envoi).

![Étape 10 - Message en attente dans 2iteQueue](Captures/10.png)

---

### Étape 11 : Lecture (consommation) du message depuis `2iteQueue`

Dans la section **Get messages** de `2iteQueue` :

- **Ack Mode** : `Nack message requeue true` *(le message est lu puis remis dans la file)*
- **Encoding** : `Auto string / base64`
- **Messages** : `1`

Après avoir cliqué sur **Get Message(s)**, le résultat affiché est :

- **Remaining** : `The server reported 0 messages remaining.`
- **Exchange** : `2iteExchange`
- **Routing Key** : *(vide)*
- **Redelivered** : `false` (`○`)
- **Properties** : `delivery_mode: 2` *(message persistant)*, `headers:` *(vide)*
- **Payload** (`46 bytes`, `Encoding: string`) : `Hi I'm Oussama ECH-CHOURFI from RabbitMQ WebUI`

![Étape 11 - Lecture du message depuis 2iteQueue](Captures/11.png)

---

## Commandes Docker utiles

```powershell
# Vérifier l'état du conteneur
docker ps

# Consulter les logs RabbitMQ
docker logs rabbit-server

# Arrêter / redémarrer le conteneur
docker stop rabbit-server
docker start rabbit-server

# Supprimer le conteneur
docker rm -f rabbit-server
```

---

## Conclusion

Le broker **RabbitMQ 3.12.9** avec son interface **Management** a été déployé avec succès via Docker. Le cycle complet de messagerie AMQP a été validé depuis l’interface web : déclaration d’un exchange `direct` durable (`2iteExchange`), création d’une queue `classic` durable (`2iteQueue`), mise en place du binding, publication d’un message texte et récupération intégrale du payload depuis la queue.
