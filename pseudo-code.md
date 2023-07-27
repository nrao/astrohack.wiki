## HOLOG

<pre>
<b>FOR</b> each <i>antenna</i> and <i>ddi</i>
    calculate coordinates in <i>l</i>, <i>m</i>
        <b>IF</b> <i>channel average</i>
	    compute channel averaged mesh grid
	<b>ELSE</b>
	    compute mesh grid
	<b>END IF</b>
            <b>FOR</b> each <i>mapping index</i>
		<b>IF</b> <i>channel average</i>
		    compute visibility weighted sum
		    scale data be frequency
		    grid data
	       <b>ELSE</b>
	            grid data
	       <b>END IF</b>
	    <b>END FOR</b>
		normalize data by XX and YY peaks
		parallactic de-rotation
		calculate aperture pattern

		<b>IF</b> <i>phase correction</i>
		    apply phase correction
		<b>END IF</b>
<b>END FOR</b>
write holog output