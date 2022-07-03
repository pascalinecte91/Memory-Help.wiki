[**_TL; DR faites ce que la dernière section vous dit de faire_**](#what-should-you-do-instead-of-using-a-relative-path)

## What is the difference between a relative path and an absolute path?
---
<!-- Quelle est la différence entre un chemin relatif et un chemin absolu ? -->

An _absolute path_ is one which includes all path components from the root of the file system. It starts with a leading
`/` on unix-like operating systems, or a drive letter on Windows.

<!-- Un *chemin absolu* est celui qui inclut tous les composants du chemin à partir de la racine du système de fichiers. Cela commence par un leader
`/` sur les systèmes d'exploitation de type Unix ou une lettre de lecteur sous Windows. -->

    Unix : /chemin/complet/vers/fichier.php
    Windows C:\full\path\vers\fichier.php

A _relative path_ is one which does not include all path components, but instead is a reference to the file based on the

<!-- Un *chemin relatif* est un chemin qui n'inclut pas tous les composants du chemin, mais qui est plutôt une référence au fichier basée sur le -->

current [working directory](https://en.wikipedia.org/wiki/Working_directory).

path/to/file.php

Why is using a relative path generally bad?

## <!-- Pourquoi l'utilisation d'un chemin relatif est-elle généralement mauvaise ? -->

An _absolute path_ is one which includes all path components from the root of the file system. It starts with a leading
`/` on unix-like operating systems, or a drive letter on Windows.

<!-- Un *chemin absolu* est celui qui inclut tous les composants du chemin à partir de la racine du système de fichiers. Cela commence par un leader
`/` sur les systèmes d'exploitation de type Unix ou une lettre de lecteur sous Windows. -->

     Unix: /full/path/to/file.php
    Windows C:\full\path\to\file.php

A *relative path* is one which does not include all path components, but instead is a reference to the file based on the
current [working directory](https://en.wikipedia.org/wiki/Working_directory).

    path/to/file.php

 <!-- Un *chemin relatif* est un chemin qui n'inclut pas tous les composants du chemin, mais qui est plutôt une référence au fichier basée sur le  [working directory](https://en.wikipedia.org/wiki/Working_directory).
courant  -->
Why is using a relative path generally bad?
<!-- Pourquoi l'utilisation d'un chemin relatif est-elle généralement mauvaise ? -->
---

Relative paths rely on the current working directory. This is a form of
[global state](https://softwareengineering.stackexchange.com/a/148109), and as such it should be avoided whenever
possible.

Depending on the structure of your application, the current working directory may not be guaranteed to be constant
through all code paths that can reach a certain routine. It is also susceptible to change as a result of changes
external to the code, such as a change in the way that URLs are interpreted by the web server by mechanisms such as URL
rewriting. Relative paths can also be ambiguous in the context of static analysers, meaning that refactoring tools in
IDEs can make mistakes and interpret the meaning of the path reference in unexpected ways.

What should you do instead of using a relative path?
---
<!-- Selon la structure de votre application, le répertoire de travail actuel peut ne pas être garanti constant
à travers tous les chemins de code pouvant atteindre une certaine routine. Il est également susceptible de changer à la suite de changements
externe au code, comme un changement dans la façon dont les URL sont interprétées par le serveur Web par des mécanismes tels que URL
réécriture. Les chemins relatifs peuvent également être ambigus dans le contexte des analyseurs statiques, ce qui signifie que les outils de refactorisation dans
Les IDE peuvent faire des erreurs et interpréter la signification de la référence de chemin de manière inattendue.

Que devriez-vous faire au lieu d'utiliser un chemin relatif ?
--- -->
It is often desirable to decouple your application from the true layout of the underlying file system, and reference a
file with a relative path. In almost all cases, this means that you need to reference a path that is relative to the
*current source file*, rather than the *current working directory*. This can be simply and unambiguously acheived using
the [`__DIR__`](http://php.net/manual/en/language.constants.predefined.php) constant that is built in to PHP. This
constant always contains the full (absolute) path of the current source file, and thus can be used to construct an
absolute path based on a relative path reference.

```php

// Il est souvent souhaitable de dissocier votre application de la véritable disposition du système de fichiers sous-jacent et de référencer un
// fichier avec un chemin relatif. Dans presque tous les cas, cela signifie que vous devez référencer un chemin relatif au
// *fichier source actuel*, plutôt que le *répertoire de travail actuel*. Ceci peut être réalisé simplement et sans ambiguïté en utilisant
// la constante [`__DIR__`](http://php.net/manual/en/language.constants.predefined.php) intégrée à PHP. Cette
// constante contient toujours le chemin complet (absolu) du fichier source actuel, et peut donc être utilisé pour construire un
// chemin absolu basé sur une référence de chemin relatif.

php

don't do this... 
include 'path/to/file.php';
    
// ...do this instead:
include __DIR__ . '/path/to/file.php';
//                 ^
// You must include the additional leading slash in the path, the value of __DIR__ does not end with one
// It is always safe to use / as a path separator, this is completely portable to Windows


ne fais pas ça...
include 'path/to/file.php'

... faites ceci à la place :
include __DIR__ . '/path/to/file.php';

Vous devez inclure la barre oblique supplémentaire dans le chemin, la valeur de __DIR__ ne se termine pas par un//
Il est toujours sûr d'utiliser / comme séparateur d

Using this technique will allow your code to reference relative resources and so remain decoupled from the underlying
filesystem layout, while also being unambiguous and not dependent on the global state of the current working directory.

<!-- L'utilisation de cette technique permettra à votre code de référencer des ressources relatives et ainsi de rester découplé du sous-jacent.
disposition du système de fichiers, tout en étant sans ambiguïté et ne dépendant pas de l'état global du répertoire de travail actuel. -->
