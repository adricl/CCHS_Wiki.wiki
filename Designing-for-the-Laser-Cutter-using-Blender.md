<h1>Designing for the Laser Cutter using Blender</h1>

<div class="level1">
<p>Converting 3D Files from Blender 2.68 for 2D Use In CamBam</p>
</div>

<h3>Convert any 3D extruded geometry to 2D</h3>

<div class="level3">
<ol>
	<li class="level1 node">Get rid of geometry that is behind the object and hidden from view:
	<ul>
		<li class="level2">In the side orthographic edit mode, select the back half of the cross section using box select (&#39;b&#39; key and draw a rectangle around the unwanted vertices).</li>
		<li class="level2">Delete the selection by pressing the &#39;x&#39; key and selecting &#39;vertices&#39; from the popup menu.</li>
	</ul>
	</li>
	<li class="level1 node">Flatten the results into a two dimensional plane:
	<ul>
		<li class="level2">Home the 3D cursor by hitting &quot;shift s&quot; and selecting &quot;cursor to centre&quot; option from the popup menu.</li>
		<li class="level2">Select the &quot;3D_Cursor&quot; option from the &quot;pivot point&quot; menu.</li>
		<li class="level2">In edit mode select all (&#39;a&#39; key) and set the size of the vertices to zero in the direction that it is facing, ie if the object is facing front press the &quot;s&quot; key to put it in resize mode, then the &#39;y&#39; key to constrain the resizing to the direction facing you, and finish by pressing the &#39;0&#39; number key.</li>
	</ul>
	</li>
	<li class="level1 node">Remove unwanted internal geometry so as to be left with outlines only:
	<ul>
		<li class="level2">In &quot;edge select&quot; mode right click on an outer edge segment and then choose the &quot;Edge Loop&quot; option from the &quot;Select&quot; menu. The whole outer edge should be selected, if not, then hold the shift key and right click on an unselected outer edge and choose &quot;Edge Loop&quot; again until the whole outer edge is selected.</li>
		<li class="level2">Add the edges around any holes to the selection.</li>
		<li class="level2">Put Blender into &quot;Vertex Select Mode&quot;</li>
		<li class="level2">Press &quot;Control&quot; &quot;I&quot; to invert the selection.</li>
		<li class="level2">Press &quot;X&quot; and then select &quot;Only Edges &amp; Faces&quot; from the menu that will popup.</li>
		<li class="level2">Choose the &quot;Loose Geometry&quot; option from the &#39;Select&quot; menu.</li>
		<li class="level2">Press &quot;X&quot; and then select &quot;Vertices&quot; from the popup menu.</li>
	</ul>
	</li>
</ol>
</div>

<h3>Convert the Blender file to an Autocad DMX version that CamBam can understand</h3>

<div class="level3">
<ul>
	<li class="level1">The Blender 2.68 DMX export feature is currently incompatible with CamBam, so you need to pass it to a third party program for correct conversion.</li>
	<li class="level2">Export your Blender file as a Collada DAE file first.</li>
	<li class="level2">Import the DAE file into the free SketchUp software, making sure to select the correct default units template, ie millimetres, meters, feet etc.</li>
	<li class="level2">Move the imported geometry to axis where x = 0, y = 0, and z = 0.</li>
	<li class="level2">Export the file as a DXF file.</li>
</ul>
</div>

<h3>Import the DXF file into CamBam</h3>

<div class="level3">&nbsp;</div>
