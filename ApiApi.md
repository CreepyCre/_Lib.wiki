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
| $\mathrm{\color{#AAAAAA}{void}}$ | [&ZeroWidthSpace; $\mathrm{\color{#DCDCAA}{register}}$ ](#register) $\mathrm{\color{yellow}{(}}$ $\mathrm{\color{#4EC9B0}{String}}$ $\mathrm{\color{#9CDCFE}{api\textunderscore id}}$, $\mathrm{\color{#4EC9B0}{Object}}$ $\mathrm{\color{#9CDCFE}{api}}$ $\mathrm{\color{yellow}{)}}$ |
| --- | --- |

## Signals


$\mathrm{\color{#DCDCAA}{\textunderscore api\textunderscore registered}}$
$\mathrm{\color{yellow}{(}}$
$\mathrm{\color{#4EC9B0}{String}}$
$\mathrm{\color{#9CDCFE}{api\textunderscore id}}$,
$\mathrm{\color{#4EC9B0}{Object}}$
$\mathrm{\color{#9CDCFE}{api}}$
$\mathrm{\color{yellow}{)}}$

- Emitted when an API is registered.

## Method Descriptions

<a name="register"></a>
$\mathrm{\color{#AAAAAA}{void}}$
$\mathrm{\color{#DCDCAA}{register}}$
$\mathrm{\color{yellow}{(}}$
$\mathrm{\color{#4EC9B0}{String}}$
$\mathrm{\color{#9CDCFE}{api\textunderscore id}}$,
$\mathrm{\color{#4EC9B0}{Object}}$
$\mathrm{\color{#9CDCFE}{api}}$
$\mathrm{\color{yellow}{)}}$

- Registers an API under the name $\mathrm{\color{9CDCFE}{api\textunderscore id}}$.

