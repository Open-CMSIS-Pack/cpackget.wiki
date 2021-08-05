List of all supported features in cpackget

## Adding packs
* Commands
  * `cpackget pack add /path/to/Vendor.Pack.x.y.z[.pack|.zip]`
  * `cpackget pack add http://vend.com/Vendor.Pack.x.y.z[.pack|.zip]`
* Actions
  * Extract all pack files to **CMSIS_PACK_ROOT/Vendor/Pack/x.y.z/**
  * Save a copy of the pack in **CMSIS_PACK_ROOT/.Download/**
  * Save a _versioned_ copy of the PDSC file in **CMSIS_PACK_ROOT/.Download/**
  * If it's not public (pack is not in **CMSIS_PACK_ROOT/.Web/index.pidx**) then
    * Save an _unversioned_ copy of the PDSC file in **CMSIS_PACK_ROOT/.Local/**
* Rules
  * Adding an existing `Vendor.Pack.x.y.z[.pack|.zip]` should
    * Raise an error
  * Adding newer `Vendor.Pack.x.y.z[.pack|.zip]` should
    * Do all "`cpackget pack add ...`" actions
      * _Note_: as a consequence, the _unversioned_ PDSC file in **CMSIS_PACK_ROOT/.Local/** will be overwritten by the new one
## Removing packs
* Commands
  * `cpackget pack rm [--purge] Vendor.Pack[.x.y.z]`
* Actions
  * Remove all files from **CMSIS_PACK_ROOT/Vendor/Pack/x.y.z/**
  * If `x.y.z` is omitted then
    * Remove **Pack/** folder
  * If **CMSIS_PACK_ROOT/Vendor/Pack/** is empty
    * Remove **Pack/** folder
  * If **CMSIS_PACK_ROOT/Vendor/** is empty
    * Remove **Vendor/** folder
  * If `--purge` is enabled:
    * Remove the copy of the pack from **CMSIS_PACK_ROOT/.Download/**
    * Remove the versioned PDSC file from **CMSIS_PACK_ROOT/.Download/**
      * If `x.y.z` is omitted then
        * Remove all PDSC files that match `"Vendor.Pack.*"`
  * If it's not public (pack not in **CMSIS_PACK_ROOT/.Web/index.pidx**) then
    * Remove the unversioned copy of the PDSC file from **CMSIS_PACK_ROOT/.Local/**
## Adding PDSC
* Commands
  * `cpackget pdsc add /path/to/Vendor.Pack.x.y.z.pdsc`
* Actions
  * Add PDSC entry to **CMSIS_PACK_ROOT/.Local/local_repository.pidx**
    * The URL attribute should be the absolute path of the PDSC file containing file protocol in it ("file://")
* Rules:
  * Raise an error if trying to install same exact PDSC (same path and same PDSC file)
## Remove PDSC
* Commands
  * `cpackget pdsc rm /path/to/Vendor.Pack.x.y.z.pdsc`
* Actions
  * Remove the PDSC entry from **CMSIS_PACK_ROOT/.Local/local_repository.pidx**
## Assumptions

There will be other tools working on **CMSIS_PACK_ROOT** folder, specially synchronizing **CMSIS_PACK_ROOT/.Web/index.pidx** and making sure that all PDSC files in it are present under **CMSIS_PACK_ROOT/.Web/**
