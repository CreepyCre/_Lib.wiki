<link rel="stylesheet" href="wiki.css">
<style>
.method {
    color: #DCDCAA;
}

.bracket {
    color: yellow;
}

.type {
    color: #4EC9B0;
}

.param {
    color: #9CDCFE;
}

.void {
    color: gray;
}

.indent {
    margin-left: 50px;
    display: inline-block;
}
</style>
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
| <span class="void">void</span> | [<span class="method">register</span>](#register) <span class="bracket">(</span> <span class="type">String</span> <span class="param">api_id</span>, <span class="type">Object</span> <span class="param">api</span> <span class="bracket">)</span>|
| --- | --- |

## Signals
**<span class="method">_api_registered</span> <span class="bracket">(</span> <span class="type">String</span> <span class="param">api_id</span>, <span class="type">Object</span> <span class="param">api</span> <span class="bracket">)</span>**

&ZeroWidthSpace;
<span class="indent">
Emitted when an API is registered.
</span>

## Method Descriptions
<a name="register">
<span class="void">void</span> <span class="method">register</span> <span class="bracket">(</span> <span class="type">String</span> <span class="param">api_id</span>, <span class="type">Object</span> <span class="param">api</span> <span class="bracket">)</span>
</a>

&ZeroWidthSpace;
<span class="indent">
Registers an API under the name <span class="param">api_id</span>.
</span>