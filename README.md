# canopy/color-ui

Accessible, headless color picker components for Canopy applications: a 2D color area, channel sliders, a hue wheel, a swatch, and a text field that accepts any CSS color. Every component ships with ARIA attributes and keyboard support, renders through functions you supply (so you own the markup and styling), and uses `canopy/color` for all color math and parsing.

## Features

- **Color area** (`ColorUi.ColorArea`): 2D picker for any two channels (typically saturation × lightness), arrow keys on both axes, mouse drag
- **Color slider** (`ColorUi.ColorSlider`): one channel (red, green, blue, alpha, hue, saturation or lightness), arrow keys, Home/End, mouse drag, gradient track
- **Color wheel** (`ColorUi.ColorWheel`): circular hue picker (0–360°), arrow keys, mouse drag
- **Color swatch** (`ColorUi.ColorSwatch`): a stateless preview tile (`role="img"` with an `aria-label`)
- **Color field** (`ColorUi.ColorField`): text input that accepts every CSS color (hex with or without `#`, `rgb()`/`rgba()`, `hsl()`/`hsla()` in legacy or modern syntax, named colors, `transparent`) and displays it as hex, rgb or hsl
- **Color picker** (`ColorUi.ColorPicker`): area + hue slider + optional alpha slider + swatch + optional field, emitting one `ColorChanged`
- **ARIA**: `role="slider"` with `aria-valuemin`/`aria-valuemax`/`aria-valuenow` on every interactive control
- **Two APIs**: the full TEA API (`init`, `update`, `view`, `subscriptions` with a `Config` and a render-function `ViewConfig`), and a `simple` builder with default renderers

## Installation

```
canopy install canopy/color-ui
```

## Colors

Components take and emit `ColorUi.Internal.Channel.Color`, which is canopy/color's `Color.Rgba` record (`red`, `green`, `blue`, `alpha`, all 0.0–1.0). Convert with `Color.toRgba` / `Color.fromRgba` (see [Integration with canopy/color](#integration-with-canopycolor)).

## Quick Start

`ColorUi.ColorPicker` is the right choice for most applications. Keep its `State` in your model, route its `Msg` through `update`, and subscribe so dragging works. `simple` + `simpleOnMsg` renders it with the default renderers; use `view` with your own `ViewConfig` to control the markup.

```canopy
import Color
import ColorUi.ColorPicker as ColorPicker
import Html exposing (Html)


type alias Model =
    { picker : ColorPicker.State
    , color : Color.Color
    }


type Msg
    = PickerMsg ColorPicker.Msg


pickerConfig : ColorPicker.Config
pickerConfig =
    { id = "brand-color", showAlpha = True, showField = True }


init : Model
init =
    let
        start =
            Color.hslDeg 216 0.8 0.5
    in
    { picker = ColorPicker.init { color = Color.toRgba start }
    , color = start
    }


update : Msg -> Model -> Model
update msg model =
    case msg of
        PickerMsg pickerMsg ->
            let
                ( picker, outMsg ) =
                    ColorPicker.update pickerConfig pickerMsg model.picker
            in
            case outMsg of
                Just (ColorPicker.ColorChanged rgba) ->
                    { model | picker = picker, color = Color.fromRgba rgba }

                Nothing ->
                    { model | picker = picker }


subscriptions : Model -> Sub Msg
subscriptions model =
    ColorPicker.subscriptions pickerConfig PickerMsg model.picker


view : Model -> Html Msg
view model =
    ColorPicker.simple pickerConfig.id
        [ ColorPicker.simpleOnMsg PickerMsg
        , ColorPicker.simpleShowAlpha pickerConfig.showAlpha
        , ColorPicker.simpleShowField pickerConfig.showField
        ]
        model.picker
```

This example is compiled and exercised by `tests/Test/Readme.can`.

Without `simpleOnMsg`, `simple` renders a static (non-interactive) picker for the given state:

