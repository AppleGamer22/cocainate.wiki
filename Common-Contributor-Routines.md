# Testing
Running the following command will run `go test` on the cmd and internal sub-modules:
```bash
make test
```
# Building From Source
## Development
* Using the following `make` command will save a `cocainate` binary with the last version tag and the latest git commit hash:
```bash
make debug
```

## Release
* Using the following [GoReleaser](https://github.com/goreleaser/goreleaser) command with a version `git` tag and a clean `git` state:
```bash
goreleaser build --rm-dist
```
* All release artificats will stored in the `dist` child directory in the codebase's root directory:
	* compressed package archives with:
		* a `cocainate` binary
		* manual page
		* shell completion scripts
	* checksums
	* change log