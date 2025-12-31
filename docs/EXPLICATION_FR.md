# Pattern Decorator — Explication détaillée (FR)

## 1) Intention
Ajouter **dynamiquement** des responsabilités à un objet **sans modifier sa classe**.
Alternative flexible à l’héritage : au lieu de créer 50 sous-classes (CoffeeWithMochaWithWhip...), on compose.

Idée clé : on “emballe” un objet dans un ou plusieurs décorateurs qui respectent **la même interface**.

---

## 2) Problème typique
Tu as un objet de base (ex: une boisson) et des options combinables :
- Mocha, Soy, Whip…
- en 0, 1, 2, 3 exemplaires
- dans n’importe quel ordre

Sans Decorator :
- explosion de sous-classes
- ou gros `switch/if` avec des combos (fragile, peu maintenable)

---

## 3) Principe
- Une abstraction commune : `Beverage`
- Un décorateur abstrait qui **hérite** de `Beverage` : `CondimentDecorator`
- Chaque décorateur contient une référence vers un `Beverage` qu’il décore.

Chaque décorateur :
- délègue une partie au composant décoré (`beverage.cost()`)
- ajoute sa contribution (prix) et enrichit la description

Schéma mental :
- `Beverage` = composant
- `Espresso`, `DarkRoast`, etc. = composants concrets
- `Mocha`, `Soy`, `Whip` = décorateurs concrets

---

## 4) Structure (dans ce projet)
Fichiers principaux :
- `Beverage.java` : type de base (description + `cost()`)
- `CondimentDecorator.java` : base des décorateurs
- Boissons :
  - `Espresso`, `HouseBlend`, `DarkRoast`, `Decaf`
- Décorateurs :
  - `Mocha`, `Soy`, `Whip`
- `StarbuzzCoffee.java` : programme de démo (`main`)

---

## 5) Déroulé du run (ce que tu vois dans la sortie)
Point d’entrée : `StarbuzzCoffee`

Scénario :
1) `Espresso` seul
2) `DarkRoast` décoré par `Mocha` + `Mocha` + `Whip`
3) `HouseBlend` décoré par `Soy` + `Mocha` + `Whip`

Résultat : la description finale est la concaténation des décorateurs, et le prix final est la somme :
- base + add-ons

---

## 6) Avantages
- Composition flexible : n’importe quelle combinaison d’options
- Respect de l’Open/Closed : on ajoute un décorateur sans modifier les classes existantes
- Évite l’explosion de sous-classes
- Transparence pour le client : il manipule toujours un `Beverage`

---

## 7) Inconvénients
- Beaucoup de petits objets (pile de wrappers)
- Debug plus verbeux : la stack peut être plus longue
- L’ordre des décorateurs peut compter (selon ce qu’on fait)
- Certaines infos deviennent “diffuses” (ex: introspection des options)

---

## 8) Erreurs classiques
- Un décorateur qui ne respecte pas le contrat de l’interface (ex: oublie de déléguer)
- Faire des décorateurs “stateful” (effets de bord surprenants)
- Mélanger Decorator et héritage en créant des sous-classes combinatoires
- Ne pas clarifier l’ordre d’application si l’ordre change le résultat

---

## 9) Quand l’éviter
- Si tu as 2-3 variantes fixes et stables : une hiérarchie simple peut suffire
- Si l’objet doit être très performant (trop de wrappers peut gêner)

---

## 10) Liens avec d’autres patterns
- **Adapter** : change l’interface ; Decorator garde la même interface et ajoute des responsabilités
- **Proxy** : contrôle l’accès ; Decorator enrichit le comportement
- **Composite** : structure en arbre ; Decorator = chaîne linéaire d’enveloppes
