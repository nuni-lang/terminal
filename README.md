# nuni/terminal

For programs that a person uses in a terminal: colors, a line that says how far it is, and questions, in [nuni](https://github.com/nuni-lang/nuni).

```sh
nuni add github.com/nuni-lang/terminal
```

```nuni
module Main exposing (main)

import Console
import Duration
import Task exposing (Task)
import Terminal exposing (Text)


type alias Server =
    { name : String, region : String }


main : Task String ()
main =
    do
        Terminal.print (failed "deploy.toml" "no such file")
        upload [ "a.html", "b.html", "c.html" ]
        if Console.errorSize () == Nothing then
            Terminal.print (Terminal.text "Nobody is there to ask")

        else
            deploy [ { name = "web-1", region = "Madrid" }, { name = "web-2", region = "Lima" } ]


failed : String -> String -> Text
failed file reason =
    (Terminal.text "error: " |> Terminal.color Terminal.red |> Terminal.bold) ++ Terminal.text (file ++ ": " ++ reason)


upload : List String -> Task x ()
upload files =
    let
        part n =
            toFloat n / toFloat (List.length files)
    in
    Terminal.withStatus
        (\status ->
            List.indexedMap (\n file -> ( n, file )) files
                |> Task.forEach
                    (\( n, file ) ->
                        do
                            status (Terminal.bar 20 (part n) ++ Terminal.text (" " ++ file))
                            Task.sleep (Duration.milliseconds 200)
                    )
        )


deploy : List Server -> Task String ()
deploy servers =
    (do
        server <- Terminal.choose "Where to?" (\one -> one.name ++ ", " ++ one.region) servers
        sure <- Terminal.confirm ("Replace what runs on " ++ server.name ++ "?")
        if sure then
            Terminal.print (Terminal.text "Done" |> Terminal.color Terminal.green)

        else
            Task.succeed ()
    )
        |> Task.mapError Terminal.errorToString
```

- **Colors** are part of a text and not of the program that prints it: they are left out if the output is no terminal, or `NO_COLOR` is set. What a terminal would obey,
  as in the name of a file, is shown as `\u{1b}`.
- **The status line** stays below all that is printed or logged meanwhile, and is gone at the end.
- **Questions**: `ask`, `confirm`, `choose` and `chooseMany`. In a script or in CI they fail at once and do not wait. However the program ends, the terminal is as before.

It is for lines, and not for programs that fill the screen.

All of it: `nuni doc Terminal`.

## Status

nuni is an alpha version, so both the language and this package may change.

It is under the [MIT licence](LICENSE).