```canopy
ColorPicker.simple "brand-color" [] (ColorPicker.init { color = Color.toRgba Color.black })
```

## Components

All interactive components follow the same shape:

```canopy
init : { ... } -> State
update : Config -> Msg -> State -> ( State, Maybe OutMsg )
view : Config -> ViewConfig msg -> State -> Html msg
```

`Config` describes the component (id, channel, current color, disabled, size); `ViewConfig msg` holds `toMsg` and the render functions, which receive the ARIA/event attributes to spread onto your elements.

### ColorUi.ColorArea

A 2D picker for two channels. The background gradient is derived from `color`.

```canopy
init : { xValue : Float, yValue : Float } -> State
update : Config -> Msg -> State -> ( State, Maybe OutMsg )
view : Config -> ViewConfig msg -> State -> Html msg
subscriptions : Config -> (Msg -> msg) -> State -> Sub msg

xValue : State -> Float
yValue : State -> Float
isDragging : State -> Bool

type alias Config =
    { id : String
    , xChannel : Channel
    , yChannel : Channel
    , color : Color
    , disabled : Bool
    , areaWidth : Float
    , areaHeight : Float
    }

type alias ViewConfig msg =
    { toMsg : Msg -> msg
    , renderArea : List (Html.Attribute msg) -> Html msg -> Html msg
    , renderThumb : List (Html.Attribute msg) -> Html msg
    }

type OutMsg
    = PositionChanged { x : Float, y : Float }

-- Builder: id, x channel, y channel
simple : String -> Channel -> Channel -> List (SimpleAttribute msg) -> State -> Html msg
simpleColor : Color -> SimpleAttribute msg
simpleOnMsg : (Msg -> msg) -> SimpleAttribute msg
simpleDisabled : SimpleAttribute msg
simpleRenderArea : (List (Html.Attribute msg) -> Html msg -> Html msg) -> SimpleAttribute msg
simpleRenderThumb : (List (Html.Attribute msg) -> Html msg) -> SimpleAttribute msg
simpleHtmlAttributes : List (Html.Attribute msg) -> SimpleAttribute msg
```

`Channel` is `ColorUi.Internal.Channel.Channel`: `Red | Green | Blue | Alpha | Hue | Saturation | Lightness`. Values use that channel's range (`Channel.channelRange`): 0.0–1.0, except `Hue`, which is 0.0–360.0.

### ColorUi.ColorSlider

A single-channel slider with a gradient track.

```canopy
init : { channelValue : Float } -> State
update : Config -> Msg -> State -> ( State, Maybe OutMsg )
view : Config -> ViewConfig msg -> State -> Html msg
subscriptions : Config -> State -> Sub Msg   -- map it: Sub.map toMsg

channelValue : State -> Float
isDragging : State -> Bool

type alias Config =
    { id : String
    , channel : Channel
    , color : Color
    , disabled : Bool
    , trackWidth : Float
    }

type alias ViewConfig msg =
    { toMsg : Msg -> msg
    , renderTrack : { gradient : String } -> List (Html.Attribute msg) -> Html msg
    , renderThumb : { value : Float, percent : Float } -> List (Html.Attribute msg) -> Html msg
    }

type OutMsg
    = ValueChanged Float

-- Builder: id, channel
simple : String -> Channel -> List (SimpleAttribute msg) -> State -> Html msg
simpleColor, simpleOnMsg, simpleDisabled, simpleHtmlAttributes
simpleRenderTrack : ({ gradient : String } -> List (Html.Attribute msg) -> Html msg) -> SimpleAttribute msg
simpleRenderThumb : ({ value : Float, percent : Float } -> List (Html.Attribute msg) -> Html msg) -> SimpleAttribute msg
```

### ColorUi.ColorWheel

A circular hue picker. Arrow keys step 1°.

