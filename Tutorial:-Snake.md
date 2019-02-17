Check out [the demo](https://orasund.github.io/pixelengine/#Snake) and the [source files](https://github.com/Orasund/pixelengine/blob/master/examples/Snake/Main.elm) to follow the tutorial.

## Types
### Direction
```Elm
type Direction
    = Up
    | Down
    | Left
    | Right
```
In order to move the snake, we will need a type to describe the direction.

### Snake
```Elm
type alias Snake =
    ( ( Int, Int ), List ( Int, Int ) )
```
The snake itself has a head as well as additional squares for the body. A main concept of Elm is trying to define your models in such a way that it can not allow impossible states. For example if we had used just a `List (Int,Int)` for the snake, we would always need to also consider the empty list, which can actually never occur.

### State
```Elm
type alias Model =
    { direction : Direction
    , snake : Snake
    , chicken : Maybe ( Int, Int )
    }
```
We will let the player only have control of the direction, the snake looks, the movement will be done with a timer. The chicken is a ``Maybe (Int, Int)` because for a few frames, between it got eaten and a new one is spawned in, it actually does not exist. If we would have just used a `(Int,Int)` it would have also worked, but it might cause some visual glitch.
### Actions
```Elm
type Msg
    = Look Direction
    | PlaceChicken ( Int, Int )
    | Move
    | None
```
Lets ignore the `None` Message,currently its needed whenever one uses Keyboard controlls. In a future update this will be chanced.
Actually there are Three things that can happen in the Game:
* The player changes the direction (`Look`)
* A new chicken gets placed (`PlaceChicken`)
* The snake moves (`Move`)

## Global Variables
```Elm
boardSize : Int
boardSize =
    4
```
The size of the board can be changed

## Init
```Elm
newChicken : List ( Int, Int ) -> Cmd Msg
newChicken occupiedSquares =
    let
        board : Set ( Int, Int )
        board =
            Set.fromList occupiedSquares

        emptySquares : Array ( Int, Int )
        emptySquares =
            List.range 0 (boardSize - 1)
                |> List.map
                    (\x ->
                        List.range 0 (boardSize - 1)
                            |> List.map (\y -> ( x, y ))
                    )
                |> List.concat
                |> List.filter (\pos -> not <| Set.member pos board)
                |> Array.fromList
    in
    Random.generate
        PlaceChicken
        (Random.map
            (\i ->
                emptySquares
                    |> Array.get i
                    |> Maybe.withDefault ( 0, 0 )
            )
            (Random.int 0 ((emptySquares |> Array.length) - 1))
        )
```
If you never have worked with [elm/random](https://package.elm-lang.org/packages/elm/random/latest/) before, this might look very frightening, so here are the functions in detail:
* `Random.generate` - creates a `Cmd msg` what will return a random value, the first argument is the `Msg` the second generates the value
* `Random.int` - represents a random integer
* `Random.map` - explains what will happend with that random value. In our case we will use it to take a random element out of a list.

Now lets look at the remaining code. We first define a `board` as a set of the occupied squares. We use a `Set` because we will have a lot of looking up to do. Next we to exactly that: we check for every place on the board, if its occupied (if its in the set) and only filter those out, that are not. Finally we transform the List into an Array, in order to use the `Array.get` function.

```Elm
init : () -> ( Model, Cmd Msg )
init _ =
    let
        (( head, body ) as snake) =
            ( ( boardSize // 2, boardSize // 2 ), [] )
    in
    ( { direction = Down
      , snake = snake
      , chicken = Nothing
      }
    , newChicken (head :: body)
    )
```

## Update
```Elm
directionToPos : Direction -> ( Int, Int )
directionToPos direction =
    case direction of
        Up ->
            ( 0, -1 )

        Down ->
            ( 0, 1 )

        Left ->
            ( -1, 0 )

        Right ->
            ( 1, 0 )
```
His is a helper function that is again very useful to have.
``` Elm
moveSnake : Direction -> Snake -> Snake
moveSnake direction ( ( posX, posY ) as pos, body ) =
    let
        ( dirX, dirY ) =
            directionToPos direction

        head =
            ( posX + dirX |> modBy boardSize
            , posY + dirY |> modBy boardSize
            )
    in
    ( head
    , if body |> List.member head then
        []

      else
        pos :: body
    )
```
This function move the snake and also takes. Notice how we use `modBy` to state, that it should warp around the board.
``` Elm
update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        Look direction ->
            ( { model | direction = direction }, Cmd.none )

        PlaceChicken pos ->
            ( { model | chicken = Just pos }, Cmd.none )

        Move ->
            let
                ( head, body ) =
                    model.snake |> moveSnake model.direction

                hungryBody : List ( Int, Int )
                hungryBody =
                    body |> List.take ((body |> List.length) - 1)

                defaultCase =
                    ( { model
                        | snake = ( head, hungryBody )
                        , chicken = model.chicken
                      }
                    , Cmd.none
                    )
            in
            case model.chicken of
                Just pos ->
                    if pos == head then
                        -- 🐔👀🐍➡🍗👀🐍
                        ( { model
                            | snake = ( head, body )
                            , chicken = Nothing
                          }
                        , newChicken (head :: body)
                        )

                    else
                        defaultCase

                Nothing ->
                    defaultCase

        None ->
            ( model, Cmd.none )
```
We define the `hungryBody` as the one, that has lost in size, and then we just say: Unless the snake eats the chicken, it will be hungry (uses the `hungryBody`).
## Subscriptions
```Elm
subscriptions : Model -> Sub Msg
subscriptions _ =
    let
        second : Float
        second =
            1000
    in
    Time.every (second * 1) (always Move)
```
This is actually a normal game loop set to one second.
## Controls
``` Elm
controls : Input -> Msg
controls input =
    case input of
        InputUp ->
            Look Up

        InputDown ->
            Look Down

        InputLeft ->
            Look Left

        InputRight ->
            Look Right

        _ ->
            None
```
## View
``` Elm
emptyTile : Tile Msg
emptyTile =
    tile ( 0, 1 )


chickenTile : Tile Msg
chickenTile =
    tile ( 3, 0 )


snakeHeadTile : Direction -> Tile Msg
snakeHeadTile direction =
    tile <|
        case direction of
            Down ->
                ( 1, 0 )

            Up ->
                ( 2, 0 )

            Left ->
                ( 1, 1 )

            Right ->
                ( 2, 1 )


snakeBodyTile : Tile Msg
snakeBodyTile =
    tile ( 3, 1 )
```
``` Elm
viewSnake : Direction -> Snake -> List ( ( Int, Int ), Tile Msg )
viewSnake direction ( ( headX, headY ), body ) =
    ( ( headX + 1, headY + 1 )
    , direction |> snakeHeadTile
    )
        :: (body |> List.map (\( x, y ) -> ( ( x + 1, y + 1 ), snakeBodyTile )))


view : Model -> { title : String, options : Options Msg, body : List (Area Msg) }
view { snake, direction, chicken } =
    let
        tileSize : Int
        tileSize =
            32

        width : Float
        width =
            toFloat <| (boardSize + 2) * tileSize

        tileset : Tileset
        tileset =
            { source = "tileset.png"
            , spriteWidth = tileSize
            , spriteHeight = tileSize
            }

        background : Background
        background =
            Graphics.imageBackground
                { height = width
                , width = width
                , source = "background.png"
                }
    in
    { title = "Snake"
    , options = Graphics.options { width = width, transitionSpeedInSec = 0.2 }
    , body =
        [ Graphics.tiledArea
            { rows = boardSize + 2
            , tileset = tileset
            , background = background
            }
            (List.concat
                [ snake |> viewSnake direction
                , case chicken of
                    Just ( x, y ) ->
                        [ ( ( x + 1, y + 1 ), chickenTile ) ]

                    Nothing ->
                        []
                ]
            )
        ]
    }
```