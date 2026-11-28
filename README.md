# FileReaderWriter

A small Go example that appends a timestamped message to `example.txt`, then reads and prints the file.

## Requirements

- Go 1.21.6 or later

## Run

From the repository root:

```sh
git clone https://github.com/CodeDriveRepeat/golangfilereaderwriter.git
cd golangfilereaderwriter
go run ./cmd/app
```

Each run appends to the tracked `example.txt` file. To build a binary instead:

```sh
go build -o filereaderwriter ./cmd/app
./filereaderwriter
```

On Windows, run `filereaderwriter.exe`.

## Test

```sh
go test ./...
```

## Project layout

- `cmd/app/main.go`: executable entry point
- `internal/reader`: reads the example file
- `internal/writer`: creates or appends to the file
- `internal/utils`: shared error helpers
- `example.txt`: output file modified by the program

## License

MIT. See [LICENSE](LICENSE).

[View this repository on GitDiagram](https://gitdiagram.com/CodeDriveRepeat/golangfilereaderwriter)
