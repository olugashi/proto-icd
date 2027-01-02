# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## 0.6.0 - 2027-01-02

- An ICD no longer contains **Sent by**, **Received by**, **Messages per second**, **Exchange** and **Routing key**. It describes only messages, not the system that uses them. Projects that have these details still open. The tool reports them, and the next save removes them. Programs that read them from the ICD need their own configuration.
- Exported code marks each message that is sent with the comment line `Kind: message`. Proto Monitor needs it to recognize the messages of an ICD.
- The new example `examples/rabbitmq-csharp` sends and receives the messages of an ICD with RabbitMQ. Its package `ProtoIcd.RabbitMq` can be used with any ICD.
- proto-icd also runs on Linux: as a program, in `ProtoIcd-linux-x64.tar.gz`, and as a Docker image, in `ProtoIcd-docker.tar.gz`. Both work without a network. See the [README](https://github.com/olugashi/proto-icd#linux).
- A [beginner's guide](https://github.com/olugashi/proto-icd/blob/main/docs/user-guide/proto-icd-guide.pdf) explains with pictures how to create an ICD, and what every field means.

## 0.5.0 - 2026-12-31

- icd-tools is now called **proto-icd**. The setup file is `ProtoIcd-Setup.exe`, and it replaces an installed icd-tools. Projects, settings and export folders stay as they are. A shortcut that you pinned to the taskbar must be pinned again.
- **New folder** creates a folder while choosing one for an export or a new project.
- Publishing is one step: **Save and publish** saves the changes, publishes the version and creates its documents. **Create documents again** appears only if a file could not be created.
- The example is now a made-up bakery, in `examples/town-bakery`.
- Version 0.4.0 was not published. Its changes are part of this version. See the [changelog](https://github.com/olugashi/proto-icd/blob/main/CHANGELOG.md).

## 0.4.0 - 2026-12-30

- Modules can be collapsed, and the list can show only messages, structures or enums.
- The list of modules and the side panel can be made wider or narrower.
- A double click on the type of a field shows what is inside it, in the new **Type** tab. **Back** returns from a type to the message.
- **← Projects** returns to the start screen. A project can be removed from the list there. Its files are not deleted.
- C# names are shorter: `TownBakery.Common.V1` instead of `TownBakery.Icd.Common.V1`. The NuGet package is called `TownBakery`. Programs that use an earlier export must change their `using` lines.
- Every build of an exported C# project also creates the NuGet package, in the folder `dist`.
- Fixed: no PDF was created on computers where Edge starts itself again and its first process ends at once.

## 0.3.0 - 2026-12-30

- Publishing a version also creates its documents in the folder `documents` of the project: HTML, Word and PDF, one for each module and one for all modules.
- No recommendation appears for an enum whose value 0 is called `NONE`, `NA` or `UNKNOWN`, because these names mean that nothing was set.
- icd-tools does not use Git any more. A project opens from any folder, a new project is created in any folder without a project, and code is exported to any folder. The setup file no longer includes Git.
- The name of a new enum value starts with the name of its enum, such as `UNIT_TYPE_`. The values follow when an enum that is not published gets a new name.
- Messages, structures and enums can be moved to another module by dragging them in the tree. Every field that uses them is updated.
- Existing `.proto` files can be loaded from any folder as new modules.

## 0.2.0 - 2026-12-30

- A new project opens immediately, and gets its own Git repository if its folder is not in one.
- Export of C# and Python projects added.
- Fixed: publishing a project without modules made it impossible to open. It is refused now.
- Fixed: edits made while a save ran were lost. Editing is blocked while publishing or adding a file runs.
- Fixed: saving or exporting failed for a folder path that ends with a separator, or for the root of a drive.
- Fixed: an export into a folder of the project whose name starts with two dots was not refused.
- Fixed: a request with a missing property gave a server error instead of a bad request.
- Fixed: the folder dialog could show the error of an earlier request. A check that the server did not answer is repeated, so that Save becomes available again.

## 0.1.0 - 2026-12-29

First version for trial use. The project format can still change.

- Project format, compatibility rules and architecture proposed.
- Example project added.
- Project loading and the local Git check added.
- Editor, comparison and publishing added.
- Messages and structures are separate.
- Light and dark colours added.
- Setup file for Windows added. It includes Git.
