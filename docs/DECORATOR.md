# Pattern Décorateur — Explication détaillée (Starbuzz Coffee)

## 1) Intention
Ajouter **dynamiquement** des responsabilités à un objet, en l’enveloppant dans un ou plusieurs objets “décorateurs”.  
Alternative flexible à l’héritage.

Ici : ajouter des **condiments** à une **boisson**.

---

## 2) Problème (ce qu’on veut éviter)

### 2.1 Explosion de classes
Si tu fais une classe par boisson+options :
- `Espresso`
- `EspressoWithMocha`
- `EspressoWithMochaWithWhip`
- `HouseBlendWithSoyWithMochaWithWhip`
Tu n’en finis jamais.

### 2.2 Modifs risquées
Ajouter un nouveau condiment (ex: `Caramel`) force à :
- créer des dizaines de nouvelles classes, ou
- modifier des classes existantes (risque de régression)

### 2.3 Fermé à l’extension
Tu veux pouvoir :
- ajouter des options **sans** modifier les classes des boissons existantes,
- empiler plusieurs options (Mocha + Soy + Whip),
- calculer le prix automatiquement.

---

## 3) Solution : composition en chaîne (wrapping)

## 3.1 Contrat commun
`Beverage` définit :
- `String getDescription()`
- `double cost()`

Toutes les boissons ET tous les décorateurs sont des `Beverage`.  
Donc le client manipule toujours le même type.

## 3.2 Décorateur abstrait
`CondimentDecorator extends Beverage` et **contient** un `Beverage` :
- `protected final Beverage beverage;`

Le décorateur :
- délègue la base (`beverage.getDescription()`, `beverage.cost()`),
- ajoute sa propre contribution (texte + surcoût).

## 3.3 Décorateurs concrets
Exemples :
- `Mocha` : ajoute `"Mocha"` + `0.20`
- `Soy` : ajoute `"Soy"` + `0.15`
- `Whip` : ajoute `"Whip"` + `0.10`

---

## 4) Cartographie du projet (où regarder)
Package :
`src/main/java/headfirst/designpatterns/decorator/`

- **Composant** : `Beverage`
- **Décorateur** : `CondimentDecorator`
- **Boissons** : `Espresso`, `HouseBlend`, `DarkRoast`, `Decaf`
- **Condiments** : `Mocha`, `Soy`, `Whip`
- **Démo** : `StarbuzzCoffee` (main)

---

## 5) Lecture de la sortie console (preuve)
`StarbuzzCoffee` construit plusieurs boissons et affiche :
- description finale (boisson + condiments)
- coût final (somme)

Point clé :
- on empile des objets, sans multiplier les sous-classes.

---

## 6) Principes OO retenus (ce que le livre veut faire passer)
- **Préférer la composition à l’héritage**
- **Classes ouvertes à l’extension, fermées à la modification**
- **Programmer contre une abstraction** (ici `Beverage`)
