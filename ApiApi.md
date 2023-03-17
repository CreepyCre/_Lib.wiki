A Registry for all _Lib APIs.

## Description
All _Lib APIs are registered to and accessed from the ApiApi. It is accessed via `Global.API` and can also be used by mods to registers APIs of their own. APIs registered to the ApiApi can be directly referenced from it.

### Example:
```gdscript
# register the ModApi
Global.API.register("ModApi", mod_api_instance)
# call some method on the ModApi
Global.API.ModApi.some_method()
```

## Methods
| $\text{\color{#AAAAAA}{void}}$ | [$\text{\color{#DCDCAA}{register}}$](#register) $\text{\color{yellow}{(}}$ $\text{\color{#4EC9B0}{String}}$ $\text{\color{#9CDCFE}{api\textunderscore id}}$, $\text{\color{#4EC9B0}{Object}}$ $\text{\color{#9CDCFE}{api}}$ $\text{\color{yellow}{)}}$ |
| --- | --- |

## Signals


$\text{\color{#DCDCAA}{\textunderscore api\textunderscore registered}}$
$\text{\color{yellow}{(}}$
$\text{\color{#4EC9B0}{String}}$
$\text{\color{#9CDCFE}{api\textunderscore id}}$,
$\text{\color{#4EC9B0}{Object}}$
$\text{\color{#9CDCFE}{api}}$
$\text{\color{yellow}{)}}$

- Emitted when an API is registered.

## Method Descriptions

<a name="register"></a>
$\text{\color{#AAAAAA}{void}}$
$\text{\color{#DCDCAA}{register}}$
$\text{\color{yellow}{(}}$
$\text{\color{#4EC9B0}{String}}$
$\text{\color{#9CDCFE}{api\textunderscore id}}$,
$\text{\color{#4EC9B0}{Object}}$
$\text{\color{#9CDCFE}{api}}$
$\text{\color{yellow}{)}}$

- Registers an API under the name $\text{\color{9CDCFE}{api\textunderscore id}}$.

