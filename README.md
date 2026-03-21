# canopy/color-ui

Accessible color picker components for Canopy applications. Provides an area picker, hue/alpha sliders, a color wheel, swatch grid, and a hex/rgb/hsl text field. Each component ships with full ARIA attributes and integrates with `canopy/color` for type-safe color values.

## Features

- **Color area**: 2D saturation/lightness picker with keyboard arrow key support
- **Color sliders**: Hue, saturation, lightness, and alpha sliders
- **Color wheel**: Circular hue picker with central saturation/lightness area
- **Color swatch**: Clickable palette of preset colors
- **Color field**: Text input that accepts hex, rgb(), and hsl() notation
- **Color picker**: Composite component combining area, sliders, and field
- **Full ARIA support**: `role=slider`, `aria-valuemin`, `aria-valuemax`, `aria-valuenow` on all interactive elements
- **Two integration modes**: Full TEA API for reactive apps; `simple` API for standalone use

## Installation

```
canopy install canopy/color-ui
```

## Quick Start

The simplest path is `ColorUi.ColorPicker`, which combines the area, hue slider, and hex field into one component.

```canopy
import ColorUi.ColorPicker as ColorPicker
import Color


type alias Model =
    { pickerState : ColorPicker.State
    , color : Color.Color
    }


type Msg
    = PickerMsg ColorPicker.Msg


init : ( Model, Cmd Msg )
init =
    let
        ( state, cmd ) =
            ColorPicker.init
    in
    ( { pickerState = state
      , color = Color.fromHsl { hue = 0.6, saturation = 0.8, lightness = 0.5 }
      }
    , Cmd.map PickerMsg cmd
    )


update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        PickerMsg pickerMsg ->
            let
                ( newState, cmd, outMsgs ) =
                    ColorPicker.update pickerMsg model.pickerState
            in
            ( { model
                | pickerState = newState
                , color = resolveColor outMsgs model.color
              }
            , Cmd.map PickerMsg cmd
            )


subscriptions : Model -> Sub Msg
subscriptions model =
    ColorPicker.subscriptions model.pickerState
        |> Sub.map PickerMsg


view : Model -> Html Msg
view model =
    ColorPicker.view
        { color = model.color
        , label = "Brand color"
        }
        model.pickerState
        |> Html.map PickerMsg


resolveColor : List ColorPicker.OutMsg -> Color.Color -> Color.Color
resolveColor outMsgs current =
    List.foldl
        (\out acc ->
            case out of
                ColorPicker.ColorChanged color ->
                    color
        )
        current
        outMsgs
```

If you do not need to respond to color changes in your model, use the `simple` API instead:

```canopy
ColorPicker.simple "brand-color" []
```

## Components

### ColorUi.ColorArea

A two-dimensional saturation/lightness picker. The x-axis maps to saturation (0–1) and the y-axis maps to lightness (0–1). The current hue is provided via `Config` and is typically driven by a `ColorUi.ColorSlider` hue slider.

```canopy
ColorUi.ColorArea.init : State
ColorUi.ColorArea.update : Msg -> State -> ( State, Cmd Msg, List OutMsg )
ColorUi.ColorArea.view : Config -> State -> Html Msg
ColorUi.ColorArea.subscriptions : State -> Sub Msg

-- Read current position (0.0–1.0)
ColorUi.ColorArea.xValue : State -> Float   -- saturation
ColorUi.ColorArea.yValue : State -> Float   -- lightness

-- Standalone (no external state management)
ColorUi.ColorArea.simple : String -> List SimpleAttribute -> Html msg
```

`Config` includes `hue : Float` (0–360) so the background gradient reflects the current hue. When composing `ColorArea` with a hue slider, pass the slider's current hue value into the area's `Config` on each render.

### ColorUi.ColorSlider

A single-axis slider for hue, saturation, lightness, or alpha. The axis and visual gradient are determined by `SliderKind`.

```canopy
ColorUi.ColorSlider.init : State
ColorUi.ColorSlider.update : Msg -> State -> ( State, Cmd Msg, List OutMsg )
ColorUi.ColorSlider.view : Config -> State -> Html Msg
ColorUi.ColorSlider.subscriptions : State -> Sub Msg

-- Read value (0.0–1.0, or 0–360 for Hue)
ColorUi.ColorSlider.value : State -> Float

ColorUi.ColorSlider.simple : String -> List SimpleAttribute -> Html msg

type SliderKind
    = Hue
    | Saturation
    | Lightness
    | Alpha
```

### ColorUi.ColorSwatch

