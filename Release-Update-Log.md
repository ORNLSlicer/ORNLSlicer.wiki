# Version 1.0 - 5/6/2024
New features:
- Total slicing time output in console
- Updates for settings header on most syntaxes
- Added Marlin Companion file for use with Sierra Software
- Added Meltio
- File extensions are maintained for objects in the part view
- Adamantine Writer

Bug fixes:
- Fix for skeleton point optimization
- Prevent angled slicing from doing forward and angled tip wipes on open loop paths that could collide with build substrate
- Enable show optimization points for point order optimization strategies
- Fix for scale factor during cooling
- Fix for spiralize with variable Z on BAAM
- File names with periods are no longer truncated
- Fix for g-code segment view showing negative numbers for empty layers


# Version 0.99.10 - Released 2/13/2024
New features:
- Added Krauss Maffei Syntax
- Added 5-axis Marlin Syntax
- Added Sandia Syntax
- Added AML3D Output
- Total time estimate after each layer in layer times window
- Setting for skin spindle adjustment for skeletons on BAAM
- Added flying start path modifier

Bug fixes:
- Fix for spiralize RPM at layer start
- Updates to variable Z on BAAM including improved parsing

# Version 0.99.9 - Released 12/1/23
New features:
 - Point Optimization. Occurs after island and path optimization to choose specific points upon a path. Path optimizer options have undergone a refactor to accommodate.
 - Due to new optimizer, options for directionality of pathing have been removed or folded into optimization schemes.

Bug fixes:
 - Settings meshes can now contain holes and will alter pathing appropriately.
 - Fixed bug with custom code that would cause Slicer 2 to crash.
 - Reverted mesh interaction behavior to previous release for translation and rotation.
 - Fixed bug that caused Slicer 2 to crash when enabling skins.
 - Fixed bug that could cause the visualization to crash when viewing only a single segment.

# Version 0.99.8 - Released 10/2/23

New features:
- New capabilities added to Tormach gcode output.
- New capabilities for Marlin including purge/dwells.
- Tip wipe's can now include heights.
- New algorithm to allow beads to be offset by half a layer height. Removes planar interface to create stronger objects.
- Added Okuma Syntax.
- Added variable Z-height for BAAM.

Bug fixes:
- Fixed issue that would cause next farthest choice in optimizations to crash. Updated logic to fix various edge cases.
- Fixed issue of skeletons being generated outside certain geometries.
- Fixed implicit transformations on load.
- Fixed issue that would cause sheet lamination to crash.
- Fixed issue where F and S values would be set to 0 with settings regions/meshes.

# Version 0.99.7 - Released 6/16/23

New features:
- GCode layer/segment play button.
    - You can now walk through the segments in the order they are printed and play them back in sequence.
- Inset region over-sizing.
    - The inset region can now have an arbitrary offset from the original position calculation.
- Support for Tormach GCode output.
- Layers in parts can now have their grouping tolerance manually tweaked to prevent incorrect layer assignments for unaligned parts.

Bug fixes:
- Layer time calculation for feedrate scaling.
- Various fixes for skeleton regions.
- Settings/Clipping meshes loaded from the quick menu now load with the correct type.
- GCode updates for MVP Syntax.
- Fixes object location saving in project files.
- Fixes for spiralize time estimation.


# Version 0.99.6 - Released 3/30/23
* Meld syntax CSV output for discrete feed
* Bug fix for adjusted layer time calculation
* Bug fix for seam optimization points not visualizing with the proper printer offsets
* Added setting for adjusting extruder scale rate during feedrate adjustment
* Bug fix for feedrate scaling during spiralize mode printing
* Project system tracks object rotations
* Separate distance for ramping up and ramping down in auto-speed ramping for corners
* Fixed bug for travel insertions related to next closest and custom point
* Fixed bug for collisions with rafts. Layers are now shifted to the appropriate height.
* Added settings/algorithms for experimental spiralized construction.
* Path modifiers no longer fight with build segments in the visualization. Path modifiers are now overlaid on top of build pathing.
* Fixed bug that could cause Slicer 2 to crash when switching settings profiles.

# Version 0.99.5 - Released 1/24/23
* ORNL syntax added
* Bug fixes for tip wipe motions on skin and infill paths
* Bug fix for dark mode not displaying correctly on some systems
* Update and maintain scale based on object rotation
* Added g-code inspection widget. When viewing g-code, widget will provide all physical parameters for highlighted segment.
* Perimeter lead-in can now be applied per layer.
* Fixed bug for layer time estimates.
* Fixed bug for travel insertion for closed contours occasionally picking the wrong contour

