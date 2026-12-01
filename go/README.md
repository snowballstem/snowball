# Go Target for Snowball

The initial implementation was built as a port of the Rust target language
support.

## Building

To generate the Go stemmers and compile them use:

```
$ make go
```

## Testing

You can test the stemmers on sample vocabularies with:

```
$ make check_go
```

This does not exercise all features of the language.  You can run explicit
tests of language features using:

```
$ make setup_runtime_tests
$ make check_go
$ make clean_runtime_tests
```

The generate Go stemmers were fuzz tested during the initial developement work.
Each ran for 5 minutes and used an initial corpus seeded with 10k words from
the algorithm's snowballstem-data voc.txt file.

## Using the Generated Stemmers

For example, to use the English stemmer:

```
import (
        english "github.com/snowballstem/snowball/go/algorithms/english"
}

env := snowball.NewEnv("")
env.SetCurrent("beautiful")
english.Stem(env)
fmt.Printf("stemmed word is: %s", env.Current())
```

If you are stemming many words you should reuse `env` as shown above.  If you
are stemming a single word, you can set the current string when you create it
with `env:= snowball.NewEnv("beautiful")`, but doing this when stemming many
words is not recommended as the overhead is measurable (stemwords for the arabic
stemmer on the sample vocabulary is about 12% faster if you reuse `env`).

## Tips for working on Snowball's Go support

If you're wanting to do development work on Snowball's Go support, you may want
to run the Snowball compiler by hand.  To do this you would use a command line
like:

```
$ snowball path/to/algorithm.sbl -go -o algorithm
```

### Go specific options

`-Package`/`-P`: the package name used in the generated go file (defaults to `snowball`)

`-goruntime`/`-gor`: the import path used for the Go Snowball runtime (defaults to `github.com/snowballstem/snowball/go`)

Snowball 3.0.1 and earlier supported `-go`/`-gopackage`, but this was just an
alias for `-Package`/`-P` since Snowball 2.0.0.

## Code Organization

`compiler/generator_go.c` has the Go code generation logic

`go/` contains the default Go Snowball runtime support

`go/stemwords` contains the source for a Go version of the stemwords utility

`go/algorithms` location where the makefile generated code will end up
