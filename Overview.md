Image Mapster: A Jquery Plugin to make image maps useful. 

Visit the [[external project home page | http://www.outsharked.com/imagemapster]] which hosts a demo, but the current code will be here.

[[See an online demonstration || http://www.outsharked.com/imagemapster/demo1.aspx]]

Go to [[Options]]

## Details

Compatible with 
 * IE 6-9
 * Firefox 2-4
 * Safari 3+
 * Chrome (all, I think)
 * Opera 9-10

Though this is a major rewrite, this was based on code originally written by David Lynch for his plugin [[http://davidlynch.org/js/maphilight/docs/]]. His code provided the inspiration for this plug-in as well as the core rendering algorithms. 

## Example Usage

Basic usage using default options:

    $('img').mapster();

This example shows a usage incorporating most of the options.

var img = $('#usa_image');

    img.mapster({
        isSelectable: true,         // areas can be selected/deselected
        mapKey: 'title',            // the attribute on each area tag that identifies
                                    // it uniquely (or as part of a group with the same value)
        mapValue: 'full',           // a user-defined attribute on the area tag that will be passed
                                    // in onGetList - can be used for quick and dirty listmaking
        listKey: 'name',            // the attribute on the list elements that matches it with 
                                    // mapKey
        listSelectedAttribute:      // an attribute that will be created or removed from the list element
            'checked',                  // matching an area when it is selected or deselected
        onGetList: buildStateList,  // a function to build a list from the areas
        onClick: 
            styleElementWrapper     // event when item is clicked
        showToolTip: true,          // enable tooltips for the map, individual data is provided
                                    // in jQuery data("mapster") associated with area tags
        toolTipContainer: 
            getToolTipContainer();      // HTML or jQuery object that will be rendered for tooltips
        sortList: "asc"             // the list of values will be sorted when passed to onGetList function
    });

This section adds some data to `area` tags, to create tooltips upon mouseover. If there are multiple areas that are part of a group, as is common with complex maps, data only needs to be added to one member of the group. Any `area` tags that share the same `mapKey` are considered a single entity, and all actions will affect the entire group.

    // Set tooltips for a few states
    $('area[title=OK]').first().data("mapster", { toolTip: "Oklahoma is OK!" });
    $('area[title=TX]').first().data("mapster", { toolTip: "Don't mess with Texas." });
    $('area[title=AK]').first().data("mapster", { toolTip: "It is cold in Alaska...." });

This line sets the initial state for certain areas. This can also be done by adding `selected: true` to the area data, as with the tooltips, but a direct interface is provided for selecting and deselecting areas.
	
    // Set these states to be initially selected
    img.mapster('set',true,'AR,AZ,OK,ME');

This function is the callback for `onGetList`, above. This shows how this option can be used to generate an associated list dynamically when the mapster is created.

    function buildStateList(data) {
        for (var i = 0; i < data.length; i++) {
            var item = $('<div><input type="checkbox" name="' + data[i].key + '">' 
              + data[i].value + '</div>');
            stateslist.append(item);
        }
        /// return the actual elements that you want to be part of the list -- not a container.
        return stateslist.find("input:checkbox");
    };

This function was assigned to the `onClick` event above. In this example we use it to do some additional work when an area is selected or deselected: to style the wrapper item for a list element.

    function styleElementWrapper(area,object_data) {
        if (object_data.selected) {
            listTarget.parent().addClass('selected');
        } else {
            listTarget.parent().removeClass('selected');
        }
    }

This function just returns a jQuery object that represents the tooltip container. This could have been applied directly to the option as a string, or as a jQuery object, in this example we are just returning a string to keep the code less messy above.

	function getToolTipContainer() {
	  return $('<div style="border: 2px solid black; background: #EEEEEE; 
	      position:absolute; width:160px; padding:4px; margin: 4px;"></div>');
	}
