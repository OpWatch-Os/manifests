# Upstream provenance

`aosp.xml` is derived from the official Android platform manifest at commit
`5bc9a7ce1cd78dd53613bbfd0ebf506e1e4adb0f`, release `android-17.0.0_r1`:

[Original default.xml](https://android.googlesource.com/platform/manifest/+/5bc9a7ce1cd78dd53613bbfd0ebf506e1e4adb0f/default.xml).

The original file has SHA-256
`76ef74339da1e0c973d1ec7cb92045e823223a7724d9aa453b4cab4e246122c4`
and contains 1,087 project entries. Its project definitions, revisions, groups,
linkfiles, copyfiles and other elements are preserved. The only modification
is the AOSP remote fetch URL: `..` becomes
`https://android.googlesource.com`, because this manifest repository is hosted
on GitHub rather than under Google's `platform/` namespace.

`aosp17-project-catalog.json` records public project metadata from that same
manifest. Each downloaded source repository retains its upstream licenses,
copyrights and notices. The license for original OpWatch-Os documentation and
integration manifests does not replace licenses governing upstream files or
grant rights to proprietary Android, Google Wear OS or vendor components.

The OnePlus and Google kernel source origins are listed in
`sources.lock.json`. No upstream copyright or license notice has been removed
from the acquired manifest or from the referenced repositories.
