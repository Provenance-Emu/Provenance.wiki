### Unable to code sign / install to device

- Change the bundle id's of the app targets and extensions.

### Could previously install but can't after changing fork / pulling

- Check the bundle id's haven't been reset to the projects defaults.
- If not, select your team drop down and reselect your team / name. Sometimes XCode gets out of sync with the identity being used after a merge / pull / branch change, especially in the extension targets.

### Unsupported arch

- Probably trying to build for a 32-bit device. Provenance only support 64bit devices at this time.
**Work around**
Only mupen64plus requires 64-bit at this time. You can remove the framework from the apps 'Embed' and 'Link' stages and from the 'Build -> Targets' list in the ' in 'Edit Scheme...' settings.