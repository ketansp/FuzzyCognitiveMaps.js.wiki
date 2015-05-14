## FuzzyCognitiveMaps.js

* loadMaps() - A method to convert maps json string into javascript objects and draw factors and linkages accordingly
on canvas.

* saveMaps() - This method is to be called in order to save maps. The method will give data in form of json string. 
The same needs to processed server side.

* loadComponents() -  A method used for generating buttons from template. Action items are also bound here. This method 
is called only once, on pageload.

* reloadMaps() - A method used for reloading the maps from json string. SVG elements and javascript objects are freshly 
created.

* resetMaps() - A method used for clearing out the canvas. User is then left with a single blank factor. SVG elements 
and javascript objects are freshly created.

* exportMaps() - This method is called to export the svg element of page as a png image.

## utilities.js

* createPopup() - This method is called when a popup box needs to be created on page.

* closePopup() - The method triggers close action of the displayed popup.

* getPopup() - The method returns the reference of popup if its open

* cloneObject() - This method clones javascript objects. It creates new objects and properties instead of just passing references. It is very helpful when original objects needs to sustain its properties.

* isValidDouble() - A function used for checking if a value is a valid number or not

* toImage() - Converts an SVG element to an IMG element with the same dimensions and same visual content. The IMG src will be a base64-encoded image. Works in Webkit and Firefox (not IE).

## canvas.js

* canvas() - constructor for creating canvas object.

* initilize() - This method is called for loading the map elements on the screen.

* resize() - This method resizes the canvas and repositions the elements as well.

* redraw() - This method redraws all visual elements as per new dimensions and origin point.

* addFactor() - This method generates the visual element for a factor and defines its behaviour as well.

* validateMovementOrCreateLinkage() - This method determines whether to reposition the factor or to create a new linkage if factor overlaps with another factor.

* loadLinkage() - This method validates and loads a linkage.

* addLinkage() - This method builds and adds linkage to canvas.

* loadFactors() -  This method validates and loads a factor.

* showFactorEditor() - This method when called, generates the editor popup for a factor.

* showLinkageEditor() - This method when called, generates the editor popup for a linkage.

* getFactorById() - This method returns a factor object is an id is passed to it.

* checkIfLinkageExists() - This method checks if a linkage exists between two factors.

* getLinkage() - This method returns a linkage if from and to factor objects are passed to it. There can be at max a single linkage between any two factors.

## factor.js

* factor() - constructor for creating factor object.

* showEditor() - This method populates element of factor editor popup.

* deleteFactor() - This method is called when a linkage needs to be deleted.

* getLinkages() - The method returns all linkages attached to current factor.

## linkage.js

* linkage() - constructor for creating a new linkage object.

* deleteLinkage() - This method is called when a linkage needs to be deleted.

* showEditor() - This method populates element of linkage editor popup.

## fuzzyCognitiveMaps.css 

* All css properties are stored here.

## fuzzyCognitiveMaps.html

* maps-json - the json string of cognitive maps is stored in this html element.

* maps-templates - all templates are written inside this div and components generated dynamically from these templates.

* maps - global javascript object of the entire map

* canvasSpace - global dom reference object of the entire map

# Suggested table structure

## * table - factor

column            ---               type       ---             details

id_factor         ---              long              ---      primary key

name 		---		varchar		---	not null

value		---		double		---	

description	---		varchar	 ---

code		---		varchar			---

x_co_ordinate	---	        double		---	not null

y_co_ordinate	---	        double	---		not null

## * table - linkage

column			---	type		---	details

id_linkage		---	long		---	primary key

fk_id_from_factor ---	        long		---	foreign key referencing factor table

fk_id_to_factor	---	        long		---	foreign key referencing factor table

type		---		double		---	not null

weight		---		double		---	

