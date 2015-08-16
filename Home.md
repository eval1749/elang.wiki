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

## build/win_toolchain.json
```
{
  "runtime_dirs": [
    "d:\\src\\depot_tools\\win_toolchain\\vs2013_files\\sys64",   
    "d:\\src\\depot_tools\\win_toolchain\\vs2013_files\\sys32"
  ], 
  "path": "d:\\src\\depot_tools\\win_toolchain\\vs2013_files", "version": "2013", 
  "wdk": "d:\\src\\depot_tools\\win_toolchain\\vs2013_files\\wdk", 
  "win8sdk": "d:\\src\\depot_tools\\win_toolchain\\vs2013_files\\win8sdk"
}
```

## Work around for non-depot_tools toolchain
Create empty batch file ```C:\Program Files (x86)\Windows Kits\8.1\bin\SetEnv.cmd```

* http://crrev.com/789303002
* http://crbug.com/353425 Chromium building is not portable
  * Exception: Environment variable "SYSTEMROOT" required to be set to valid path
* https://code.google.com/p/gyp/issues/detail?id=471 Error about missing SYSTEMROOT environment variable with MSVC2013 Express

```
set DEPOT_TOOLS_WIN_TOOLCHAIN=0
set GYP_MSVS_OVERRIDE_PATH=C:/Program Files (x86)/Microsoft Visual Studio 12.0
set GYP_MSVS_VERSION=2013
set WindowsSdkDir=C:/Program Files (x86)/Windows Kits/8.1
```
then
```
gn gen out\gn --args="is_debug=true cpu_arch=\"x86\""
ninja -C out/gn base
```