# Tic Tac Toe Tutorial
Check out [the demo](https://orasund.github.io/pixelengine/TicTacToe/) and the [source files](https://github.com/Orasund/pixelengine/blob/master/examples/TicTacToe/Main.elm) to follow the tutorial.

## Types
### Players
```elm
type Mark
    = Nought
    | Cross
```
In Tic Tac Toe we have two players: one is playing _Noughts_, the other _Crosses_.

![Noughts and Crosses](https://orasund.github.io/pixelengine/tictactoe1.png "Noughts and Crosses")

### Board
```elm
type alias Grid =
    Dict ( Int, Int ) Mark
```
The board is a 3x3 `Grid`. The "elm" way would be to introduce a new type. (checkout [Making impossible states impossible by Richard Feldman](https://www.youtube.com/watch?v=IcgmSRJHu_8))
```elm
type Thirds
    = First
    | Second
    | Thrids

toInt : Thrids -> Int
toInt thrids =
    case thrids of
        First ->
            0
        Second ->
            1
        Thirds ->
            2

type alias Grid =
    Dict ( Int, Int ) Mark
```
But this just complicates things. We will not use it in our code.

### State
```elm
type alias Model =
    { grid : Grid
    , nextMark : Mark
    }
```
The state of an ongoing Tic Tac Toe-game consists of two things: The board(`grid`) and the current player(`nextMark`).

![Model](https://orasund.github.io/pixelengine/tictactoe2.png "Model")

**Note:**  
Think of the `Model` as the state of the game. In Elm the convention is to name it `Model`, but for games this term might be confusing.
### Actions
What are the things a user should be able to do?
* We want to be able to place a mark. (`PlaceMark (x,y)`)
* Once the game is over we want to be able to `reset` the game.

Additionally, we need a "Do Nothing" `Msg`. This is because the `PixelEngine`-package also listens to keyboard, and for this tutorial we dont want a key press to do anything.
```elm
type Msg
    = PlaceMark ( Int, Int )
    | Reset
    | None --having a "Do nothing" `Msg` is often quite a cheap fix.
```
## Initial State
```elm
newGame : Model
newGame =
    { grid = Dict.empty
    , nextMark = Cross
    }


init : () -> ( Model, Cmd Msg )
init _ =
    ( newGame
    , Cmd.none
    )
```
Normally you will want a way to restart the game (for example after the game was lost), so it good to define a starting state `newGame` that is separate to your `init` function.

## Update
```elm
flip : Mark -> Mark
flip mark =
    case mark of
        Nought ->
            Cross

        Cross ->
            Nought


update : Msg -> Model -> ( Model, Cmd Msg )
update msg ({ grid, nextMark } as model) =
    let
        defaultCase : ( Model, Cmd Msg )
        defaultCase =
            ( model, Cmd.none )
    in
    case msg of
        PlaceMark ( x, y ) ->
            if x >= 0 && x < 3 && y >= 0 && y < 3 then
                case grid |> Dict.get ( x, y ) of
                    Nothing ->
                        ( { grid = grid |> Dict.insert ( x, y ) nextMark
                          , nextMark = flip nextMark
                          }
                        , Cmd.none
                        )

                    Just _ ->
                        defaultCase

            else
                {- It is not a good coding practice to have dead branches like
                   this one, but fixing it would blow up this short example.
                   Check out https://www.youtube.com/watch?v=IcgmSRJHu_8 why
                   impossible states are bad.
                -}
                defaultCase

        Reset ->
            ( newGame, Cmd.none )

        None ->
            {- This fires whenever a Keyboard input was made. In our case we
               just ignore it.
            -}
            defaultCase
```
## View
### Tiles
```elm
none : ( Int, Int ) -> Tile Msg
none pos =
    tile ( 0, 0 )
        |> Tile.withAttributes [ Tile.onClick (PlaceMark pos) ]

nought : Tile Msg
nought =
    tile ( 0, 1 )

cross : Tile Msg
cross =
    tile ( 1, 1 )

reset : Tile Msg
reset =
    tile ( 1, 0 ) |> Tile.withAttributes [ Tile.onClick Reset ]

getTile : ( Int, Int ) -> Grid -> Tile Msg
getTile ( x, y ) grid =
    case grid |> Dict.get ( x, y ) of
        Just Nought ->
            nought

        Just Cross ->
            cross

        Nothing ->
            none ( x, y )
```
For our game we use four Tiles:
* Empty Cell
* Cell filled with a nought
* Cell filled with a cross
* Restart button

![Tileset](https://orasund.github.io/pixelengine/tictactoe3.png "Tileset")

**Note:**  
Everything that is clickable needs to be a `Tile`. That's why the restart button is a `Tile` as well.

## Drawing The Screen
```elm
foldOverGrid : { width : Int, height : Int } -> (( Int, Int ) -> a) -> List a
foldOverGrid { width, height } function =
    List.range 0 (width - 1)
        |> List.foldl
            (\x list ->
                List.range 0 (height - 1)
                    |> List.foldl
                        (\y -> List.append [ function ( x, y ) ])
                        list
            )
            []
```
With the way how we implemented the grid, its now important that we do draw every element of the 3x3 _grid_.
For this I have created a `foldOverGrid` function that can be used in similar projects as well.

![The Grid](https://orasund.github.io/pixelengine/tictactoe4.png "The Grid")

```elm
view : Model -> { title : String, options : Options Msg, body : List (Area Msg) }
view { grid } =
    let
        tileSize : Int
        tileSize =
            16

        windowWidth : Int
        windowWidth =
            5

        width : Float
        width =
            toFloat <| windowWidth * tileSize

        tileset : Tileset
        tileset =
            { source = "tileset.png"
            , spriteWidth = tileSize
            , spriteHeight = tileSize
            }

        background : Background
        background =
            Graphics.imageBackground
                { height = 80
                , width = 80
                , source = "background.png"
                }
    in
    { title = "Tic Tac Toe"
    , options = Graphics.options { width = width, transitionSpeedInSec = 0.2 }
    , body =
        [ Graphics.tiledArea
            { rows = 5
            , tileset = tileset
            , background = background
            }
            (foldOverGrid
                { width = 3, height = 3 }
                (\(( x, y ) as pos) ->
                    ( ( 1 + x, 1 + y )
                    , grid |> getTile pos
                    )
                )
                |> List.append
                    [ ( ( 2, 0 ), reset ) ]
            )
        ]
    }
```