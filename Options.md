# Usage and Options

[[Overview]]

Basic usage and options. Generally speaking, you just apply ImageMapster to a jQuery object containing images. They must be associated with an imagemap via the `usemap` attribute. ImageMapster can support multiple simultaneous image maps. If you apply it to a jQuery object with several images, they will all use the same options provided. 

## Usage

**mapster**: Bind to all selected images.

    $('img').mapster(options);

All images in the jQuery object will be bound. The specific example above will attempt to bind to all images present on the page. Each image must be bound to an image map identified with the `usemap` attribute. If there is no `usemap` attribute, or it does not refer to a valid `map`, then the image will be ignored. Therefore you can use this syntax to activate all imagemaps on a page. Because pages often contain many images, though, it will be faster to select just the image you are targeting using a more specific selector.

Images are often not completely loaded when script execution begins. ImageMapster will ensure that all images are loaded before it permits interaction from the client.  If an alternate image is specified, this will also be preloaded.

Because images are loaded asynchronously, code execution will often return to your script before the ImageMapster is available. If you apply other methods to it (such as selecting or deselecting areas), these commands will be queued until the image has been loaded, and then executed automatically. So you don't need to worry about using callbacks for initial configuration. You can assign a function to a callback when configuration is complete if needed to perform other setup activities on the page.

## Methods

Any non-image elements in the jQuery object will be ignored.

**select**: Cause an area to become "selected"

    $('area').mapster('select');

Programatically select elements from the image map. The programmatic selection/deselection methods will not honor the staticState property.

**deselect**: Cause an area to become "selected"

    $('area').mapster('deselect');

**set**: select or deselect an element

    $('area').mapster('set',selected);
    $('img').mapster('set',selected,key);
    ---    
    selected: bool _whether the area should be selected or deselected_

Select or deselect alements from jQuery objects wrapping "area" tags on the map based on truthiness of selected. If the area represents a bound area on the imagemap, it will be selected or deselected. The method can be called from an AREA, or from a bound image, passing a specific key as a 2nd parameter

**highlight**: highlight, clear, or return highlight state

    
    $('img').mapster('highlight')        --> returns map key of current highlighted area or null
    $('img').mapster('highlight',"key")  --> highlight area identified by "key"
    $('img').mapster('highlight',false)  --> remove highlight
    $('area').mapster('highlight');      --> highlight 'area'

This method is used to control or obtain the current highlight state. Setting the highlight does not mimic a mouseover, rather, it only sets the highlight. Events and tooltips will not be activated. Even using these methods, it is not possible to highlight more than one area at a time. If another area is highlighted programatically, any existing highlight will be removed. 

Once set this way, the highlight will be removed when any user-event that would normally cause a highlight to be removed occurs (e.g. moving the mouse into any area), or it is removed programatically.