```canopy
init : { hue : Float } -> State     -- degrees, 0–360
update : Config -> Msg -> State -> ( State, Maybe OutMsg )
view : Config -> ViewConfig msg -> State -> Html msg
subscriptions : Config -> (Msg -> msg) -> State -> Sub msg

hue : State -> Float
isDragging : State -> Bool

type alias Config =
    { id : String
    , color : Color
    , disabled : Bool
    , wheelSize : Float
    }

type alias ViewConfig msg =
    { toMsg : Msg -> msg
    , renderWheel : List (Html.Attribute msg) -> Html msg -> Html msg
    , renderThumb : List (Html.Attribute msg) -> Html msg
    }

type OutMsg
    = HueChanged Float

-- Builder: id
simple : String -> List (SimpleAttribute msg) -> State -> Html msg
simpleColor, simpleOnMsg, simpleDisabled, simpleHtmlAttributes
simpleRenderWheel : (List (Html.Attribute msg) -> Html msg -> Html msg) -> SimpleAttribute msg
simpleRenderThumb : (List (Html.Attribute msg) -> Html msg) -> SimpleAttribute msg
```

### ColorUi.ColorSwatch

A stateless color tile with `role="img"` and an `aria-label`. There is no `State`, `update` or `OutMsg`.

```canopy
view : { color : Color, label : String } -> List (Html.Attribute msg) -> Html msg

-- Builder: accessible label (defaults to a black swatch)
simple : String -> List (SimpleAttribute msg) -> Html msg
simpleColor : Color -> SimpleAttribute msg
simpleHtmlAttributes : List (Html.Attribute msg) -> SimpleAttribute msg
```

### ColorUi.ColorField

A labelled text input. On Enter or blur the text is parsed with canopy/color's `Color.Names.fromCssString` (falling back to `Color.fromHex` for hex without `#`), so any CSS color is accepted in every format: `#0f0`, `00ff00`, `rgb(0 255 0 / 50%)`, `rgba(0, 255, 0, .5)`, `hsl(120deg 100% 50%)`, `lime`, `transparent`. A valid value is re-displayed in the field's `ColorFormat`; Escape restores the current color.

```canopy
init : { color : Color, format : ColorFormat } -> State
update : Config -> Msg -> State -> ( State, Maybe OutMsg )
view : Config -> ViewConfig msg -> State -> Html msg

inputValue : State -> String
isEditing : State -> Bool

type ColorFormat
    = Hex     -- "#00ff00", or "#00ff0080" when translucent
    | Rgb     -- "rgb(0, 255, 0)", or "rgba(0, 255, 0, 0.5)"
    | Hsl     -- "hsl(120, 100%, 50%)", or "hsla(120, 100%, 50%, 0.5)"

type alias Config =
    { id : String
    , label : String
    , color : Color
    , format : ColorFormat
    }

type alias ViewConfig msg =
    { toMsg : Msg -> msg
    , renderInput : List (Html.Attribute msg) -> Html msg
    , renderPreview : Maybe (Color -> List (Html.Attribute msg) -> Html msg)
    }

type OutMsg
    = ColorChanged Color      -- Enter or blur with a valid color
    | InputInvalid String     -- Enter with text that is not a color

-- Builder: id, label
simple : String -> String -> List (SimpleAttribute msg) -> State -> Html msg
simpleColor, simpleOnMsg, simpleHtmlAttributes
simpleFormat : ColorFormat -> SimpleAttribute msg
simpleRenderInput : (List (Html.Attribute msg) -> Html msg) -> SimpleAttribute msg
simpleRenderPreview : (Color -> List (Html.Attribute msg) -> Html msg) -> SimpleAttribute msg
```

Blurring with invalid text silently restores the current color (no `InputInvalid`).

### ColorUi.ColorPicker

The composite: a saturation × lightness `ColorArea`, a hue `ColorSlider`, an optional alpha `ColorSlider`, a `ColorSwatch` preview and an optional hex `ColorField`. Child messages are routed internally and surface as one `ColorChanged`.

