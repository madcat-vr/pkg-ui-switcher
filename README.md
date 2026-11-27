# UI Switcher

UI Switcher (`com.madcat-vr.ui-switcher`) lets you build different uGUI layouts for different screen orientations and device sizes in the same scene, without duplicating UI hierarchies or writing layout code.

Add a *switcher* component next to a standard UI component. The switcher keeps a separate copy of that component's settings for each **state**, such as Portrait or Landscape. In the editor, it records your edits into the state that is currently active. At runtime, it applies the matching state automatically whenever the screen changes.

- **Unity:** 2021.3 or newer
- **Dependencies:** `com.unity.ugui`

## States

Each switcher has a **States Set** field that picks which states it tracks:

| States Set | States |
|---|---|
| `PortraitLandscape` | Portrait, Landscape |
| `PhoneTablet` | Phone, Tablet |
| `PortraitLandscapePhoneTablet` | Portrait Phone, Landscape Phone, Portrait Tablet, Landscape Tablet |

The active state is worked out from the screen:

- **Orientation:** landscape when the width is greater than the height.
- **Phone or tablet, in the editor:** taken from the Game view's aspect ratio. Ratios below 1.35 (for example 4:3) count as tablet; wider ones count as phone.
- **Phone or tablet, in builds:** taken from the physical screen diagonal (`Screen.dpi`). 6.5 inches or more counts as tablet.

If you change a switcher's States Set, the data you already recorded carries over. For example, switching from `PortraitLandscape` to `PortraitLandscapePhoneTablet` copies Portrait into both Portrait Phone and Portrait Tablet. New switchers start with the States Set you used most recently.

## Available switchers

| Component | Requires | Settings it stores per state |
|---|---|---|
| `RectTransformSwitcher` | RectTransform | anchored position (incl. Z), anchors, pivot, rotation, scale, size delta |
| `RectTransformParentSwitcher` | RectTransform | everything above, plus parent and sibling index |
| `TransformSwitcher` | Transform | local position, rotation, scale |
| `TransformParentSwitcher` | Transform | everything above, plus parent and sibling index |
| `CanvasScalerSwitcher` | CanvasScaler | reference resolution, match width/height |
| `LayoutElementSwitcher` | LayoutElement | ignore layout, min / preferred / flexible width and height |
| `ContentSizeFitterSwitcher` | ContentSizeFitter | horizontal and vertical fit |
| `AspectRatioFitterSwitcher` | AspectRatioFitter | aspect mode, aspect ratio |
| `GridLayoutGroupSwitcher` | GridLayoutGroup | padding, cell size, spacing, start corner/axis, child alignment, constraint and count |
| `HorizontalLayoutGroupSwitcher` | HorizontalLayoutGroup | padding, spacing, child alignment, child control / force expand |
| `VerticalLayoutGroupSwitcher` | VerticalLayoutGroup | padding, spacing, child alignment, child control / force expand |
| `ScrollRectSwitcher` | ScrollRect | content, viewport, scrollbars, horizontal/vertical, movement type, elasticity, inertia, deceleration, sensitivity |
| `ImageSwitcher` | Image | sprite, color, material, raycast target |
| `TextSwitcher` | Text (legacy uGUI) | text, font, style, size, line spacing, rich text, alignment, overflow, best fit, color, material, raycast target |

Switchers sit **next to** the component they control; they don't replace it. Each one requires its target component and allows one switcher of that type per GameObject.

## Usage

1. **Add a switcher.** Select a UI object and add the matching switcher component, for example `RectTransformSwitcher` on a panel or `GridLayoutGroupSwitcher` on a grid.
2. **Pick a States Set** in the switcher's inspector.
3. **Set up the first state.** Set the Game view to a resolution for that state, for example 1080×1920 for Portrait. The switcher's inspector shows a row of state labels, with the active one highlighted in green. Edit the target component as usual; the switcher saves your edits into the active state.
4. **Set up the other states.** Change the Game view resolution or aspect, for example to 1920×1080 for Landscape. The switcher loads that state's saved values (a state with nothing saved yet keeps the current values). Edit the component again for this state.
5. **Play or build.** At runtime, switchers watch the screen and apply the matching state whenever the orientation or device type changes.

Tips:

- Edits are recorded only in Edit mode. Changes you make in Play mode are not saved into any state.
- Until you edit a state at least once, it has no saved data, and switching to it leaves the component unchanged.
- Put a `CanvasScalerSwitcher` on the root Canvas to use a different reference resolution or match mode for each orientation.

### Moving elements between parents

Use `RectTransformParentSwitcher` (or `TransformParentSwitcher` for non-UI objects) to move an element under a different parent for each state. For example, a sidebar menu in landscape can become a bottom bar in portrait. Drag the object to its parent for each state in the Hierarchy while that state is active.

The switcher also saves the element's sibling index. When elements move into a parent, they're placed back in the saved order relative to the other switcher-controlled children. This keeps layout groups ordered correctly after a switch.

## Input System helper

`InputSystemSelector` is a small helper for EventSystem objects that carry both a `StandaloneInputModule` and an `InputSystemUIInputModule`. On `Awake`, it removes whichever module doesn't match the project's active input handling. This lets one prefab or sample scene work with either the old Input Manager or the new Input System. It only takes effect when the `com.unity.inputsystem` package is installed.

## Samples

Import **Examples** from the package's Samples section in the Package Manager. The scenes are:

- `ExampleCommon`: basic RectTransform, Image and layout switching
- `ExampleGrid`: GridLayoutGroup changes per orientation
- `ExampleRectTransformAndText`: per-state positioning and text
- `ExampleScrollRect`: horizontal vs. vertical scroll views
- `ExampleParentSwitch`: moving elements between parents
- `OrderPreservation`: sibling order kept across parent switches

Open a scene and change the Game view aspect to see the layouts switch.

## Scripting

All types are in the `MadCat.UiSwitcher` namespace.

Every switcher derives from `MadCat.UiSwitcher.Switcher`, which exposes:

- `CurrentStatesSet`: the selected `StatesSet`.
- `CurrentStateId`: the ID of the active state, such as `"Portrait"` or `"LandscapeTablet"`.

`MadCat.UiSwitcher.OrientationChangeHandler` provides the same detection the switchers use: `IsLandscape`, `IsPortrait`, `IsTablet`, `IsPhone`, and `GetCurrentStateId(StatesSet)`.

To support another component, subclass `Switcher` and implement `States`, `AddState`, `Write` (copy the component's values into the current state), `Use` (apply the current state to the component) and `CopyStateData`.
