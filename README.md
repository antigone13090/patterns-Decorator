# Decorator (Head First Design Patterns) — Projet IntelliJ/Gradle

## Objectif
Illustrer le **pattern Décorateur** (chapitre “Decorator” du livre *Head First Design Patterns*) via l’exemple **Starbuzz Coffee**.

## Sujet (problème)
On veut construire des boissons (ex: `Espresso`, `HouseBlend`) auxquelles on ajoute des options :
- Mocha, Soy, Whip, etc.

Si on code ça par héritage (une classe par combinaison), on obtient :
- explosion de sous-classes (`HouseBlendWithMochaWithWhip`, etc.)
- duplication
- rigidité (dur d’ajouter un nouveau condiment ou un nouveau calcul de prix)

## Solution (pattern Décorateur)
On **compose** dynamiquement un objet en l’enveloppant dans des décorateurs :
- `Beverage` : composant abstrait (contrat `cost()` + `getDescription()`)
- `CondimentDecorator` : décorateur abstrait (hérite de `Beverage` et contient un `Beverage`)
- `Mocha`, `Soy`, `Whip` : décorateurs concrets (ajoutent description + coût)

Exemple :
```java
Beverage b = new Espresso();
b = new Mocha(b);
b = new Whip(b);
System.out.println(b.getDescription() + " €" + b.cost());
```

## Exécuter
### Option A — avec le wrapper Gradle (recommandé)
Si tu as déjà un projet précédent (Strategy/Observer) avec `gradlew` + dossier `gradle/` :
```bash
# depuis ce projet decorator/
cp -a ../strategy/strategy/gradlew .
cp -a ../strategy/strategy/gradlew.bat .
cp -a ../strategy/strategy/gradle .
chmod +x gradlew
./gradlew run
```

### Option B — avec Gradle installé sur la machine
```bash
gradle run
```

## Lire la doc
- `docs/DECORATOR.md`

## Documentation FR
- docs/EXPLICATION_FR.md