```canopy
init : { color : Color } -> State
update : Config -> Msg -> State -> ( State, Maybe OutMsg )
view : Config -> ViewConfig msg -> State -> Html msg
subscriptions : Config -> (Msg -> msg) -> State -> Sub msg

color : State -> Color
areaState : State -> ColorArea.State
hueSliderState : State -> ColorSlider.State
alphaSliderState : State -> ColorSlider.State
fieldState : State -> ColorField.State

type alias Config =
    { id : String         -- children get "<id>-area", "<id>-hue", "<id>-alpha", "<id>-field"
    , showAlpha : Bool
    , showField : Bool
    }

type alias ViewConfig msg =
    { toMsg : Msg -> msg
    , renderContainer : List (Html.Attribute msg) -> List (Html msg) -> Html msg
    , renderArea : List (Html.Attribute msg) -> Html msg -> Html msg
    , renderHueSlider : { gradient : String } -> List (Html.Attribute msg) -> Html msg
    , renderAlphaSlider : { gradient : String } -> List (Html.Attribute msg) -> Html msg
    , renderSwatch : { color : Color } -> List (Html.Attribute msg) -> Html msg
    , renderField : List (Html.Attribute msg) -> Html msg
    }

type Msg
    = AreaMsg ColorArea.Msg
    | HueSliderMsg ColorSlider.Msg
    | AlphaSliderMsg ColorSlider.Msg
    | FieldMsg ColorField.Msg
    | SetColor Color          -- send this to set the color from outside

type OutMsg
    = ColorChanged Color

-- Builder: id (showAlpha and showField default to True)
simple : String -> List (SimpleAttribute msg) -> State -> Html msg
simpleShowAlpha : Bool -> SimpleAttribute msg
simpleShowField : Bool -> SimpleAttribute msg
simpleColor : Color -> SimpleAttribute msg
simpleOnMsg : (Msg -> msg) -> SimpleAttribute msg
simpleHtmlAttributes : List (Html.Attribute msg) -> SimpleAttribute msg
```

## Integration with canopy/color

color-ui depends on `canopy/color` and uses it for all color math (RGB/HSL
conversion, hex parsing and formatting, CSS strings). There is one
implementation of each algorithm, in `canopy/color`.

The color value the components take and emit (`ColorUi.Internal.Channel.Color`)
is a type alias for canopy/color's `Color.Rgba` record (channels 0.0–1.0), so
converting to and from the opaque `Color.Color` is one call each way:

```canopy
import Color

-- Color.Color -> value for a component Config / init
Color.toRgba myColor

-- ColorChanged rgba -> Color.Color for your model
Color.fromRgba rgba
```

Units differ in one place: color-ui's `HslColor` and the `Hue` channel use
**degrees (0–360)**, while canopy/color's `Hsla` uses **turns (0.0–1.0)**.
`Channel.rgbToHsl` / `Channel.hslToRgb` convert at the boundary; use
`Color.hslDeg` when building a `Color.Color` from a degree value.

## The simple API

Every component has a `simple` function plus `simple*` attribute builders. `simple` takes the positional arguments listed above (always the id first, except `ColorSwatch.simple`, which takes the label), a list of attributes, and the component `State` (except `ColorSwatch`, which is stateless). It does not keep any state of its own:

- with `simpleOnMsg toMsg` it renders the full interactive `view` with default renderers; you still store the `State`, call `update` and wire `subscriptions`, exactly as in the Quick Start
- without `simpleOnMsg` it renders a static, non-interactive version of the given state

```canopy
ColorUi.ColorSlider.simple "opacity" Channel.Alpha
    [ ColorUi.ColorSlider.simpleColor model.color
    , ColorUi.ColorSlider.simpleOnMsg OpacityMsg
    ]
    model.opacitySlider
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

BSD-3-Clause