# Version 0.99.4 - Release 10/21/22
* Meld syntax added
* Percent settings values beyond 100
* Adjustable bead area for slow down and start up
* Bug fix for least recently visited optimization that caused the wrong island to potentially be selected.
* Modification to spindle speeds for Cincinnati Syntax
* Fixed bug that caused truncation in large angles for rotations.
* Fixed bug causing gcode to shift with certain combinations of volumes and origin offsets.
* Fixed bug that caused custom optimization points to be rendered in the wrong location.
* Fixed bug that caused Slicer 2 to crash when utilizing the visualization reduction settings.
* Fixed bug that caused Slicer 2 to crash when saving a project file with more than one STL using the same name.
* Various other minor bug fixes
* Slicer 2 now checks settings files embedded inside projects for appropriate versions and takes the appropriate action.
* Slicer 2 now has network connectivity enabled to transmit after specific stages in the slicing process. Currently, only after gcode generation is supported.


# Version 0.99.3 - Released 7/12/22
* Settings meshes can now cut build meshes before pathing is computed.
* Fixed issue that may cause crashes when slicing more than one part.
* Mouse scroll wheel no longer affects the part when hovering over it. (Scroll wheel previously adjusted Z).
* Zooming is more intelligent as to its default setting and speed at which it zooms. Speed now scales with volume.
* Preferences have been modified to include checkbox to prevent object placement on load.  Part loading will respect raw values in the exported STL exactly. Also addressed bug that caused multiple STLs loaded with this preference and custom origin to shift.
* Added support for loading .3MF and .OBJ (3MF materials and colors are not supported yet).
* Point clouds can now be loaded and converted into a surface mesh for conformal mapping or slicing.
* Moved part alignment warnings to the part window in the bottom left-hand corner.
* Meshes are now analyzed when loaded for defects. If a mesh contains holes or self-intersections, it is marked in the part window and cannot be used for some advanced algorithms.
* Fixed part transformation reset.
* Fixed issues related to g-code visualization being shifted.
* GPU acceleration is now automatically used on supported systems for cross-sectioning.
* Auto orientation. New tool located on the right toolbar. Determines the optimal build orientations for parts printed using FFF technology. (Requires GPU).
* Fixes wrong relative extrusion g-code command used for Marlin and RepRap syntaxes.
* Fixed issue with true bead widths becoming too large.
* Refactor of global layer and layer order optimizer to support scans.
* Refactor of independent nozzle assignment algorithm for collaborative construction.
* Added user setting for custom perimeter lead-in location.
* Added support for ironing. Ironing allows a very small material flow as the nozzle tip contacts upward facing surfaces to smooth them.
* Fixed issue where dwells inserted for layer min/max calculations caused the coloring in the widget to shift.
* Preference added to allow users to specify custom colors for all G-code output.
* Gcode text viewer will now change highlighting in response to arrow key input.
* Density setting will now respect user unit preferences.
* Status window output will now respect user unit preferences.
* Added ability to refresh STL if edited outside of Slicer 2.  It is no longer necessary to delete/reload them.

# Version 0.99.2 - Released 4/29/22
* Fixes issue that prevents startup on some computers.
* Slicer 2 now provides 14 day notice for expiration of executable.
* Spiralization is now a layer-based setting to allow combinations of normal printing and spiral layers.
* Fixes unintentional shift in gcode visualization.
* Added support for forcing max as well as min layer time.  Feedrate can be modified accordingly.
* Gcode segments now support a smaller display width similar to Slicer 1.  The checkbox to toggle this behavior is in the gcode view.
* Filament can be set to retract automatically when crossing open spaces.

# Version 0.99.1 - Released 3/24/22
* Fixes for pathing and visualization of spiral lifts
* New setting for minimum feedrate multiplier used when scaling layer times to meet minimum
* Improved calculations for F, S, and Q values when scaling layer times
* Real-time mode is now supported (Currently supports a reduced feature set and explanation of use is included in the manual).
* Gcode highlight bug fixes and multi-select Gcode.  Users can now select/highlight multiple lines of Gcode text or visualized segments.
* Gcode editor widget now includes sliders for Gcode layer visualization as well as locking feature similar to Slicer 1.
* Various bug fixes related to layer grouping.  New Add Pair feature.
* Minor changes to estimate calculation.
* Users can now overlay the STL on top of visualized Gcode.  A button has been added to the toolbar.
* Layer time estimation window is now resizable.
* Various bug fixes that could cause Slicer 2 to crash.
* Slicer 2 now tracks user preferences related to window size, position, and whether or not it is run maximized.
* User preferences now includes a preference to turn automatic center of an object to the center of the build volume on load on/off.
* User preferences now includes an STL import unit definition to allow import of STLs in units other than mm.
* Gcode export now automatically fills in export name based on first part listed in the viewer.
* Gcode view no longer resets view upon re-slice. Menu options to reset camera view now apply to gcode view independently from part view.
* Gcode time estimates now accurately reflect adjusted time when forced to alter due to minimum layer time constraints.
* File names for imported settings templates now accurately reflect the filename including additional periods. Use of periods in a filename other than to designate the extension is still discouraged and may cause issues with other components in Slicer 2.
* Update to first layer Z motion on Cincinnati Syntax.

