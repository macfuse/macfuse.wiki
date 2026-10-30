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

## Still having trouble?

If you are developing a file system, see [[Troubleshooting (Developer)]] for developer-specific issues.

If none of the troubleshooting steps resolve the problem, [open an issue in the macFUSE issue tracker](https://github.com/macfuse/macfuse/issues).
