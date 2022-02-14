# Testing
Running the following command will run `go test` on the cmd and internal sub-modules:
```bash
make test
```
# Building From Source
Running the following command will run `go build` for:
* Linux
	* AMD/Intel 64-bit processors
	* ARM 64-bit processors
	* RISC-V 64-bit processors
* macOS
	* AMD/Intel 64-bit processors
	* ARM 64-bit processors
* Windows
	* AMD/Intel 64-bit processors
	* ARM 64-bit processors

```bash
make build
```

Building from source for an individual operating system is available via:
* Linux
```bash
make linux
```
* macOS
```bash
make mac
```
* Windows
```bash
make windows
```

All binary artificats are stored in the `bin` child directory in the codebase's root directory.

# Packaging
Running the following command will package the program binaries and shell (BASH, ZSH, FISH and PowerShell) completion scripts for:
* Arch Linux Distributions
* macOS
* Windows

```bash
make package
```