# Rapport sur le Routage Statique

## Introduction

Le routage statique est une méthode fondamentale pour acheminer les paquets dans un réseau IP. Contrairement aux protocoles de routage dynamique, il repose sur des configurations manuelles effectuées par un administrateur réseau. Cette approche garantit une meilleure contrôle des flux mais nécessite une maintenance continue lorsque la topologie du réseau évolue.

---

## Configuration des Routeurs

### Interfaces
Pour configurer les interfaces d'un routeur, on utilise les commandes suivantes :
```bash
R1(config)# interface fastethernet 0/0
R1(config-if)# ip address 192.168.1.254 255.255.255.0
R1(config-if)# no shutdown
```
- **interface** : Permet de sélectionner une interface physique.
- **ip address** : Associe une adresse IP et un masque de sous-réseau à l'interface.
- **no shutdown** : Active l'interface.

### Routes Statique
Une route statique est ajoutée avec la commande suivante :
```bash
ip route <network-address> <subnet-mask> {<next-hop-ip>|<exit-interface>}
```
Exemple :
```bash
ip route 192.168.2.0 255.255.255.0 serial 0/0/0
```
- **network-address** : Adresse du réseau distant.
- **subnet-mask** : Masque de sous-réseau du réseau distant.
- **next-hop-ip** : Adresse IP du prochain saut (routeur suivant).
- **exit-interface** : Interface de sortie.

### Route par défaut
La route par défaut est utilisée pour acheminer le trafic vers des réseaux inconnus.
```bash
ip route 0.0.0.0 0.0.0.0 <next-hop-ip>
```

---

## Diagnostic et Maintenance

### Commandes Essentielles
1. **Afficher les interfaces IP** :
   ```bash
   R1> show ip interface brief
   ```
   Permet de vérifier les interfaces actives et leurs configurations IP.

2. **Afficher la table de routage** :
   ```bash
   R1> show ip route
   ```
   Les codes principaux de la table de routage sont :
   - `C` : Connexions directes.
   - `S` : Routes statiques.
   - `*` : Route par défaut.

3. **Effectuer un ping** :
   ```bash
   R1> ping <ip-address>
   ```
   Permet de tester la connectivité entre deux nœuds.

4. **Utiliser le débogage** :
   ```bash
   R1# debug ip packet
   ```
   Fournit des informations supplémentaires sur les paquets non acheminés (e.g., `unroutable`).

### Résolution des Problèmes
- **Interface administrativement désactivée** :
  Activez l’interface avec `no shutdown`.
- **Route manquante** :
  Ajoutez une route statique ou par défaut pour les destinations inconnues.
- **Ping échoué** :
  Vérifiez les routes et les interfaces concernées.

---

## Optimisation du Routage

### Routes Résumées
Pour simplifier la table de routage, on peut configurer des routes résumées :
```bash
ip route 172.16.0.0 255.255.252.0 serial 0/0/1
```
Cette configuration regroupe plusieurs sous-réseaux dans une seule entrée.

### Routes Locales
Les routes locales sont automatiquement ajoutées lorsque des interfaces sont activées.
Exemple :
```bash
L 192.168.0.254/32 is directly connected, GigabitEthernet0/0
```
- `L` : Représente l’adresse IP de l’interface.
- `/32` : Spécifie qu’il s’agit d’une adresse unique.

---

## Points Clés
- Les routes statiques nécessitent une configuration et une mise à jour manuelles.
- Les décisions de routage sont locales à chaque routeur, ce qui peut entraîner des incohérences si les configurations ne sont pas synchronisées.
- Le routage statique est idéal pour les petits réseaux ou les environnements stables mais devient difficile à gérer pour des topologies complexes.

---

