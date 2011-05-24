# Usage and Options

[[Overview]]

Basic usage and options. Generally speaking, you just apply ImageMapster to a jQuery object containing images. They must be associated with an imagemap via the `usemap` attribute. ImageMapster can support multiple simultaneous image maps. If you apply it to a jQuery object with several images, they will all use the same options provided. 

## Usage

**mapster**: Bind to all selected images.

    $('img').mapster(options);

**select**: Cause an area to become "selected"

    $('area').mapster('select');

Programatically select elements from the image map. The programmatic selection/deselection methods will not honor the staticState property.

**deselect**: Cause an area to become "selected"

    $('area').mapster('deselect');

**set**: select or deselect an element

    $('area').mapster('set',selected);
    ---    
    selected: true | false

Select or deselect alements from jQuery objects wrapping "area" tags on the map based on truthiness of selected.

    $('img').mapster('set',selected,key);
    ---
    selected: true | false
    key: string or comma-separated strings

Select or deselect alements in the mapster bound to the image using a key (as identified with option *listKey*)

**get**: get keys for all selected areas

    $('img').mapster('get');
    $('img).mapster('get',key);
    ---
    key: string of a single mapKey 

When no "key" parameter is included, returns a comma-separated list of keys representing the areas currently selected. If specified, returns true or false indicating whether the area specified is selected.

**unbind**: unbind ImageMapster from an image

    $('img').mapster('unbind');

Removes the ImageMapster binding from an image and restores it to its original state. All visible elements (selections, tooltips) will be removed.

    $('img').mapster('unbind',preserveState);
    ---
    preserveState: true | false

If the optional "preserveState" parameter is true, the selection overlay and any active tooltips will be preserved. Tooltips can still be dismissed by a user click, but once unbound, the selection states can no longer be controlled either by the user or programatically.

_Notes:_ When a mapster is first bound, several things happen. A `div` element is created which wraps the image. Its background is set to the image source, and the original image is set invisible. Additionally, two (or three, if using `altImage`) canvases are created (for HTML5 browsers), or a single SVG element is created for Internet Explorer. Finally, profile information about each bound image map is stored in memory. Finally, event handlers are bound to the image map.

The "unbind" method cleans up these resources: it removes the wrapper, restores the image to its original visibility state, and releases internal resources. When using 'preserveState', the internal resources are cleaned up and event handling is disabled, but HTML elements are _not_ released. If a new mapster is bound to the same image, these will be properly released before the new mapster is created.

**rebind**: rebind ImageMapster with new options

    $('img').mapster('rebind',options);

This will refresh the options applied to the current map, and refresh state information to reflect new area-specific options.

**options**: get or set active options

    $('img').mapster('options');
    $('img').mapster('options',options);

When called without the "options" parameter, returns an object with all active options. When the parameter is included, the active options are updated for the imagemap, and any area options are merged with existing area options. Unlike "rebind", this will not rebind or reapply any options, but only update the state. This may affect future actions, but it will not change any existing state information.

## Options

Options can be assigned when creating a mapster in the usual jQuery plugin fashion as an object with each property representing an option name and value. Some options can also be applied on a per-element basis (if it makes sense), e.g. any rendering options, *selected*, *staticState*, *toolTip*. To apply options to an area, pass them as an array of objects in the *areas* option, with a property called *key* that identifies the area for which these options should apply. The value of *key* should match one of the *keyValues* from the areas. For example, if two-letter state codes are used as keys, the following would cause Texas and Alabama to be selected initially:
    
    $('#some_img').mapster({
        ... options ...,
        areas:  [{
               key: "TX", 
               toolTip: "Don't mess with Texas",
               selected: true
            },
            { 
               key: "AL",
               selected: true
            }]
    });

*How to use this section*

Each option is shown in the following format:

    optionName: defaultValue | other | values

That is, the first value shown is the default, and any other possible values are shown. If only specific values are permitted, then those values will be explicitly listed separated by a bar `|`. If any value of a particular type, e.g. `string` is allowed, then the type will be shown.

###Area highlight/selection rendering options

The options below control the way highlighted areas are rendered. Each can be applied globally to the map, or to each element, using the `areas` option to pass area-specific options. These options apply to either *highlighted* or *selected* areas. Highlighting occurs when the mouse enters an area on the image map. Selection occurs when an area is clicked, and selection is enabled. These options will be applied to both situations if present in the root of the options object. They can also be applied to one or the other situations specifically using the `render_highlight` and `render_select` options. For example:

    options={
        stroke: true,
        fillColor: '222222',
        render_highlight: {
            fillOpacity: 0.2
        },
        render_select: {
            fillOpacity: 0.8
        }
    }

The options for `stroke` and `fillColor` would be applied to both highlighting and selecting, but different fill opacities would apply to the two different situations. The options which apply are:

    fill: true | false

Areas should be flood-filled when moused over or highlighted.

    fillColor: '000000'

The color used for flood fill.

    fillOpacity: 0.2

The opacity of the fill.

    altImage: 'url/to/image'

An alternate image identified by the parameter will be used to highlight areas. When this option is present, this supercedes the "fill" option, and each area will be filled using the exact same area from the alternate image. The alternate image should be exactly the same size as the primary image to which the mapster is bound. Alternate images can be used for either render, select, or both, and when used for both, it is possible to have two alternate images. That is, you may use a different image for both highlighting and selection.

When a mapster is initially bound, the alternate images are preloaded to ensure that the effects are not slow. Depending on the size of the images and whether or not the user's browser has cached them, this could take a few seconds. The image map will not respond until the loading has completed. You can use the `onConfigured` event to take action when binding has fully finished. For example, if the delay seems significant in some situation, you could superimpose an ajax loader image over the map to indicate that the page is still loading when first binding, and clear it using this event.

   altImageOpacity: 0.2

The opacity of the alternate image. This permits the underlying image and the alternate images to be blended for a highlight or selection effect, if desired.

    stroke: true

Areas should be outlined when moused over or highlighted.

    strokeColor: 'ff0000'

The color of the outline.

    strokeOpacity: 1

The opacity of the outline.

    strokeWidth: 1

The width of the outline.

    fade: true

Use a fade effect when highlighting areas on mouseover. NOTE: This effect does not use jQuery UI. Planned enhancements in the near future include integration with jQuery UI effects.

**altImage**: an image to use as the source of the mouseover and highlight effect.

    altImage: url string

When specified, the mapster will highlight areas using the image data obtained from the same area in an alternate image, instead of using an opacity effect. This feature is currently only available in browsers with HTML5 canvas support (excluding IE9 at present). This will be part of 1.0.11 which is unreleased as of this time, but is available through the source repository. If this feature is enabled when an unsupported browser is used, it will fall back to the normal highlight method. 

In implementation this feature still uses opacity effects to fade in and out and distinguish selected from highlighted areas. Because the settings that are likely to be used when using this option instead of the normal highlighting method are different, and this effect is not supported universally, alternative options are used to tell mapster how to render these effects. This ensures that you can still control the default effect independently.

    altImageFill: true,
    altImageStroke: false,
    altImageOpacity: 0.7

At this time, these are the only options that can be specified independently from the normal highlighting options. This will likely be updated to include all options before release. All other effect options will be shared by both highlight rendering methods.

###Area selection state options

The following options determine behavior for areas.

**isSelectable**: the map or an area on the map can be selected (or deselected).

    isSelectable: true | false

When true, the image map will function like a multiple-select menu. Users can click any area to select or deselect it. When applied to the entire map, it determines whether or not the click-selection functionality is enabled. When applied to an area, it determines whether that individual area (or group) can be selected. By default, the map and all areas are selectable.

**isDeselectable**: the map or area on the map can be deselected.

    isDeselectable: true | false

Normally true, this option can be used to prevent users from unselecting items once they have been selected. When combined with `singleSelect`, the effect is that one and only one option can be selected at any given time. Users cannot deselect the active option. This provides a menu-like functionality. It is possible for zero items to be selected if this is the default state (or the only selected item is deselected programatically).

**singleSelect**: only one area can be selected at a time

    singleSelect: false | true

When true, only one or zero areas can be selected at any given time. If an area is selected and the user selects another area, the previously selected area will become deselected.  Unlike "staticState", this property cannot be overridden by setting areas programatically, only one (or zero) areas can ever be selected when this option is true.

**staticState**: the map or area is permanently in a selected or deselected state.

    staticState: null | true | false

When true or false, the map or area to which this option applies will be permanently selected or deselected. Typically this is more useful applied to individual areas that you want to exclude from the interactive part of the map.

*staticState* forces an area to be always selected or deselected. If set, this will supercede *isSelectable*. Something with a *staticState* will always be in that state and it cannot be changed by the user. Note that when setting states programatically, this option will not be honored; it only affects user interaction.

**selected**: initial selection state of an area.

    selected: false | true

The area in question is selected. To set default selections when creating a new mapster, use this option for a specific area (see above).

###Area grouping and metadata options

**mapKey**: an attribute identifying each imagemap area. 

    mapKey: 'title' | string | null

Each `area` tag in the image map should be identified with this attribute. Any areas that share the same value will be considered part of a group, and acted on simultaneously. If any member of a group is selected or highlighted, then all members will be. If you don't want this functionality, ensure each key is unique. Any `area` tags that are missing this attribute will be excluded from the image map entirely. (This is functionally identical to setting `staticState=false`.

If no `mapKey` is provided, then each area will be treated individually. Furthermore, if not provided, ImageMapster will assign an attribute called *mapster_id* to each area in order to facilitate referencing internal data associated with each area. If a `mapKey` is provided, no changes will be made to the markup.

**mapValue**: an attribute on each `area` tag containing additional descriptive information about an area.

    mapValue: 'text' | string | null

This option is applicable only when using *onGetList*. When set, the data provided to the callback function will include this text for each group. This can be used to simplify building a list with associated information, without having to match against another resource. It also ties this information to the image map itself. It is not required to use this option when using `onGetList`.

If there are grouped areas (areas with the same key) then the value from the first one found with data in this attribute will be used.

###External list options

**boundList**: a jQuery object whose elements are bound to the map.

    boundList: null | jQuery-object
    
boundList can be any list of objects. To be bound to the map, they must contain an attribute whose name is identified by the option *listKey*, and whose value matches the value in an area tag's *mapKey* attribute. If more than one element in the list has the same value, the action will affect all matching elements.

**listKey**: an attribute on items in a *boundList* that corresponds to the value of the *mapKey* attributes.

    listKey: 'value' | string

This is used to synchronize the actions on the imagemap with the actions on a boundList. Each value should match a value from the imageMap *mapKey* tag. Any item in the boundList with missing or mismatched data will be ignored.

**listSelectedAttribute**: attribute to set or remove when an area is selected or deselected

    listSelectedAttribute: 'selected' | null

If boundList is present, when a map area is selected, set or remove this attribute on the list element that matches that area based on their respective keys.

**listSelectedClass**: a class to add or remove when an area is selected or deselected

    listSelectedClass: null | string

If a `boundList` is present, when a map area is selected, this class is added or removed from the corresponding list element. This can be used to easily create any kind of associated action when areas on the map are changed.

###Tooltip options

**showToolTip**: enable tooltips for rollovers

    showToolTip: false | true

When `showToolTip` is true, mapster will look for a property called `toolTip` in the `areas` option for a an area. If present, a tool tip dialog will be shown on mouseover for that area. It will automatically be closed according to the behavior specified by `toolTipClose`. This option does not apply at the item level, but rather enables tooltips for the entire map. At the item level, only the presence of tooltip data is necessary for a tooltip to appear.

**toolTipContainer**: HTML describing the popup that will be created for tooltips.

    toolTipContainer: '<div ... ></div>' | html string | jQuery object

A basic div is included as the default tooltip container. This can be replaced with anything.

When tooltips are rendered, the code attempts to determine the best place for it. It will try to position it in near the top-left part of the area, and continue to try other corners in order to render it within the confines of the container where the image map resides.

**toolTip**: tool tip data for an area

    toolTip: 'text' | jQuery object

When this area-specific option is present and showToolTips = true, a *toolTipContainer* will be created this will be inserted into it, either as inner text (if only text as passed) or as HTML if a jQuery object is passed. In order to pass anything other than plain text using this option you _must_ use a jQuery object. Any string will be treated as plain text (and special characters rendered correctly).

**toolTipClose**: specify the behavior that causes a toolTip to close.

    toolTipClose: ['area-mouseout'] | string array with one or more of 'area-mouseout', 'tooltip-click' | null

At the present time there are two options available: `area-mouseout` and `tooltip-click`. The former is the default, and causes the tooltip to disappear when the user moves their mouse out of the area that activated it. `tooltip-click` will cause the tooltip to remain active until it is clicked. 

If any behavior option is used, any active tooltip will disappear when a new one is created. Setting this option to an empty array will result in tooltips never closing, however, it could be handled manually:

**toolTipShow**: callback when a toolTip is created

    toolTipShow: null | function

This will call a function when a tooltip is shown, with the following data:

    function toolTopShowHandler(area,obj) {
         obj = {
                target: area,
                areaTarget: $(area),
                areaOptions: { area_options },
                key: "area_key",
                selected: true | false
         };
    } 

This can be used to control tooltip closing behavior directly, if desired.

###Callbacks and events

**onConfigured**: a callback when the mapster has finished initial configuration

    onConfigured(success): null | function
    --
    this: mapster bound image
    success: true or false

This event is fired when the mapster configuration completes. When control execution continues after a first-time bind operation, the mapster is not guaranteed to be configured, because images are loaded asynchronously by web browsers. If a mapster is bound to an image that is not yet loaded, it will attempt to rebind every 200 milliseconds. This event will be fired when it is eventually successful, or the length of time specified by `configTimeout` is exceeded (default of ten seconds).

The `altImage` option will also increase the time needed to configure, because the alternate image is loaded by the client at configure time to ensure it is available immediately when needed.

**onClick**: a callback when an area is clicked. 

    onClick(data): null | function
 
This event occurs when the usual `click` event happens, but includes data from the mapster about the area:

    function clickHandler(data) {
        //this = area element clicked
        //data = {
            e: jQuery eventObject
            listTarget: matching $(item) from boundList
            areaTarget: matching $(area)
            areaOptions: options active for this area
            key: mapKey for this area
            selected: whether or not item is now selected 
        };
    }

This can be used to perform additional actions on a click without binding another event and having to obtain information manually.

**onGetList**: a callback on mapster initialization that provides summary data about the image map, and expects a jQuery list to be returned.

    onGetList: null | function

This callback allows you to dynamically provide a boundList based on summary data from the imagemap itself, rather than providing the list up front. The event passes an array of all the unique keys and values found in the areas. The client should return a jQuery object containing all the elements that make up the bound list, the same as if it was assigned manually. Typical function structure is as follows:

    function getListHandler(data) {
        for (var i=0;i<data.length;i++) {
            element = ... // create an HTML element using data.key & data.value 
            myListContainer.append(element);
        }
        // do not return the container - only the actual elements that make up the list
        return myListContainer.children();
    }

**sortList**: sort the values before calling *onGetList*

    sortList: false | 'asc' | 'desc'

If a non-false value or "asc" is passed, the list will be sorted in ascending order by the area value from *mapValue*. If "desc" is passed, the list will be sorted in descending order.
