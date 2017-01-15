## Portable PDB re-writing
Right now, PPDB re-writing is not supported, as Mono.Cecil doesn't allow time stamp editing. As soon as [the issue is fixed](https://github.com/jbevain/cecil/issues/318), PPDB re-writing will be supported if the following conditions are respected:

If using a `.csproj`, change the `DebugType` of the created assembly to `portable`.  
If using `project.json`, change `buildOptions.debugType` to `portable`.

For more informations, see [this page](https://github.com/OmniSharp/omnisharp-vscode/wiki/Portable-PDBs).