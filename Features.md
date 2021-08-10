List of all supported features in cpackget

## Adding packs
* Commands
  * `cpackget pack add /path/to/Vendor.Packname.x.y.z[.pack|.zip]`
  * `cpackget pack add https://vend.com/Vendor.Packname.x.y.z[.pack|.zip]`
* Actions
  * If the pack is specified as download link, download the file
  * Save a copy of the pack in **CMSIS_PACK_ROOT/.Download/**
  * Save a _versioned_ copy of the PDSC file in **CMSIS_PACK_ROOT/.Download/**
  * Extract all pack files to **CMSIS_PACK_ROOT/Vendor/Packname/x.y.z/**
  * If the pack is not _public_ (_public_ = pack's pdsc file is not present in **CMSIS_PACK_ROOT/.Web/** directory) then
    * Save an _unversioned_ copy of the PDSC file in **CMSIS_PACK_ROOT/.Local/**
* Rules
  * Adding an existing `Vendor.Packname.x.y.z[.pack|.zip]` should
    * Return an error code (-1) and an output message 'Vendor.Packname.x.y.z is already installed'
  * Adding a newer version of a pack that is not _public_, `Vendor.Packname.x.y.z[.pack|.zip]` should
    * Do all "`cpackget pack add ...`" actions
      * _Note_: as a consequence, the _unversioned_ PDSC file in **CMSIS_PACK_ROOT/.Local/** will be overwritten by the new one
## Removing packs
* Commands
  * `cpackget pack rm [--purge] Vendor.Packname[.x.y.z]`
* Actions
  * Remove the directory and all contained files from **CMSIS_PACK_ROOT/Vendor/Packname/x.y.z/**
  * If `x.y.z` is omitted then
    * Remove **CMSIS_PACK_ROOT/Vendor/Packname/** folder
  * After removing packs remove empty directories
    * If **CMSIS_PACK_ROOT/Vendor/Packname/** is empty, remove **CMSIS_PACK_ROOT/Vendor/Packname/** folder
    * If **CMSIS_PACK_ROOT/Vendor/** is empty, remove **CMSIS_PACK_ROOT/Vendor/** folder
  * If `--purge` is specified:
    * Remove **CMSIS_PACK_ROOT/.Download/Vendor.Packname.x.y.z.pack**
    * Remove **CMSIS_PACK_ROOT/.Download/Vendor.Packname.x.y.z.pdsc**
    * If `x.y.z` is omitted then
        * Remove all Packs and PDSC files that match `"Vendor.Packname.*"`
  * If the pack is not _public_ (Vendor.Packname.pdsc is not present in **CMSIS_PACK_ROOT/.Web/**) then
    * Remove the PDSC Vendor.Packname.pdsc file from **CMSIS_PACK_ROOT/.Local/**
## Adding PDSC
* Commands
  * `cpackget pdsc add /path/to/Vendor.Packname.pdsc`
* Actions
  * Add PDSC entry to **CMSIS_PACK_ROOT/.Local/local_repository.pidx**
    * The URL attribute should be the absolute path of the PDSC file containing file protocol in it ("file://")
    * The version should be extracted from the top `<release>` tag in the PDSC file
* Rules:
  * Adding an existing `Vendor.Packname.pdsc` that contains a version previously present in **CMSIS_PACK_ROOT/.Local/local_repository.pidx** should
    * Return an error code (-1) and an output message 'Vendor.Packname.x.y.z is already installed'
## Remove PDSC
* Commands
  * `cpackget pdsc rm Vendor.Packname[.x.y.z]`
* Actions
  * Remove the corresponding PDSC entry from **CMSIS_PACK_ROOT/.Local/local_repository.pidx** file
* Rules
  * If `x.y.z` is omitted then
    * Remove all tags from that pack in **CMSIS_PACK_ROOT/.Local/local_repository.pidx**
## Assumptions
The update of the public package index file **CMSIS_PACK_ROOT/.Web/index.pidx** as well as all PDSC files contained in the **CMSIS_PACK_ROOT/.Web/** directory is handled by another tool.