# Version 0.99 - Released 1/26/22
* Options for command line mode have been increased.
* Fixed bug with time estimation. Time estimation algorithm now takes fewer shortcuts in its calculation.
* Implemented basic support for software emulation of corner ramping.
* G-Code export now defaults the output file to the name of the first part in your part list.
* Status window can now be resized vertically as well as horizontally.
* Two new preferences have been added to control the following behaviors: automatic STL centering on load and STL shifting to avoid collisions. Both can now be turned off.
* Fixed a bug that causes Slicer 2 to crash when importing G-Code from Slicer 1.  Issues with the resultant visualization still exist that we hope to have fixed by next version.
* Fixed bug that caused Slicer 2 to crash when slicing multiple STLs.
* Time estimate now accurately reflects enforced minimum layer times.
* STLs can now be overlaid in the same view as the G-Code.
* Added new setting to control arc fitting when perfect arcs are known to be used.
* Mach4 syntax added.

# Version 0.98 - Released 12/21/21
* Temperature zone control for extruders with up to five zones
* Feedrate scaling for Ingersoll Syntax
* Fixed bug when changing active setting profiles. Also removed display on settings tab of project name when loading a project.
* Fixed bug with layer change
* Fixed bug with cross-sections being elevated if slicing using anything besides flat plane
* Fixed bug with visualization's being offset to wrong location
* Changed angled slicing. Angled slicing now automatically follows the normal to the plane given the chosen angles.  Direction can be overridden to select different axis.
* Fixed bug that caused crash when selecting dots for layer specific settings
* Various bug fixes for Saturn and GKN Syntax
* Fixed bug that caused a crash when switching visualization on/off
* Dark mode is now available as a preference
* Added Export G-Code button to toolbar in main view
* Improved extruder on/off control in G-Code output
* Fixed bug with island order optimization adding a travel move
* Fixed bug the prevented hidden experimental settings from being shown
* Slicer 2 now supports a basic command line interface which will be expanded in future versions.


# Version 0.97 - Released 10/29/21
* Bead Width and Height Printing Enabled for Marlin Pellet
* Slow down path modifier for Skeletons
* Start Up path modifier for Skeletons
* Updated User's Manual
* Fixed support for laser profilometer
* Fixed bug with visualization controls preventing gcode export
* Fixed bug with origin offset
* Fixed bug with shaders that prevented visualization from working on older system
* Fixed various bugs with template save
* Various fixes for Saturn syntax
* Reworked various UI components to have consistent styling

# Version 0.96 - Released 9/1/21
* Many improvements to skeleton generation (skeletons can now expand/contract to best fit remaining space)
* Support for multiple nozzles (multi-material and static collaborative construction) and extruders (dynamic collaborative construction)
* Out-of-bounds construction (Embossing)
* Complete overhaul of UI and visualization including but not limited to:
  * new lighting/shading
  * new table visualization
  * reworked arc ball algorithm for view rotation
  * removed gimbals
  * new drag/drop feature to translate meshes with grid overlay
  * new right-click rotation to rotate meshes (includes snapping feature that snaps to the closest 15-degree plane to help with alignment)
  * rotation boxes may apply translation now as well (to keep your part touching the build surface and inside of the build volume)
  * new feature to allow selecting multiple meshes
  * new feature to set meshes to parent/child relationships (automatically adjusts children based on parent manipulation)
  * new feature to allow scaling lock (scale by all axes uniformly)
  * removed settings regions (settings regions are now full meshes)
  * new billboarding feature (displays mesh names over each mesh)
  * texture rendering support
  * new notifications
  * new center point visualization (when translating the view, a small copy of the unit axes will show in the middle of the screen to allow a user to identify where the center is and its relative orientation to the build volume, and use of scroll wheel to translate object.)
* Support for arcs and splines (G2, G3, G5)
* Versioning support for settings files.  Settings files now contain header information.
* Settings files are now externally ingested into Slicer 2 allowing customization as to which settings profiles are distributed with the software.
* Numerous bug fixes