A grid of preset color swatches. Clicking or keyboard-activating a swatch emits `SwatchSelected Color`.

```canopy
ColorUi.ColorSwatch.init : State
ColorUi.ColorSwatch.update : Msg -> State -> ( State, Cmd Msg, List OutMsg )
ColorUi.ColorSwatch.view : Config -> State -> Html Msg
ColorUi.ColorSwatch.subscriptions : State -> Sub Msg

ColorUi.ColorSwatch.simple : String -> List SimpleAttribute -> Html msg

type alias Config =
    { swatches : List Color.Color
    , selected : Maybe Color.Color
    , columns : Int
    , label : String
    }

type OutMsg
    = SwatchSelected Color.Color
```

### ColorUi.ColorField

A text input that parses hex (`#rrggbb`, `#rgb`), `rgb()`, and `hsl()` notation. Emits `ColorChanged` only when the input is a valid color.

```canopy
ColorUi.ColorField.init : State
ColorUi.ColorField.update : Msg -> State -> ( State, Cmd Msg, List OutMsg )
ColorUi.ColorField.view : Config -> State -> Html Msg
ColorUi.ColorField.subscriptions : State -> Sub Msg

ColorUi.ColorField.simple : String -> List SimpleAttribute -> Html msg

type OutMsg
    = ColorChanged Color.Color
    | InvalidInput String
```

### ColorUi.ColorWheel

A circular hue picker with a saturation/lightness triangle or square in the centre. Useful when screen space is limited and both dimensions should be visible simultaneously.

```canopy
ColorUi.ColorWheel.init : State
ColorUi.ColorWheel.update : Msg -> State -> ( State, Cmd Msg, List OutMsg )
ColorUi.ColorWheel.view : Config -> State -> Html Msg
ColorUi.ColorWheel.subscriptions : State -> Sub Msg

ColorUi.ColorWheel.simple : String -> List SimpleAttribute -> Html msg

type alias Config =
    { size : Float
    , innerShape : InnerShape
    , label : String
    }

type InnerShape
    = Triangle
    | Square
```

### ColorUi.ColorPicker

Composite component that combines `ColorArea`, a hue `ColorSlider`, an alpha `ColorSlider`, and `ColorField` into a single unit. This is the right choice for most applications.

```canopy
ColorUi.ColorPicker.init : State
ColorUi.ColorPicker.update : Msg -> State -> ( State, Cmd Msg, List OutMsg )
ColorUi.ColorPicker.view : Config -> State -> Html Msg
ColorUi.ColorPicker.subscriptions : State -> Sub Msg

ColorUi.ColorPicker.simple : String -> List SimpleAttribute -> Html msg

type alias Config =
    { color : Color.Color
    , label : String
    , showAlpha : Bool
    }

type OutMsg
    = ColorChanged Color.Color
```

## Types

```canopy
-- Each component has its own opaque State type:
-- ColorArea.State, ColorSlider.State, ColorSwatch.State,
-- ColorField.State, ColorWheel.State, ColorPicker.State

type alias ViewConfig =
    { label : String
    , disabled : Bool
    , readOnly : Bool
    }

-- SimpleAttribute (for the simple API)
type SimpleAttribute
    = DefaultValue Color.Color
    | OnChange (Color.Color -> msg)
    | Disabled
    | Size Float
```

## Integration with canopy/color

All components work in terms of floating-point channel values. To convert between component values and `Color.Color`:

```canopy
import Color

-- Build a Color from component values
Color.fromHsl
    { hue = ColorSlider.value hueState * 360
    , saturation = ColorArea.xValue areaState
    , lightness = ColorArea.yValue areaState
    }

-- Extract values for initialising components
let hsl = Color.toHsl myColor
-- hsl.hue is 0–360, hsl.saturation and hsl.lightness are 0–1
```

When composing multiple components (for example, a separate hue slider feeding into a color area), convert through `Color` at the boundary to keep components decoupled. Do not pass raw float values between components directly.

## The simple API

Every component exposes a `simple` function that manages its own state via a port internally. Use it when you do not need to respond to color changes in your Canopy model.

```canopy
ColorUi.ColorPicker.simple "label-text"
    [ ColorUi.ColorPicker.SimpleAttribute.defaultValue initialColor
    , ColorUi.ColorPicker.SimpleAttribute.onChange ColorPicked
    ]
```

When you do need to react to color changes — updating a preview, validating a form, storing a value — use the full TEA API (`init`, `update`, `view`, `subscriptions`). The `simple` API does not expose `OutMsg` values.

## License

BSD-3-Clause
