Welcome to the MusicBrainz wiki!

## Migration to v3

Version 3 removes all code that was marked obsolete in previous versions, specifically the static API and configuration. You should now use the [MusicBrainzClient](https://github.com/avatar29A/MusicBrainz/blob/master/src/Hqub.MusicBrainz/MusicBrainzClient.cs) class instead. Take a look at the examples!

Additionally, the `.API` suffix was removed from the assembly and all namespaces. Fix the namespace change by removing the `.API` suffix in your using statements, for example `using Hqub.MusicBrainz.API` now becomes `using Hqub.MusicBrainz`. The name change of the assembly should be automatically picked up if you are using Nuget to manage package dependencies. Otherwise, you will have to manually fix the reference in your project files.

## Examples

1. Example: [Artists](https://github.com/avatar29A/MusicBrainz/wiki/Example-1-Artists)
2. Example: [Releases](https://github.com/avatar29A/MusicBrainz/wiki/Example-2-Releases)
3. Example: [Release-Groups](https://github.com/avatar29A/MusicBrainz/wiki/Example-3-Release-Groups)
4. Example: [Recordings](https://github.com/avatar29A/MusicBrainz/wiki/Example-4-Recordings)
5. Example: [Browse Release-Groups](https://github.com/avatar29A/MusicBrainz/wiki/Example-5-Browse-Release-Groups)
6. Example: [Fluent API](https://github.com/avatar29A/MusicBrainz/wiki/Example-6-Fluent-API)
