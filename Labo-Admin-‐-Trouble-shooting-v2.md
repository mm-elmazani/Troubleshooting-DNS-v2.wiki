Nom : El Mazani

Prénom : Mohamed Mokhtar

date : 27/11/2024

classe : 2TM1

# TROUBLESHOOTING 1

## Identification du problème


Les pings vers **www.google.com** et www.woodytoys.lab échouaient sur les deux postes de travail (direction et atelier), avec l'erreur **_"Temporary failure in name resolution"_**.

![ping echouait](https://github.com/user-attachments/assets/820b472b-01d5-45a3-8dac-4c937b936953)



## Collecte des symptômes

### Checking de l'ip d'un des postes : 
Le client a correctement obtenu une **adresse IP**, on peut vérifier cela grâce à la commande suivante : `ifconfig eth0`
![ip poste director](https://github.com/user-attachments/assets/f193e188-a73d-4f8a-aa17-67613b20cfbf)



### Requête DNS : 
Les `pings` vers des adresses IP, comme `8.8.8.8`, ont été réussis 

![ping vers 8 8 8 8](https://github.com/user-attachments/assets/f53a7869-fb0e-4f31-bfeb-f9c5740dd430)


Les commandes **dig** et **nslookup** renvoyaient l’erreur **REFUSED**, indiquant que la récursion était désactivée. Parallèlement, l’analyse des requêtes `DNS` capturées avec `****Wireshark****` montrait également des réponses marquées **REFUSED** dans les messages retournés par le serveur DNS.
![trce wireshark refused](https://github.com/user-attachments/assets/7d32b50c-0a81-4e1e-befd-fa5064eb9107)


En observant la ligne 2 de la commande `nslookup`, je vois `Got recursion not available from 192.168.0.2.` Cela signifie qu'il y a un problème dans la configuration du résolveur `DNS`. Le serveur reçoit bien la requête, mais la récursion n’est pas activée ou permise pour cette requête. Ce comportement est également confirmé avec la commande dig, qui retourne une erreur similaire liée à la récursion.

![nslookup](https://github.com/user-attachments/assets/6b1a1f9c-eb18-4538-901d-b860b08fccd8)
![dig google](https://github.com/user-attachments/assets/f8fc6c8c-4ff0-41f8-9950-fd95136f22ef)


### Vérification du Résolveur : 

J'ai ensuite vérifier que le service `DNS` (`named`) est bien en écoute sur le `port` **53** pour les protocoles **UDP** et **TCP**, et qu’il est actif. Pour cela, j’utilise les commandes suivantes : `netstat -nltpu` et `ps -A` .

![netstat -nltpu](https://github.com/user-attachments/assets/a377d320-050f-4bb2-bedb-34f9396b4e8d)
![ps -A](https://github.com/user-attachments/assets/37ac7af7-32d9-4d53-9a01-82aeb2219e72)

Ensuite, j’ai vérifié la configuration du fichier `named.conf` situé dans le dossier `bind` du `**Resolver` et j’ai identifié un problème. Le bloc `allow-recursion` était configuré pour autoriser la récursion uniquement pour le sous-réseau `192.168.1.0` et lui-même, alors que nous avons besoin su sous-réseau `192.168.0.0` pour que la récursion fonctionne correctement.

![identification du problème --- muavais réseaux dans allow-recursion](https://github.com/user-attachments/assets/ddf0555d-62a6-4138-a45e-83f93be81973)




## Description du problème 
Grâce à la commande `dig`, nous avons identifié un problème de récursion `DNS` lié à la configuration du fichier `named.conf` sur le serveur `DNS`. **Les clients** du réseau `192.168.0.0/24` envoyaient des requêtes `DNS` récursives via le `Resolver`, mais celles-ci étaient refusées car leur plage d’adresses n’était pas incluse dans l’option `allow-recursion`, qui était configurée uniquement pour le réseau `192.168.1.0`. Ce problème empêchait le résolveur d’obtenir les adresses IPv4 associées aux noms de domaine demandés, entraînant l’échec des pings vers des domaines comme `www.google.com` et `www.woodytoys.lab` avec l’erreur `"Temporary failure in name resolution"`.

L’avertissement retourné par `dig` – `"recursion requested but not available"` – a permis de confirmer que le serveur `DNS` refusait les requêtes récursives externes en raison de cette mauvaise configuration. La correction de l’option `allow-recursion` pour inclure le réseau `192.168.0.0/24` a permis de rétablir la résolution des noms de domaine pour les clients concernés.


## Proposition de solution 
Pour résoudre ce problème, il suffit de corriger la configuration du `Resolver` dans le fichier `named.conf` en modifiant l'option `allow-recursion`. Il faut autoriser la récursion pour tout le réseau interne en ajoutant la plage `192.168.0.0/24` (au lieu de `192.168.1.0`) dans cette option. Une fois cette modification effectuée, il est nécessaire de **redémarrer** le service `DNS` pour appliquer les changements. Cela peut être fait en identifiant le processus via la commande `ps -A`, en utilisant `kill <PID>` pour arrêter le programme, puis en relançant le service avec la commande `named`.

Après ces corrections, les clients du réseau interne peuvent désormais joindre différentes machines par leur nom, comme **www.google.com** ou **www.wikipedia.org**. Les tests effectués avec des commandes telles que `ping www.google.com` et `ping www.woodytoys.lab` confirment que la connectivité `DNS` a été rétablie.

![ping depuis atelier apres correction du problème](https://github.com/user-attachments/assets/6e86f5cd-cc0a-4765-9677-7efd1004ae1d)
![apres avoir ajouter la bonne ip dans la conf du resolveur, les ping fonctionnent](https://github.com/user-attachments/assets/7ffa37f0-9134-4076-acae-37020ef470f2)

# TROUBLESHOOTING 2

## Identification du problème

J’ai allumé toutes les machines et les services sans rencontrer de problème, puis j’ai vérifié que **mes clients** avaient bien des **adresses IP**. Ensuite, j’ai essayé de joindre différentes machines à l’aide de la commande ping. J’ai constaté que les clients pouvaient uniquement atteindre les domaines distants, comme **www.google.com**, mais pas les domaines internes de l’entreprise, tels que **www.woodytoys.lab**. La commande `ping` retourne l’erreur suivante : `Name or service not known`.

![ping google fonctionnel](https://github.com/user-attachments/assets/1a7a4f05-73d1-472d-b326-8f9fe16bb4a2)
![ping raté pour woodytoys lab ](https://github.com/user-attachments/assets/497701e3-f5fe-4313-a45c-e14d567ce258)



## Collecte des symptômes

Comme il est difficile de déterminer immédiatement l'origine du problème, j'ai décidé de capturer une trace avec `Wireshark` entre le client **directeur** et le **switch**. Cette capture permet d’analyser en détail ce qui se passe lors de l’exécution de la commande ping www.woodytoys.lab. 

![wireshark trace ping woodytoys](https://github.com/user-attachments/assets/79fcba73-4beb-46b9-9d23-fd2815c3a7d4)

Les requêtes DNS sont bien envoyées à la bonne adresse IP selon le contenu du fichier /etc/resolv.conf. Cependant, le serveur `DNS` renvoie une erreur, ce qui indique que le problème est probablement lié à la configuration du protocole `DNS` sur le serveur **lui-même**. Pour approfondir, j’ai décidé de capturer une 2e trace avec **Wireshark**, mais cette fois-ci directement sur le résolveur `DNS` (`192.168.0.2`) afin d'analyser les requêtes reçues et les réponses générées par le serveur.

![wireshark trace a partir du ser dns](https://github.com/user-attachments/assets/1e77a340-3096-4549-9f14-0cc286ef0ba8)

Nous obtenons la même erreur avec le serveur `SOA`, ce qui indique que le problème pourrait provenir de sa **configuration**. Pour confirmer son bon fonctionnement, je commence par vérifier que le service DNS est bien lancé et que les ports nécessaires sont ouverts avec la commande `netstat -nltpu`

![netstat du SOA](https://github.com/user-attachments/assets/0803ae4e-fb68-4769-a945-5bd5b9365166)


Le résultat de la commande netstat montre que le serveur SOA écoute uniquement sur l'adresse 127.0.0.1, qui est l'adresse de loopback. Cela signifie que le serveur DNS n'est pas accessible depuis d'autres machines sur le réseau. Pour résoudre ce problème, j'ai examiné la configuration du SOA dans le fichier /etc/bind/named.conf. 
j'ai constaté que dans le bloc `listen-on` de la configuration `DNS`, une erreur est présente : la mauvaise adresse IP y est configurée. Cela empêche le serveur SOA d'écouter correctement sur les interfaces réseau nécessaires.

![j'ai changer dans SOA, dans le file namedconf, le param du listen-on changer de 127 0 0 1 en any  ](https://github.com/user-attachments/assets/4596f744-dfa0-4a39-b855-ce56c6b66ce2)



## Description du problème 


Les captures **Wireshark** ont permis de cibler le problème sur la machine `SOA`. Les commandes `ps -A`et `netstat` ont montré que le service `named` n’écoutait pas sur son **interface réseau**. Cela a conduit à une situation où, lors d’une requête pour un domaine interne (**woodytoys.lab**), le `Resolver` `**DNS**` tentait de transmettre la demande au serveur `SOA`. Cependant, sans service actif sur le réseau, le résolveur ne pouvait pas récupérer les enregistrements nécessaires. Par défaut, il interrogeait la zone racine, où le domaine n’existe pas, entraînant ainsi l’échec de la résolution.

L’erreur se situe précisément dans la configuration du serveur `**DNS**`, et plus spécifiquement dans le paramètre `listen-on` du fichier de configuration du `SOA`. Celui-ci était configuré pour écouter uniquement sur `127.0.0.1` (**localhost**), ce qui empêchait le serveur de répondre aux requêtes provenant des autres machines du réseau.

Le message d’erreur `"Name or service not known"` et les observations dans **Wireshark** et `dig` confirment que la configuration incorrecte de l'interface d'écoute du serveur `DNS` empêchait la résolution du domaine `woodytoys.lab`.

## Proposition de solution 

Le problème peut être résolu en modifiant le paramètre `listen-on` dans le fichier de configuration `named.conf` du serveur `SOA`. Le paramètre, initialement configuré avec une adresse incorrecte ou limitée à 127.0.0.1, doit être modifié pour écouter sur le réseau interne.

Deux approches sont possibles :

1. Configurer spécifiquement listen-on avec l'adresse 192.168.0.3, qui correspond à l'interface réseau du serveur.
2. Ou, comme solution plus flexible, configurer listen-on avec la valeur `any` pour permettre au serveur d’écouter sur toutes les interfaces disponibles 

Après avoir modifié la configuration, il suffit de redémarrer le service `DNS` en utilisant la commande `kill` pour **arrêter le processus**, puis de relancer le service. Une fois cette correction effectuée, les clients peuvent désormais atteindre les noms de domaine internes, tels que woodytoys.lab, confirmant que le problème est résolu.

![preuve que ping woodytoys fonctione sur les 2 postes](https://github.com/user-attachments/assets/4d238b87-76d1-4903-bb3a-ba59c0607d41)
![preuve que dig fonctionne sur les 2 postes ](https://github.com/user-attachments/assets/dfa6b0d9-924f-4af7-81ba-983016774651)




# TROUBLESHOOTING 3

## Identification du problème
Comme d'habitude, je commence par effectuer un ping sur **www.google.com** et **www.woodytoys.lab**, afin de vérifier si les client peuvent atteindre les différents domaines. Le poste client direction parvient à atteindre les domaines externes comme **www.google.com**, mais il ne parvient pas à atteindre les machines du réseau local, celui de **www.woodytoys.lab.**.

![ping google fonctionnel](https://github.com/user-attachments/assets/61b1547c-0de5-4066-a1bc-e719f5fcb2c6)
![ping vers woodytoys lab fonctionne pas](https://github.com/user-attachments/assets/fd384f0c-32da-427d-a5ed-d026e777db8a)



## Collecte des symptômes
Après cela, j'ai utilisé la commande `dig @192.168.0.2 www.woodytoys.lab` pour vérifier si le `Resolveur` fonctionne correctement. Cependant, j'ai remarqué que la `AUTHORITY SECTION` contenue dans la réponse indique `un root server`, ce qui signifie que le résolveur ne peut pas trouver le domaine **www.woodytoys.lab** dans la `zone locale`. Cela met en évidence un problème d'adressage ou de configuration au niveau du fichier de zone, empêchant le résolveur de pointer correctement vers le serveur SOA et les enregistrements associés.

![le dig du woodytoys lab](https://github.com/user-attachments/assets/09a0433c-822a-4eae-825f-0dc66477fbcf)

Ensuite, j'ai vérifié le bon fonctionnement du serveur `SOA` en utilisant la même commande que précédemment (`dig @192.168.0.3 www.woodytoys.lab`).Cette fois, la réponse du `SOA` était normale, ce qui confirme que le serveur `SOA` fonctionne correctement et que les enregistrements `DNS` sont bien configurés. Cela indique que le problème se situe au niveau du `Resolver`, qui semble ne pas être correctement configuré pour interagir avec le serveur `SOA`.

![dig du soa](https://github.com/user-attachments/assets/dfb6c7b3-52ff-4baf-b189-9a57b8e7bb16)

Pour approfondir l’analyse, je décide de capturer les `paquets` avec **Wireshark** afin d’examiner en détail ce qui se passe au niveau du `Resolveur` lors de l’exécution de la commande `ping www.woodytoys.lab`

![wireshark resolver](https://github.com/user-attachments/assets/c135eecd-ffcc-42f2-9052-84ca7dfb3b77)

En observant cette trace **Wireshark**, je constate que le `Resolveur `s'adresse aux **root servers** au lieu de contacter le serveur `SOA` à l'adresse `192.168.0.30` pour résoudre le domaine `woodytoys.lab`. Cela suggère un problème dans la configuration du résolveur. Pour obtenir plus d'informations, j'ai décide de vérifier la configuration du `Resolveur `dans le fichier `/etc/bind/named.conf`, en particulier pour la `zone woodytoys.lab`. En examinant ce fichier, je remarque qu'il ne contient que la `zone racine "."` et que la `zone woodytoys.lab` n'est pas définie.

![AVANT ajout des zone pour rgler le problème](https://github.com/user-attachments/assets/dd940670-e931-4757-80c3-a9e9a854f924)

## Description du problème

Comme pour les autres fois, la commande `dig` m'a permis de découvrir que le problème venait de la machine résolveur. Cette hypothèse a été confirmée grâce à l'analyse des paquets capturés avec **Wireshark**.

Lorsqu’un client envoie une requête `DNS`, le `Resolver` analyse la zone associée pour trouver le domaine demandé. Cependant, dans ce cas, la seule zone configurée sur le résolveur était la zone racine ".". Par défaut, cela pousse le `Resolver` à interroger Internet. Comme le domaine `www.woodytoys.lab` n'existe pas sur Internet, le résolveur retourne une erreur au client.

L'erreur provient de la configuration du fichier `named.conf` du `Resolver`, où la zone `DNS` pour `woodytoys.lab` n'était pas définies. Cette absence empêchait la résolution correcte des noms internes.

Les symptômes observés, tels que des `pings` échouant avec le message `"Name or service not known"` et des réponses `"NXDOMAIN"` lors des tests avec `dig`, montrent que le `Resolver` ne connaissait pas la zone `DNS` nécessaires pour traiter les noms internes. En l'absence de la configurations de cette zone, le `Resolver` était dans l'incapacité de résoudre le domaine `www.woodytoys.lab`.


## Proposition de solution 

Pour résoudre ce problème, il suffit d'ajouter la définition de la `zone woodytoys.lab` dans le fichier de configuration du résolveur (`/etc/bind/named.conf`) afin qu'il puisse diriger correctement les requêtes vers le serveur `SOA` à l'adresse `192.168.0.3`.

![APRES ajout des zone pour rgler le problème ](https://github.com/user-attachments/assets/056e7d37-a9dd-48c1-9e93-79f3ef08d57a)


Après avoir ajouté la `zone woodytoys.lab` dans named.conf et redémarré les services, j’ai executé les commandes `ping www.woodytoys.lab` et `dig www.woodytoys.lab` sur les deux postes (**direction** et **atelier**) et les commandes se sont bien exécuter

![RESOLUE preuve que les pings ur les deux poste fonctionne ](https://github.com/user-attachments/assets/bf586d7f-4565-45c3-b555-987100727df5)

![RESOLUE preuve que les dig fonctione sur les deux postes](https://github.com/user-attachments/assets/69767278-9047-4da5-a273-741fd2053202)

