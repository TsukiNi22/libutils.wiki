> [!NOTE]
> By default all warning are disable except for the forced one such has missing header file or fatal one

> [!IMPORTANT]
> Any define that you will see unless precised, has a disable version such has `NO_<define>`

All warning can be enable or dissble using the define `_Warning` or `_NoWarning` 

The construction of define for specific warning are such:
```bash
domain warning (group):        <domain_name>_WARNING
esoteric warning (individual): <thing_name>_<domain_name>_WARNING
warning disable:               NO_<warning>
```

There is 3 type of warning
| Groups | Define | Domain |
| ------ | ------ | ------- |
| Deprecated | `DEPRECATED_WARNING` | Effect on deprecated use (only work using the attribute defined in the lib `_deprecated(info)`) |
| Linker | `LINKER_WARNING` | Warning about dependencies for the linker such has `-lssl` for the encryption part |
| Usage | `USAGE_WARNING` | Warning on usage like promise needed for custom things or other |