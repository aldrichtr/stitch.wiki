A profile is a unique configuration for Invoke-Build.  This allows the developer to have multiple "build projects" inside a single "development project", such as a profile to build the module (default) and a profile for building the website associated with the module (e.g. "site")

with these two profiles configured, the developer to call invoke-build with each

```powershell
Invoke-Build -BuildProfile 'default'
```

and

```powershell
Invoke-Build -BuildProfile 'site'
```