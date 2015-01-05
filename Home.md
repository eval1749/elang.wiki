# Welcome to the elang wiki!

## Creating new workspace
1. `d:\proj>` `mkdir elang`
2. `d:\proj>` `cd elang`
3. `d:\proj\elang>` `git clone https://github.com/eval1749/elang.git src`
4. `d:\proj\elang>` `gclient config --verbose --name=src --deps-file=.DEPS.git 
git+https://github.com/eval1749/elang.git`
  * Create `.gclinet` file (see below sample)
  * It is OK to create `.gclient` file manually
5. `d:\proj\elang>` `cd src`
6. `d:\proj\elang\src>` `gclient sync`
7. `d:\proj\elang\src>` `gn gen out\Debug --args="is_component_build=true"`

.gclient sample output
```c++
solutions = [
  { "name"        : "src",
    "url"         : "git+https://github.com/eval1749/elang.git",
    "deps_file"   : ".DEPS.git",
    "managed"     : False,
    "custom_deps" : {
    },
    "safesync_url": "",
  },
]
cache_dir = None
```
