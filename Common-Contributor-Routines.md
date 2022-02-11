### Testing
Running the following command will run `go test` on the cmd and internal sub-modules:
```bash
make test
```
### Building From Source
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
### Packaging
Running the following command will package the program binaries and shell (BASH, ZSH, FISH and PowerShell) completion scripts for:
* Arch Linux Distributions
* macOS
* Windows

```bash
make package
```