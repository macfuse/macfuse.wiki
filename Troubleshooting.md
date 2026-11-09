## Removed `FSKit` file system extensions are still listed in System Settings

System Settings may continue to list `FSKit` file system extensions after their containing application has been deleted.

### Diagnosis

Compare the extensions listed in System Settings with the installed `FSKit` modules:

```sh
pluginkit -m -A -D -v -p com.apple.fskit.fsmodule
```

If a removed extension is absent from the command's output but still appears in System Settings, the entry is likely stale.

This happens because `FSKit` obtains extension identities from the per-user LaunchServices registration database. Stale LaunchServices records can survive after an extension is removed. `fskit_agent` uses those records to regenerate:

```text
~/Library/Group Containers/group.com.apple.fskit.settings/probeOrder.plist
```

Consequently, deleting or editing `probeOrder.plist` does not resolve the problem permanently. The stale identifiers reappear when `fskit_agent` starts again.

### Resolution

Reset the current user's LaunchServices registration database:

```sh
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -delete
```

Reboot macOS immediately afterward. The `lsregister` help explicitly requires a reboot after deleting the database.

After rebooting, LaunchServices rebuilds its registration database from applications and extensions that are currently available. Extensions whose bundles no longer exist should disappear from System Settings.

Do not run `lsregister` with `sudo`. LaunchServices registration and `FSKit` extension enablement are maintained per user, so the command needs to operate in the affected user's context.

This operation does not uninstall applications or delete documents. It resets LaunchServices' cached catalogue of applications, extensions, document types, URL schemes, and handlers. While that catalogue is rebuilt, application associations and **Open With** lists may temporarily be incomplete.

## `FSKit` file system extensions become unavailable after repeated mounts

Repeated mounts using the `FSKit` backend may eventually fail because macOS can no longer find the macFUSE file system extensions or reports them as disabled. Re-enabling the extensions in System Settings may temporarily restore mounting.

### Diagnosis

Check Console for these messages:

```text
File system extension not found
File system extension not enabled
```

Check whether PlugInKit returns the installed macFUSE extensions:

```sh
pluginkit -m -A -D -vv -p com.apple.fskit.fsmodule
```

If the installed macFUSE extensions are absent, inspect their LaunchServices records:

```sh
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -dump
```

Locate the records for the macFUSE appexes under `/Library/Filesystems/macfuse.fs/Contents/Resources/macfuse.app/Contents/Extensions/`. If they lack a `parent:` entry linking them to `macfuse.app`, LaunchServices has not associated them with their containing app.

This can cause PlugInKit to reject the extensions and macFUSE to register them again on every mount. Repeated registration can leave an extension unavailable or requiring approval.

### Resolution

macFUSE 5.6.0 adds automatic registration of `macfuse.app` with LaunchServices during installation. On earlier releases, register the app manually by running this command once in the affected user's Terminal session:

```sh
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -f \
    /Library/Filesystems/macfuse.fs/Contents/Resources/macfuse.app
```

Do not run the command with `sudo`. Registration needs to update the affected user's LaunchServices database.

Retry mounting the volume. The first mount may register the extensions once more to establish their parent relationships. If an extension requires approval, enable it under **System Settings > General > Login Items & Extensions > File System Extensions** and retry.

Repeat the PlugInKit and LaunchServices checks after mounting. The macFUSE extension records should now have a `parent:` entry, and PlugInKit should return their installed paths with `macfuse.app` as the `Parent Bundle`. On subsequent mounts, the installer should report `already registered` and the extension UUIDs should remain unchanged.

## Still having trouble?

If you are developing a file system, see [[Troubleshooting (Developer)]] for developer-specific issues.

If none of the troubleshooting steps resolve the problem, [open an issue in the macFUSE issue tracker](https://github.com/macfuse/macfuse/issues).
