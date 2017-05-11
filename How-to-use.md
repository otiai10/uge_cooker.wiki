# Basic Usage

```sh
uge_cooker -r recipe.json -E env.json
```

# Tail mode

to follow tails of logs in current directory (where recipe.json is placed)

```sh
uge_cooker -t .
```

# Options

| option | value | description |
|:-------:|:-------:|:-----------:|
| -t,--tail | **required, if provided** | Execute `tail -f logs/**/*/*` to follow logs, would abort any options else |
| -r,--recipe | **required, if provided** | Recipe json file path, which specifies operation details, must be `.json` |
| -E,--env    | optional default ` ` | Specify env json file path, which specifies env vars, must be `.json` if provided |
| -v,--verbose | optional, no value | Turn on verbose logs of what commands are exactly executed |