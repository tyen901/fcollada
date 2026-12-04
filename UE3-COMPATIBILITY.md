# FCollada for the UE3 engine

This branch is based on the full FCollada FREE 3.05B source maintained by
[rdb at commit `343096d926113ad94aebf1a58d3327bcc5ca631c`](https://github.com/rdb/fcollada/tree/343096d926113ad94aebf1a58d3327bcc5ca631c).
The engine originally pinned the GitHub archive at SHA-256
`c8ba8243646376a9aed2edf6b526e89f60bc29cfca3774833cad213aa7377e65`.
The upstream source and notices remain intact, including
[`FCollada/Pre-requisites and License.rtf`](FCollada/Pre-requisites%20and%20License.rtf)
and the original file headers for Feeling Software, Sony Computer Entertainment
America, and Autodesk Media Entertainment.

UE3 previously applied these compatibility changes at configure time in
`ThirdParty/UnrealEd/FCollada/CMakeLists.txt` (engine revision
`c6cfeeae9925cfd24af50e949dc3d22d8b885b04`). The engine now has source files
it can compile directly: the libxml2 2.15.4 build uses the public XML APIs
with external entities and network access disabled, the built-in XML archive
is registered without scanning for installed add-ins, the skin reader checks
its inputs, and explicit templates are emitted by their defining translation
units. The engine owns the static target and libxml2 configuration. Do not
use the bundled legacy XML library or the upstream shared-library recipe for
that target.
