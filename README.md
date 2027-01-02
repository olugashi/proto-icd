# proto-icd

A local, offline editor for Interface Control Documents (ICDs) that are stored as Protocol Buffers.

[Project site](https://olugashi.github.io/proto-icd/)

System engineers define messages in tables. The tool writes clean `.proto` files, one per module, and blocks changes that would break existing consumers.

> **Status: early development.** The current version is for trial use, and the file format can still change.

## Why

- Writing `.proto` by hand requires syntax knowledge that many system engineers do not have or need.
- An ICD needs more than types: units, ranges, and which messages are sent.
- Reordering or deleting a field must never silently change the wire format.

## What it does

| Capability | Included |
| --- | --- |
| Edit modules, messages, fields and enums in a table | First release |
| Read and write `.proto` files (proto3) | First release |
| Lock published field numbers and reserve deleted ones | First release |
| Compare with the last published version | First release |
| Create HTML, Word and PDF documents of each published version | First release |
| Commit, branch, merge or push | No, use Git |
| Export projects that build a NuGet package (C#) or a wheel (Python) | First release |
| Generate code for other languages | Later. Until then, use `protoc` or `buf` |

## How it works

A project is a folder with an `icd.json` file and a `proto/` directory. The `.proto` files are the source of truth. There is no database and no network access.

See [`examples/town-bakery`](examples/town-bakery) for a complete project, and [`examples/rabbitmq-csharp`](examples/rabbitmq-csharp) for C# programs that send and receive its messages with RabbitMQ.

## Download

[Download the setup file for Windows](https://github.com/olugashi/proto-icd/releases/latest/download/ProtoIcd-Setup.exe). It contains everything, and needs no administrator rights and no network. All versions are on the [releases page](https://github.com/olugashi/proto-icd/releases).

The file is not signed, so Windows can show a warning.

Since version 0.6.0, each release also has two files for Linux (x64). They contain everything too, and need no network.

### Linux

Unpack the file and start the program. It opens the browser.

```sh
tar -xzf ProtoIcd-linux-x64.tar.gz
./ProtoIcd/ProtoIcd
```

PDF files need Microsoft Edge, Google Chrome or Chromium. Without one, the HTML and Word files are still created. To update, replace the folder `ProtoIcd`.

### Docker

Get [`docker-compose.yml`](docker-compose.yml), and create the folder for your projects next to it. The image contains a browser for the PDF files.

```sh
docker load -i ProtoIcd-docker.tar.gz
mkdir -p projects
docker compose up -d --no-build
```

Open <http://localhost:8080>. In the program, the folder is called `/projects`, and only files in it stay. Export into it too. If `id -u` does not show 1000, set your number in `docker-compose.yml`. Only this computer can open the program, because it has no login.

With the source code, `docker compose up -d --build` builds the image.

## Build and run

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download) and [Node.js 22](https://nodejs.org/). Then run:

```sh
node build/get-tools.mjs
cd src/icd-ui
npm ci
npm run build
cd ../..
dotnet run --project src/Icd.Host
```

The browser opens. Open the folder of a project, such as a copy of `examples/town-bakery`, or create a new project in an empty folder.

### Test

```sh
dotnet test proto-icd.slnx
npm test --prefix src/icd-ui
```

### Package

The version is in `Directory.Build.props`. To publish it, describe it in `CHANGELOG.md`, and start the **Release** workflow on the Actions page. It runs all checks, and creates the Git tag and the release with the files for Windows, Linux and Docker.

```sh
node build/package.mjs win-x64
```

This creates `artifacts/ProtoIcd` with the program and `buf`. CI turns it into one setup file, `ProtoIcd-Setup-<version>.exe`, with [Inno Setup](https://jrsoftware.org/isinfo.php), and tests it. With `linux-x64`, it creates the program for Linux, and CI packs and tests it together with the Docker image (`tests/check-linux.sh`).

Users copy the setup file to a Windows computer and start it. They need no .NET, no administrator rights and no network. The file is not signed, so Windows can show a warning.

## Documentation

- **[Beginner's guide (PDF)](docs/user-guide/proto-icd-guide.pdf)**: create an ICD step by step, with pictures
- [Architecture](docs/architecture.md)
- [Project format](docs/project-format.md)
- [Compatibility rules](docs/compatibility.md)
- [Requirements](docs/requirements.md)
- [UX guidelines](docs/ux/guidelines.md)
- [Roadmap](docs/roadmap.md)
- [Development process](docs/development-process.md)
- [Design decisions](docs/decisions/README.md)

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

[Apache License 2.0](LICENSE). Releases contain [third-party software](THIRD_PARTY_NOTICES.md).