**get**: get keys for all selected areas

    $('img').mapster('get');
    $('img).mapster('get',key);
    ---
    key: string _a single mapKey identifying an area or area group_

When no "key" parameter is included, returns a comma-separated list of keys representing the areas currently selected. If specified, returns true or false indicating whether the area specified is selected.

**unbind**: unbind ImageMapster from an image

    $('img').mapster('unbind');

Removes the ImageMapster binding from an image and restores it to its original state. All visible elements (selections, tooltips) will be removed.

    $('img').mapster('unbind',preserveState);
    ---
    preserveState: bool _preserve the current state when unbinding including tooltips and selection overlay_

If the optional "preserveState" parameter is true, the selection overlay and any active tooltips will be preserved. Tooltips can still be dismissed by a user click, but once unbound, the selection states can no longer be controlled either by the user or programatically. To remove them, the actual DOM elements must be removed.

_Notes:_ When a mapster is first bound, several things happen. A `div` element is created which wraps the image. Its background is set to the image source, and the original image is set invisible. Additionally, two (or three, if using `altImage`) canvases are created (for HTML5 browsers), or a single SVG element is created for Internet Explorer. Finally, profile information about each bound image map is stored in memory. Finally, event handlers are bound to the image map.

The "unbind" method cleans up these resources: it removes the wrapper, restores the image to its original visibility state, and releases internal resources. When using 'preserveState', the internal resources are cleaned up and event handling is disabled, but HTML elements are _not_ released. If a new mapster is bound to the same image, these will be properly released before the new mapster is created.

**snapshot**: take a "snapshot" of the current selection state, and reset ImageMapster

This option is similar to unbind with preserveState. After a snapshot, any active selections will still appear as they did at the time of the snapshot, but they are no longer part of the ImageMapster. This is useful for configuring an initial state, or creating complex representations that may not be easily accomplished with area configuration options.

For example, you could bind in image with a specific set of options; programatically select some areas; and take a snapshot; then set new options that cause a different rendering mode. This way you could have certain areas appear differently from the selection highlight, but be "highlighted again" using the new rendering options. Any effects in place at the time of the snapshot essentially become part of the image and are not affected by future operations.

**resize**: change the size of the image and map

    $('img').mapster('resize',width,height,duration);
    ---
    image: new width of the image  OR
    height: new height of the image
    duration: 0 | milliseconds (to animate the resizing)
    
This will resize the image map to the dimensions specified. Not that *either* width or height should be passed, and the other will be calculated in the same aspect ratio as the original image. If you pass both, the results will not be good. (Though I intend to allow scaling without constraining proportions, it will be difficult to make work for certain shapes (e.g. circle), but right now it will simply scale the imagemap incorrectly if you do this). 

This method will recalculate and re-render the entire imagemap, so it will work exactly the same under the new sizing scheme. When the image is unbound, the imagemap will be restored to its original condition.

When using HTML5 canvases, any existing selections, etc. will be preserved during the animation. VML data cannot be resized dynamically, however, so in IE<9 the selections will be erased, then redrawn when the animation is complete.

**rebind**: rebind ImageMapster with new options

    $('img').mapster('rebind',options);
    ---
    options: object _a JavaScript object containing ImageMapster options_

**set_options**: set active options

    $('img').mapster('set_options',options);
    ---
    options: object _a JavaScript object containing only options to be updated_

When called without the "options" parameter, returns an object with all active options. When the parameter is included, the active options are updated for the imagemap, and any area options are merged with existing area options. Unlike "rebind", this will not rebind or reapply any options, but only update the state. This may affect future actions, but it will not change any existing state information.

**get_options**: get active options

    $('img').mapster('get_options');
    $('img').mapster('get_options',key);
    $('img').mapster('get_options',key,effective);
    ---
    key: string _a single mapKey _
    effective: bool _when true, returns effective rather than assigned options_

When called with no parameters, returns the options that the mapster was configured using. When called with a single `key` it returns the area-specific options assigned to that area. The final parameter `effective` determines whether the actual options in effect for this area, or the specific options assigned are returned.

Areas inherit the global options assigned, but can be overridden by area-specific options. The "effective" options contain all options including those that are inherited, as well as any specifically assigned to the area.

**tooltip**: show/hide tooltips from code

    $('area').mapster('tooltip')        --> activate tooltip bound to the applied area
    $('img').mapster('tooltip',"key")   --> activate tooltip for area identified by "key"
    $('img').mapster('tooltip');        --> remove active tooltip

This method can be used to manipulate tooltips from code. If the global `showToolTip` option is false, these methods will still work, so you have the ability to control tooltips bound to areas completely using your own logic, if desired. These methods can also be used to have better control over events needed to close the tooltip, e.g. you could have no tooltip closing event, but add a "close" button to your contianer that will cause the tooltip to close when clicked.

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

    mapKey: '' | string 

If specified, this refers to an attribute on the `area` tags that will be used to group them logically. Any areas containing the same `mapKey` will be considered part of a group, and rendered together when any of these areas is activated. If you don't want this functionality, ensure each key is unique. When `mapKey` is omitted, then each area is considered to be independent from the other and no grouping is applied.

When `mapKey` is present, any `area` tags that are missing this attribute will be excluded from the image map entirely. This is functionally identical to setting `staticState=false` for these areas, except they will be inaccessible through the API.

It is recommended to use the legal tag `title` as the map key. Sometimes, though, you may not wish to use `title` because some browsers will show this value when hovering. You can use any other attribute you want, legal or not, but you can maintain HTML5 compliance by using tags that start with "data-", for example, `data-mapkey`.

You can specify more than one value in the `mapKey` attribute. This will cause an area to be a member of more than one group. The area may have different options in the context of each group. When the area is physically moused over, the first key listed will identify group that's effective for that action. 

**mapValue**: an attribute on each `area` tag containing additional descriptive information about an area.

    mapValue: '' | string | null

This option is applicable only when using *onGetList*. When set, the data provided to the callback function will include the value of this attribute for each group. This can be used to simplify building a list with associated information, without having to match against another resource. It also ties this information to the image map itself. It is not required to use this option when using `onGetList`.

For example, you could set `mapValue: 'data-statename'` to an imagemap of the united states, and add an attribute to your areas that provided the full name of each state, e.g. `data-statename="Alaska"`. This text would be included in the `onGetList` callback, and so you could use it to construct an external list of states.

If there are grouped areas (areas with the same key), then the value from the first area found with data in this attribute will be used.

**includeKeys**: when rendering an area or area group, also render the group (or groups) specified

    includeKeys: '' | 'group1,group2,...'          

This is an area-specific option that allows you to create supergroups. A supergroup is a collection of groups that will all be highlighted simultaneously, but only when the area that defines the supergroup is moused over or activated through code.

When the area for which this option has been set is activated, all the areas specified in the `includeKeys` list will also be rendered. This is a one-way relationship. Defining a supergroup in an area causes all the other groups to be highlighted, but not the other way around. 

A typical use of this is to define areas that you want to be highlighted when the mouse enters some specific area, but that you do not want to be highlighted on their own if the target area is moused over. This could be a hidden menu, for example: you want the menu to display when the hotspot is moused over, but when it's hidden, mousing over the menu area itself should have no effect.

**isMask**: the area is a mask rather than a highlighted area. 

    isMask: false | true                   

Normally, every area in an imagemap is an active area, and would be highlighted when moused over (unless its behavior was otherwise specified with `staticState`)> The `isMask` option allows you to identify an area as being a mask. When a mask is part of an area group, the masked area will be specifically excluded from the rendering of a highlight or selected state.

This is usually used in conjunction, or instead of, the `nohref` attribute of the area tag. When `nohref` is specified on an area tag, that area is specifically excluded from the hotspot of any area that encompasses it. It will not respond to mouse events, and will not be highlighted. This can be used to create "holes" in hotspots. By default, ImageMapster will treat any area with `nohref` or no `href` tag as masks, the same as if this option had been applied.

Sometimes you won't be able to use `nohref` to identify something as a mask, for example, if you intend to re-use an area has both a mask, and an independent hotspot. This would be typical if you wanted to a selectable area that was completely included within another selectable area, but functioned independently, such as concentric circles. In this case, you would need to identify the inner circle as both a mask, and a hotspot. The `nohref` attribute would make it not act as a hotspot, and only function as a mask. You couldn't also select the inner area. You can solve this problem by including the inner circle in two different groups - one group which is a mask for the main area, and another which is an independent selectable area. You can specify different options for each group, so even though it's just one area, it can function as two completely independent ones. 

For example, the markup for two concentric circles, both of which are selectable, might look like:

    <area shape="circle" group="outer-circle" coords="100,81,59" href="#">
    <area shape="circle" group="inner-circle,outer-circle-mask" coords="101,81,36" href="#">

the ImageMapster options would be:

    {
        areas: [
            { key: "outer-circle",
              includeKeys: "outer-circle-mask"   // causes the mask to be included when this area is highlighted
            },
            {
                key: "outer-circle-mask",
                isMask: true                     // causes the inner circle to be treated as a mask, but only
                                                 // in the context of the "outer-circle-mask" group
            }
            // no special options needed for "inner-circle" - we want it to be treated normally on mouseover
        ];
    }

Please go to the [shapes example]<http://www.outsharked.com/imagemapster/test/shapes.html> to see this in action.

There may also be situations where you do not want an area marked with `nohref` to be treated as a mask. For example, given "area1" and "area2," you may want to create a configuration where mousing over "area1" causes both "area1" and "area2" to be highlighted, but "area2" should not be highlighted on its own when it is moused over. In this situation, you'll need to use "nohref" to prevent the hover behavior for the area, but you still want it to be treated normally when it's rendered as a result of mousing over "area1."  You can accomplish this using the `noHrefIsMask` global option, below.

Generally, masked areas will appear as a window to the underlying image. If stroke is in effect, the stroke will be rendered for the mask as well as the areas, to create both inner and outer borders. You can always specifically enable or disable this, or any other effect, for any area as desired.

**noHrefIsMask**: Treat areas containing the `onhref` attribute (or missing the `href` attribute) as masks. This is true by default.

    noHrefIsMask: true | false                  

Set this to "false" to disable automatic masking of these areas. You can control them explicitly by creating independent groups for areas you wish to mask and assigning the `isMask` area-specific option when using this option.

There are some things to be aware of when using `nohref` and masking:

 * You must put the `area` that include the `nohref` attribute before other areas that overlap it, or it will be ignored.
 * You should also explicitly omit the `href` tag when using `nohref`.
 * Due to limitations in rendering with VML (e.g. Internet Explorer 6-8), it is not possible to create a true mask, which would allow the underlying image to show through the masked area. Instead, the "masked" areas are rendered on top of the highlighted area in a different color. This can be specified for each area (see the `fillColorMask` option below) to create the best possible effect. 

**mapScale**: Automatically scale imagemaps to match the size of a dynamically-scaled image.

    mapScale: true | false

When you render an image, you can optionally define a size through CSS or using the "height" and "width" attributes. If omitted, the image will be displayed in its native size. If included, browsers will automatically resize the image to display in the dimensions you have provided.

Starting with 1.1.3, ImageMapster will automatically recalculate all `area` data to match the effective size of the image. This means that you can set the size of your image to anything you want and ImageMapster will work with no changes at all needed to the "area" data.

If this behavior is not desired for some reason, this can be disabled by setting this option to false.

###External list options

<a name="boundlist"></a>**boundList**: a jQuery object whose elements are bound to the map.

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

**onShowToolTip**: callback when a toolTip is created

    onShowToolTip: null | function

This will call a function when a tooltip is shown, with the following data:

    function showToolTipHandler(data) {
         // this = area element bound to the tooltip
          //data = {
                toolTip: jQuery object of the tooltip container
                areaOptions: { area_options },
                key: map key for this area,
                selected: true | false - current state of the area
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
            listTarget: $(item) from boundList
            key: mapKey for this area
            selected: true | false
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