# Version 0.95 - Released 7/1/21
* Extruder Gear Ratio Setting
* Updated User Manual
* Missing Settings Template Crash Bug Fix
* Slice button in UI
* XTrude Calculator
* Various bug fixes for GKN and Saturn syntax
* User option to change Pitch/Roll/Yaw to X/Y/Z for object rotation
* Fixed bug that could cause improper translation/rotations when using "Align face" feature
* Fixed bug for least recently visited island optimization

# Version 0.94 - Released 5/25/21
* Angled Tip Wipes
* Extruder off delay
* Fixed bug where Wait for User within purge was always enabled
* Fixed bug where loading a project caused STL location to be incorrect
* Fixed inconsistency whereby empty projects were saved on program exit
* Global settings now hide themselves when a user is applying layer specific settings
* Fixed bug that prevented path re-ordering from functioning correctly
* Initial implementation for E1 (tilt) and E2 (rotation) for additional DOF of table motion
* Various improvements for Saturn syntax
* Fixed copy/paste bug that prevented it from functioning
* Fixed path order optimization bug
* Fixed user manual bug that prevented it from opening for some installations
* Fixed bug that resulted in paths potentially shifting or doubling when re-slicing stale objects
* Added Thermwood Syntax
* Material transitions now respect transitions between islands and layers
* Added ramp-up modifier


# Version 0.93 - Released 3/31/21
* Lift distance for slow down paths
* Cutoff distance for slow down paths
* Various modifications for Saturn syntax
* Added .cli file type for g-code import
* Fixed bug with inappropriately spaced gridlines for non-rectangular build volumes
* Pre and Post Pause G-Codes for add dwell option of minimum layer time
* Marlin syntax added
* Relative and absolute filament extrusion distances
* Added detect overhang feature to visualize surfaces that require support
* Fixed bug with skeletons that could cause crashes if cycle removal results in empty graph
* Retraction settings for Marlin Syntax
* Dynamic acceleration for Marlin Syntax
* Fixed bug for open loop tip wipes
* Renamed some settings to increase consistency with descriptions
* Updated Slicer 2 icon to be distinct from Slicer 1

# Version 0.92 - Released 3/2/21
* Refactor of spiral lift settings - remove enable spiral lift
* Fixed tip wipe and prestart bugs when dealing with multiple contours
* Enabled functionality to allow parsers to support variable replacement in gcode
* Updated settings meshes to honor previous global settings.  When applying to infill, areas are now treated as separate geometric areas
* Refactor of segment base to support additional DOF information
* Minimum travel length to force a travel lift - new setting
* Fixed bug for face normals transformed incorrectly
* Fixed race condition when loading multiple parts from a project that could cause a crash
* Fixed Z height offset for laser scans after the first layer
* Fixed travel lift/lowers for laser scans
* Fixed export for ideal files for laser scans when specifying a folder to contain files
* Added feature to allow import of external grid files in specific format.  Grid files provide density information for adjusting bead geometry based upon simulation.
* mm/minute velocity preference added
* Fixed bug for feedrates not being properly issued during prints without modifiers
* Extruder spindle speed scaling applied to feedrate scaling of cooling modes
* Added seam/optimization point visualization.  When selecting custom points for optimization locations, locations will now be visualized with spheres after enabling their drawing with view button.
* Added axes visualization for x/y/z unit axes
* Added User Manual 

# Version 0.91 - Released 1/25/21
* Haas Metric, Haas Metric No Comments, Haas Inch, Gudel, Hurco, RomiFanuc, DMG DMU, and Mazak Syntaxes
* Clipping Meshes
* Settings Regions (adjusts printer speeds and infill density)
* UI Updates (Alignment buttons grouped together, add mesh button, right click menu on meshes)
* First travel location updated for when bounding box is enabled
* Marlin Pellet Syntax can adjust temperatures
* Fix for angled slicing
* Inch/minute velocity preference
* Single path added (DLL required)
* G28 Homing moves labeled as travels
* Adjustable transparency of STL files
* Grid lines for printer visualization
* HTTP support
* Reordering of G-Code for Siemens Syntax
* Start G-Code written as code, not comment
* Fix feedrate value for travels before infill/skins
* Scroll wheel doesn't change value in a settings box unless the box is clicked on
* Fix for skin's gradual infill - density levels were calculated incorrectly
* Fix for support crash - certain models created empty polygons
* Various updates to GKN syntax - primarily concerned with laser profilometer integration
* Redesigned G-Code export dialog
* Updates to G-Code search
* G-Code Refresh Button

# Version 0.90 - Released 12/15/20